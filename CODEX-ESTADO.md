# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:43** · publicado em **20/12/2026 15:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 15:43 · sessao 617d39dbecf6 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: verde | proximo: encerrar sonda | onde: sonda.py [nao verificado]

Fonte de todos os valores abaixo — JSON fornecido de `sonda.py`. Referência arquivo:linha [nao verificado].

| competencia | estado | classe | colabs | dias |
|---|---|---|---:|---:|
| 10 | entregue | dois_vinculos | 10 | 83 |
| 10 | entregue | dois_vinculos_sem_geradora | 0 | 0 |
| 10 | entregue | continuo_e_partido | 0 | 0 |
| 10 | entregue | misto_sem_geradora | 0 | 0 |
| 10 | entregue | misto_sem_geradora_com_batida | 0 | 0 |
| 11 | aberta | dois_vinculos | 2 | 54 |
| 11 | aberta | dois_vinculos_sem_geradora | 0 | 0 |
| 11 | aberta | continuo_e_partido | 0 | 0 |
| 11 | aberta | misto_sem_geradora | 0 | 0 |
| 11 | aberta | misto_sem_geradora_com_batida | 0 | 0 |
| 12 | aberta | dois_vinculos | 3 | 41 |
| 12 | aberta | dois_vinculos_sem_geradora | 0 | 0 |
| 12 | aberta | continuo_e_partido | 0 | 0 |
| 12 | aberta | misto_sem_geradora | 0 | 0 |
| 12 | aberta | misto_sem_geradora_com_batida | 0 | 0 |

```json
{
  "completo": true,
  "colabs_lidos": 718,
  "tipos_lidos": 271,
  "tipos_partidos": 0,
  "erros": {}
}
```

**Não.** Pelo JSON fornecido, existem zero dias com dois vínculos e sem geradora na célula.

## 20/12 15:43 · sessao 6fb2f72d7ba4 · - · - · origem=Ronald (tmux)

**Achado ORDEM-GLOBAL-CONTADORPAUTA:** existe inversão na ordem das classes Pauta e ContadorPauta.

- Escrita comum e alterações de estado seguram Pauta antes de atualizar ContadorPauta (`app/pautas/services.py:203-211,238-241,270-274,295-299,317-320,392-395`).
- O fechamento com recusas executa o ato de Chamado primeiro, adquire ContadorPauta DP, adquire as travas advisory das âncoras ordenadas e insere Pauta (`app/chamados/services/fecho_runtime.py:164-171,181-188,130-141,92`).
- O fechamento insere uma Pauta nova. A colisão sobre a mesma linha de Pauta necessária para comprovar um ciclo permanece [nao verificado].
- `lavrar` calcula os totais antes de adquirir a trava pelo UPDATE. Uma contagem pode ficar desatualizada enquanto espera uma atualização concorrente (`app/pautas/services.py:386-395`).
- A emissão de cadastro da fábrica adquire Colaborador antes de Pauta e ContadorPauta. Relê a existência de Pauta, mas usa nome e dia recebidos previamente (`app/chamados/services/fabrica_da_celula.py:382-396`).

A tabela detalhada, chamadores identificados, guardas, janelas efetivamente lidas e limitações foram enviados ao agente principal para consolidação. A ocorrência em produção permanece [nao verificado].

## 20/12 15:34 · sessao 32949e2c2b12 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado 1 | proximo: completar medida de impacto e encaminhar a O69 | onde: app/docs/BACKLOG.md:1556

### 1. Completude e predicado

O envelope declara `completo=true`, 718 colaboradores lidos, 271 tipos lidos e nenhum erro. A implementação da sonda e a equivalência do seu predicado estão [nao verificado].

O predicado efetivo da apuração é mais restritivo que a simples sobreposição de vigências.

- Admite vínculos ativos e encerrados cuja vigência cobre o dia. `app/escala/alimentacao.py:150-154,222-224`
- Uma geradora válida atribui o dia ao vínculo responsável. `app/ponto/services/fechamento.py:237-241`
- Mesmo sem geradora naquele dia, se existirem dias com dono dentro da fatia, `_julgados` impede incluir o dia sobreposto sem dono. `app/ponto/services/fechamento.py:284,297-311`
- Se ambas as fatias têm `_julgados` vazio, ambas recebem integralmente suas vigências, inclusive o dia sobreposto. `app/ponto/services/fechamento.py:330-332,394-396`

Portanto, contar toda sobreposição pode contar dias a mais. Contar somente dois vínculos ativos, somente ausência de célula ou exatamente dois vínculos também pode contar a menos. Quais desses filtros a sonda utilizou está [nao verificado].

### 2. Exposição medida e ocorrência

| Comp. | Estado | Colabs expostos | Dias expostos | Ocorrência de HE duplicada |
|---|---|---:|---:|---|
| 10 | Entregue | 10 | 83 | [nao verificado] |
| 11 | Aberta | 2 | 54 | [nao verificado] |
| 12 | Aberta | 3 | 41 | [nao verificado] |
| **Total** | | **15 colabs-comp** | **178** | [nao verificado] |

Fonte dos números: envelope fornecido, `medidas` da `sonda.py` de hash `22d29fba99125063`. Predicado e execução [nao verificado].

São 95 dias de exposição em competências abertas e 83 na entregue. O número de colaboradores distintos entre competências está [nao verificado].

A sonda reporta zero tipos partidos e nenhuma classe mista. Isso indica ausência observada do contraexemplo específico do D8. A equivalência da classificação com a fábrica efetiva dos motores permanece [nao verificado]. A fábrica considera a geometria do turno e possui tratamento próprio para tipos sem horários declarados. `app/ponto/motor_calculo_v2.py:3954-3990`

Minutos duplicados, dinheiro efetivamente entregue errado e distribuição dos dias por presença de geradora estão [nao verificado].

### 3. Anterioridade do defeito

**A cópia já contém a possibilidade de duplicação financeira.**

- A apuração concatena os períodos produzidos pelas fatias. `app/ponto/services/fechamento.py:120,423-430`
- O resultado mensal soma a HE de todos esses períodos. `app/ponto/motor_calculo_v2.py:345-365`
- O fechamento utiliza essas somas nos campos financeiros. `app/ponto/services/fechamento.py:1216-1221`

A duplicação na origem é, portanto, anterior à composição `he_publicada` descrita no D8. O BACKLOG já registra precisamente esse defeito como A1 da O69, em 17/12. `app/docs/BACKLOG.md:1556`

O consumo de HE publicada introduzido pela obra pode propagar essa duplicação ao calculador diário. Seu impacto incremental e a execução do teste x_2 estão [nao verificado]. A identidade da cópia com a main atual também está [nao verificado]. [nao verificado]

### 4. Destino pela lei vigente

- **ESTRUTURA:** a duplicação de períodos pertence à **O69 — VINCULO-DO-DIA**, fatia latente A1, com reabertura condicionada a caso medido. `app/docs/BACKLOG.md:1556`
- **CADASTRO:** as vigências sobrepostas devem seguir para a lista do admin pela L-099. `app/docs/LEIS.md:124`
- **Entrada de obra:** os dez colaboradores da competência entregue representam exposição. Falta demonstrar quantos efetivamente sofreram impacto e quantos minutos foram afetados, conforme LACO-MEDE-IMPACTO. `CLAUDE.md:233-238`, `app/docs/PROMPTS.md:3971`

A cura estrutural tem dona registrada. A medida fornecida ainda não autoriza reabrir sua construção nem quitar o portão financeiro do D8, enquanto persistir a dúvida sobre o impacto. `app/docs/BACKLOG.md:1556`, `CLAUDE.md:162-169`

## 20/12 15:34 · sessao 062c59bb309d · O50-CELULA-APOS-DESLIGAMENTO · sonda · origem=Code

RESUMO: achado | proximo: construir fatia 1/4 do encaminhamento ao DP e completar a medicao | onde: app/escala/services/previsto_cego.py:139

## 1. Validade da sonda

**A sonda saiu incompleta.** O envelope registra `completo=false`, um colaborador com erro e um `ValueError` em `medir_colaborador`. A causa específica do erro e a competência afetada estão [nao verificado].

As autoridades chamadas pelo script do anexo existem na cópia:

- Desligamento efetivado — `app/colaboradores/services/desligamento.py:27`.
- Janela da competência — `app/ponto/janelas.py:66`.
- Batidas apuráveis, dia atribuído e vínculo — `app/ponto/turnos.py:2992,3155,3295,3380,3385`.
- Previsto — `app/escala/utils.py:2395`.
- Entrega e tranca — `app/folha/export.py:709`, `app/chamados/juizes.py:1092`.

| Impedimento | Consequência |
|---|---|
| Um `ValueError` | Invalida a pretensão de total exato da frota. Os valores registrados são limites inferiores, considerando o script de x_1. |
| Autoridade ausente | Nenhuma ausência identificada na cópia. Identidade das autoridades na árvore executada em produção [nao verificado]. |
| Prazo estourado | Duração, limite e eventual interrupção [nao verificado]. Se houve interrupção, a cobertura restante também fica indeterminada. |

A cópia contém código anterior às mudanças descritas na c15, como demonstra o filtro original da C14. A identificação Git da main e a correspondência entre `sonda.py` e o script de x_1 estão [nao verificado]. `app/escala/services/previsto_cego.py:139-168`.

## 2. Medida por competência e classe

Cada tripla representa **colaboradores / dias / minutos previstos**. Os números são transcritos de `todas_empresas` no envelope, cuja execução independente está [nao verificado].

| Classe medida | 10 entregue | 10 não entregue | 11 não entregue | 12 não entregue |
|---|---:|---:|---:|---:|
| `universo_posterior` | 22 / 230 / 660 | 336 / 9966 / 41250 | 412 / 11933 / 38550 | 441 / 12784 / 37430 |
| `posterior_com_vinculo` | 1 / 2 / 660 | 4 / 120 / 41250 | 4 / 124 / 38550 | 4 / 120 / 37430 |
| `previsto_positivo` | 1 / 1 / 660 | 4 / 91 / 41250 | 4 / 76 / 38550 | 4 / 74 / 37430 |
| `previsto_positivo_no_passivo` | 1 / 1 / 660 | 4 / 91 / 41250 | 4 / 76 / 38550 | 4 / 74 / 37430 |
| `passivo_celula_declara_trabalho` | 21 / 146 / 660 | 51 / 963 / 41250 | 81 / 1131 / 38550 | 49 / 324 / 37430 |
| `passivo_celula_sem_batida_propria` | 21 / 219 / 660 | 52 / 1426 / 33690 | 84 / 1765 / 35610 | 60 / 1329 / 37430 |
| `batida_posterior` | 1 / 1 / 0 | 3 / 20 / 7560 | 2 / 8 / 2940 | 1 / 1 / 0 |
| `batida_posterior_com_vinculo` | — | 1 / 18 / 7560 | 1 / 7 / 2940 | — |

O envelope não apresenta linhas entregues das competências 11 e 12. Também omite as seguintes classes em todos os grupos:

- `previsto_positivo_sem_celula`;
- `batida_fora_universo_ordinario_c14`;
- `batida_posterior_sem_celula`;
- `nascimento_vetado_entregue`;
- `nascimento_candidato_aberto`;
- `nascimento_em_tranca_isolada`.

Pelo formato esparso do script de x_1, essas ausências corresponderiam a zero entre os colaboradores medidos. Zero definitivo na frota [nao verificado].

**Duas distinções decisivas:**

- A classe `previsto_positivo` tem exatamente os mesmos dias e minutos de `previsto_positivo_no_passivo` nos agregados fornecidos. Todos os minutos positivos observados estão no passivo. A confirmação independente fica [nao verificado].
- A classificação `entregue` do script engloba TXT vigente ou holerite publicado para o colaborador. Os 660 minutos de outubro merecem proteção, mas a diferença efetivamente paga ou exportada está [nao verificado]. `app/folha/export.py:709-740`.

Os 73, 84 e 60 colaboradores com passivo sem batida e os 72, 81 e 49 com célula declarando trabalho são exposições por competência. Os grupos podem sobrepor-se. A quantidade de pessoas distintas entre competências está [nao verificado].

## 3. Aplicação do corte às oito classes do laço

**DECIDIDO PELA LEI — REDESENHAR por classe.** A régua de dez colaboradores disciplina a abertura e a extensão da cura. Regressão da própria volta, bug no caminho obrigatório, corrupção silenciosa e alteração indevida de exportada continuam bloqueantes. `app/docs/CORTES.md:744,854-859`, `CLAUDE.md:162-169,233-237`.

| Classe de x_1 | Alcance demonstrado | Origem e destino |
|---|---|---|
| **1. Fotografia decisória** | O passivo exposto supera dez nas três competências e toca outubro entregue. Corridas ocorridas [nao verificado]. | A regeneração sem C já existe na cópia. A c15 introduziu o compromisso de preservar o passivo e deixou a proteção incompleta. Os dois OD4 são faltas de selo. Curar na O50. `app/ponto/portas/celula.py:267-282,338-359`; x_1, classe 1. |
| **2. Inversão de travas** | Número de ciclos de espera e deadlocks [nao verificado]. | Aquisições adicionais atribuídas à c15 pelo laudo. Curar a ordem do ato composto da O50. A generalização pertence à O10-B-FILA e O10-D-PERMUTA-RECIPROCA. `app/chamados/models.py:3239-3283`, `app/docs/BACKLOG.md:2804-2805`. |
| **3. Guarda ordinária da exportada** | A sonda seleciona desligados. Alcance do gerador ordinário sobre ativos entregues [nao verificado]. | Lacuna anterior, presente no gerador da cópia. A O50 protege seus próprios caminhos. A guarda ordinária geral segue a dona da lavra. `app/ponto/portas/celula.py:1415-1491`, `app/docs/BACKLOG.md:2804`. |
| **4. Universo incompleto do DP** | Batida posterior em 4, 2 e 1 colaboradores por competência. Um caso em outubro entregue. | Exclusão herdada da O143. O atendimento incompleto do item 4 é bloqueio da c15. Construir o encaminhamento e entregar os fatos ao DP. `app/escala/services/previsto_cego.py:117-178`, `app/docs/BACKLOG.md:3359`. |
| **5. Classificação monetária** | Batida posterior com vínculo em 1 colaborador na 10 e 1 na 11, ambos não entregues. Rubrica errada e contaminação efetiva [nao verificado]. | Os mecanismos de FT e A2/A8 são anteriores. A célula excepcional da c15 pode alterar suas entradas, criando regressão. Curar a semântica na O50. Decisão monetária individual ao DP. `app/ponto/services/esmeril_espelho.py:81-91`, `app/ponto/calculador/regras.py:370-454`. |
| **6. Aviso falso** | Ocorrências de adiamento e POSTs com motivo incorreto [nao verificado]. | Regressão pela composição do retorno novo da c15 com o wizard anterior. Apresentar o motivo verdadeiro na própria O50. `app/escala/views_wizard.py:115-126`; x_1, classe 6. |
| **7. Geradora apagada e DNA órfão** | Estoque protegido superior a dez, inclusive entregue. Número de DNAs órfãos na sonda atual [nao verificado]. | Classe antiga, dona SETNULL-ORFA-DNA. A c15 agrava a composição ao impedir a regeneração posterior. Proteger o passivo da O50 contra a exclusão. `app/colaboradores/services/vinculo.py:1050-1068,1157-1179`, `app/docs/BACKLOG.md:2867`. |
| **8. Segundo juiz do dono** | A exposição com batida e vínculo é de 1 colaborador na 10 e 1 na 11. Divergência de dono efetivamente observada [nao verificado]. | Resposta paralela introduzida pela c15, segundo x_1. Integrar o item 4 ao juiz existente. `app/ponto/management/commands/e6_oraculo.py:53,98-110,182-195`, `app/docs/LEIS.md:124`. |

Portanto, **a classe 4 toca diretamente uma competência entregue**. As classes 1 e 7 têm estoque exposto superior a dez colaboradores, inclusive entregue. A ocorrência concreta dos defeitos concorrentes e referenciais continua [nao verificado]. A classe 5 possui exposição medida, mas dinheiro errado exportado [nao verificado].

### Consequência para o aval

- **Item 1:** o nascimento excepcional tem alcance observado reduzido, sem candidato de célula ausente registrado. Cabe a guarda mínima nas portas existentes, acompanhada do encaminhamento obrigatório ao DP. `app/ponto/portas/celula.py:338-359,1454-1489`; medida do envelope [nao verificado].
- **Item 2:** o problema do previsto positivo é concreto no passivo, com 41.910, 38.550 e 37.430 minutos respectivamente nas três competências. A cura precisa respeitar o estoque e preservar a entrega. Aplicação retroativa fica para o DIFF e o `!` próprio já registrados. `app/docs/BACKLOG.md:1513`; confirmação dos minutos [nao verificado].
- **Itens 3 e 4:** preservar o fato, o veredito exigido pela O66 e encaminhá-lo ao DP continuam obrigações literais. `app/docs/BACKLOG.md:1548,1599,3359`, `app/docs/LEIS.md:124`.

## 4. Redesenho em quatro fatias

### 1/4 — Encaminhamento ao DP, classes 4 e 8

**Pousa separadamente em princípio.** A fábrica O143 já aceita colaborador, dia e prazo sem depender de célula materializada. O comando já possui seleção nominal e encaminhamento idempotente. `app/chamados/services/fabrica_da_celula.py:333-408`, `app/escala/management/commands/lavrar_previsto_cego.py:49-85`.

- **Fonte:** completar o universo dos desligados efetivados com batida apurável, usando seu dia atribuído. Integrar o fato posterior ao `dono_da_divergencia`, inclusive quando há vínculo sobrevivente. A C14 deve ler a mesma resposta e conservar motivo verdadeiro. `app/escala/services/previsto_cego.py:117-178`, `app/ponto/supra_juiz.py:162-224`, `app/escala/services/cadastro_realidade.py:792-799,1283-1353`.
- **RED:** comando real, desligado isento, empresa inativa, vínculo posterior, competência entregue, batida retratada, saída noturna do último turno e duas lavras. Conferir C14, dono CADASTRO, prazo e ausência de duplicata.
- **Mutantes:** restaurar exclusão de desligados; excluir o fato posterior com vínculo vigente; substituir a decisão do juiz por CADASTRO fixo; retirar o prazo.
- **Arquivos previstos:** `app/escala/services/previsto_cego.py`, `app/ponto/management/commands/e6_oraculo.py`, `app/ponto/supra_juiz.py`, `app/escala/services/cadastro_realidade.py`, `app/escala/tests/test_o143_batida_sem_vinculo.py`. Fábrica e comando somente se seus contratos falharem no RED.

A seleção atual possui três barreiras — empresa ativa, não isento e não desligado — além de excluir competências entregues/trancadas e dias com vínculo. O RED precisa alcançar todas as barreiras pertinentes ao fato posterior. `app/escala/services/previsto_cego.py:126-168`.

A independência técnica está sustentada pela porta nominal existente. Cruzamento de arquivos com obras vivas e execução da fatia sobre a main [nao verificado].

### 2/4 — Previsto zero, significado do fato e O66, classes 1 e 5

- **Fonte:** autoridade de desligamento, jornada prevista e dia de trabalho. Preservar o passivo e distinguir a célula excepcional de fato posterior da folga prevista usada na classificação A2/A8. `app/colaboradores/services/desligamento.py:27-55`, `app/escala/models.py:1216-1287`, `app/escala/utils.py:2395-2488`, `app/ponto/services/esmeril_espelho.py:81-91`.
- **RED:** saída do último turno noturno, dia posterior com e sem vínculo, ausência de batida, batida própria, passivo intacto, competência entregue intacta e veredito de furo da O66 preservado. Fechamento com folga legítima anterior à demissão e três fatos posteriores, controlando janela de HE e autorização.
- **Mutantes:** retirar o veto de trabalho posterior; voltar a atribuir a batida pela meia-noite civil; contar os fatos posteriores em A8/A2 como folga prevista.
- **Arquivos previstos:** `app/escala/models.py`, `app/escala/services/leitor_celula.py`, `app/ponto/services/esmeril_espelho.py` e testes da O50/O66. Censo dos leitores do previsto antes de escolher alterações adicionais.

A cópia já distingue `POS_DEMISSAO_CURA` de `POS_DEMISSAO_DP` e preserva a diferença na dispensa de falta de batida. Aproveitar essa autoridade. A atribuição atual consulta batidas a partir da meia-noite civil posterior à demissão e exige o RED noturno. `app/escala/services/leitor_celula.py:19-59`.

Se a cura exigir alterar o juiz de turno ou regra do motor, o sítio vai para DIA-DA-BATIDA-JUIZ-UNICO. `CLAUDE.md:119`, `app/docs/BACKLOG.md:1929,2553`.

### 3/4 — Nascimento e preservação do passivo, classes 1, 2, 3 e 7

- **Fonte:** portas de gerar, regenerar, editar e reverter célula. Decidir e escrever sob proteção da mesma fotografia, adquirir empresas e donos do ato exterior antes da primeira escrita, na ordem estabelecida. `app/ponto/portas/celula.py:140,267-282,663,1415`, `app/folha/export.py:599-665`, `app/chamados/models.py:3239-3283`.
- **RED:** desligamento concorrente ao regenerador; calendário/template concorrente a cron e edição; TXT concorrente nas duas ordens; holerite publicado; tranca isolada; edição e reversão de célula posterior; desfazer e snapshot que atingiriam geradora de passivo protegido. Acrescentar os dois REDs do OD4 pelo Resolver real. [nao verificado]
- **Mutantes:** dispensar proteção da fotografia; adquirir C incrementalmente em ordem inversa; adquirir C depois do UPDATE; retirar guarda de entrega ou veto de nascimento sem batida; permitir exclusão que deixe DNA órfão; retirar individualmente a releitura da empresa e da situação.
- **Arquivos previstos:** `app/ponto/portas/celula.py`, `app/ponto/management/commands/gerar_celulas.py`, `app/ponto/services/veredito_celula.py`, `app/escala/views.py`, `app/escala/services/cadastro_tipo.py`, `app/ponto/services/cadastro_futuro.py`, `app/colaboradores/services/vinculo.py` e testes da fatia.

A cópia já oferece `trava_na_ordem` para coleção de colaboradores e `empresa_relida_na_instancia` que atualiza empresa e situação. Reutilizar essas portas. `app/chamados/models.py:3270-3283`, `app/chamados/services/trava_do_colaborador.py:146-151`.

A cura geral da exclusão de geradora permanece com SETNULL-ORFA-DNA. A O50 deve recusar a composição que viole seu passivo protegido até a porta da dona oferecer a proteção. `app/docs/BACKLOG.md:2867`.

### 4/4 — Avisos verdadeiros e portão final, classe 6

- **Fonte:** retorno de `regenerar_celulas_vinculo`, propagação de `barrados` e apresentação pelo wizard. `app/ponto/portas/celula.py:157-158`, `app/escala/services/cadastro_tipo.py:324-330`, `app/escala/views_wizard.py:119-126`.
- **RED:** POST real com uma competência lavrada e um adiamento em aberta, exibindo seus respectivos motivos. Conferir também os chamadores que descartam retornos.
- **Mutante:** restaurar a mensagem genérica de competência lavrada.
- **Arquivos previstos:** `app/escala/views_wizard.py`, `app/escala/services/cadastro_tipo.py` e testes do wizard. Demais consumidores conforme o censo.

Fechar o conjunto com os quatro itens do aval, DIFF do previsto por empresa e competência, preservação da O66 e mutantes no portão final. `app/docs/BACKLOG.md:1513,1548`, `app/docs/CORTES.md:747`.

## 5. Aproveitamento da c15 e saldo

**Aproveitar da c15**, como referência para reconstrução na cópia:

- Os contraexemplos e os REDs de nascimento, proteção do passivo, entrega, O66 e DP.
- A releitura sob trava, usando a autoridade existente na cópia. `app/chamados/services/trava_do_colaborador.py:103-151`.
- O recorte de nascimento pela batida própria e o previsto zero, submetidos aos selos monetários.
- O encaminhamento pela O143, completando universo e juiz.

A correspondência exata dos testes e trechos reaproveitáveis da c15 está [nao verificado], pois a cópia não contém a árvore daquela volta. [nao verificado]

**Lista ao DP:** batidas posteriores, previsto positivo do estoque protegido e decisão individual sobre eventual diferença monetária. **Aviso:** adiamento verdadeiro do nascimento quando o ato não puder materializá-lo. `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1513,1599`.

**Outra dona:** fechamento integral dos vínculos futuros na O50-DESLIGAR-ENCERRA-TUDO; generalização das travas na O10-B-FILA e O10-D-PERMUTA-RECIPROCA; alteração do juiz do dia na DIA-DA-BATIDA-JUIZ-UNICO; integridade referencial geral em SETNULL-ORFA-DNA. `app/docs/BACKLOG.md:1512,1929,2804-2805,2867`.

O dado sustenta começar pela fatia 1/4. A dimensão exata do passivo, a ausência de casos de nascimento excepcional e o DIFF contemporâneo exigido para o pouso permanecem [nao verificado]. [nao verificado]

## 20/12 15:31 · sessao f3e649a5f78f · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | proximo: registrar o V3 e aguardar o pouso da P3 para concluir a medida | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61

## DIVERGENCIAS — 0

A divergência restante do V2 foi curada pela incorporação literal da frase corretiva do anexo x_2.

> as 35 fichas anteriores entram obrigatoriamente na reconciliacao do censo, sem prioridade propria; permanecem no lote as que tiverem violacao comprovada, com motivo e prova registrados por ficha para permanencia, saida ou lacuna [nao verificado].

Isso resolve os casos NK28 e CO45, cuja permanência exige comprovação individual. (`app/folha/porta_export.py:1428-1429`; `app/colaboradores/views.py:2044-2046,2072`; anexos x_1 e x_2.)

### 1. As cinco divergências do 0920

| Divergência | Resultado | Prova |
|---|---|---|
| Substituição do corte literal | Resolvida | O V3 substitui expressamente o item do primeiro lote. Anexo x_1; `app/docs/CORTES.md:864`. |
| Cobertura insuficiente da P3 | Resolvida | Exige censo complementar das camadas 0 e 3 e dos recálculos adicionais, inclusive NE2. Anexo x_1; `app/core/management/commands/gerar_diagrama.py:979,1066-1089`. |
| Classificação insuficiente | Resolvida integralmente | Reconciliação obrigatória das 35 fichas e inclusão explícita das lacunas de classificação. Anexo x_1; `app/core/juizes.py:1638-1643`. |
| Atribuição da violação | Resolvida por autonomia técnica | Mantida a conclusão do V2. `.claude/skills/paradas-e-avais/SKILL.md:40-46`; ADR 0004:24,26,61. |
| PRONTO inexequível pela guarda | Resolvida | Extração após o pouso, complementação pelo código, totais comprovados e lacunas explícitas. Anexo x_1; `app/core/management/commands/gerar_diagrama.py:956-1122`. |

### 2. Compatibilidade do V3

Nenhuma afirmação falsa nova identificada nos pontos verificáveis.

- **Lei escrita:** preserva a autoridade única e respeita a substituição por corte literal. (`app/docs/LEIS.md:60,140`.)
- **Corte e ADR:** preserva a camada aberta, a matriz e os selos. A substituição autorizada alcança o item do lote. (Anexo x_1; ADR 0004:19-40,61,66-73.)
- **ORDEM VIVA:** preserva a precedência das demais obras e a posição da PIRAMIDE na raia INSTRUMENTO. (`app/docs/BACKLOG.md:8-9`; `app/docs/CORTES.md:829-830`.) Alterações posteriores da ordem [nao verificado].
- **Coerência interna:** a inclusão obrigatória das 35 na reconciliação é compatível com a permanência condicionada à prova. (Anexo x_1.)

## NOTAS

### 3. Referências por linha

| Referência do V3 | Conferência na cópia | Linha viva, segundo x_4 |
|---|---|---|
| RELATO:479 | 431, lei da P1 | 479. A resposta expressa pela opção B está na linha 50. |
| CORTES.md:864 | 864, frase literal das 35 fatias | 867, início do corte. A linha do item seria 868 pela continuidade, mas seu conteúdo vivo está [nao verificado]. |
| ADR 0004:61 | 61, primeiro lote de 35 | 61, confirmado literalmente. |

As referências conferem quanto ao conteúdo demonstrado. (Anexo x_4; `app/docs/RELATO.md:2,431`; `app/docs/CORTES.md:863-864`; ADR 0004:61.)

### 4. Cumprimento do PRONTO

**Cabe já**

- Registrar o V3 em CORTES, ADR e BACKLOG.
- Preparar a reconciliação das 35 fichas e a leitura complementar pelo código e inventário P0/P2. (Anexo x_1; ADR 0004:5,61-63.)

**Depende do pouso da P3** [nao verificado]

- Extrair os achados da guarda na versão pousada.
- Consolidar a reconciliação e publicar os totais comprovados por camada, as lacunas e a lista ordenada da P4. (Anexo x_1.)

O levantamento é cumprível em somente leitura, seguido das publicações documentais previstas no aval. A P4 permanece fechada até a medida, respeitando o rito de passagem entre etapas. (Anexo x_1; `.claude/skills/paradas-e-avais/SKILL.md:47-50`.)

Pouso da P3, totais definitivos, impacto em produção e autorização do atalho v11.2 às 00:39 [nao verificado]. [nao verificado]

### 5. Texto exato para substituir o item do ADR 0004:61

> - 1o lote da P4 (aval Ronald: PIRAMIDE-LOTE-POR-CAMADA-V3-2012-1525) = toda violacao comprovada da matriz, nas quatro camadas, uma pergunta por vez, da base para cima. As 35 fichas anteriores entram obrigatoriamente na reconciliacao do censo, sem prioridade propria; permanecem no lote as que tiverem violacao comprovada, com motivo e prova registrados por ficha para permanencia, saida ou lacuna [nao verificado]. Pergunta sem camada demonstrada entra na lista como lacuna a classificar no dossie da propria fatia.

Texto fundamentado no anexo x_1 e no ADR 0004:24,61.

**Outro registro a acompanhar:** `app/docs/BACKLOG.md:2402` na cópia, linha **2404** no vivo, que ainda contém “P1 e P2 fechadas (ADR 0004, lote de 35)”. (Anexo x_4.)

**Aval conferido verde para registro.** [nao verificado]

## 20/12 15:31 · sessao 2b90807282de · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ampliar ARQUIVOS para os quatro dublês restantes | onde: app/chamados/tests/test_e3_r3_c5_sem_banco.py:159

**Construção interrompida pela D6.** O censo ampliado revelou quatro testes sem banco, fora da lista autorizada, que executam o corpo real atingido pela D1. [nao verificado]

## 1. Arquivos adicionais necessários

| Arquivo | Dublê que precisa de adequação |
|---|---|
| `app/chamados/tests/test_e3_r3_c5_sem_banco.py:159` | Colaborador sem filiação e situação. A asserção da linha 207 exige a inclusão no beco. |
| `app/chamados/tests/test_e3_degrau_dono_e_porta.py:507` | Colaborador representado exclusivamente por PK. Executa o predicado real na linha 532. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:54` | Usa colaborador sintético sem filiação e situação, fornecido por `app/chamados/tests/e3_volta7_apoio.py:50`. A adequação pode ser local ao teste. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:21` | Colaborador sem `empresa_id` e situação. A testemunha exige uma chamada à autoridade na linha 148 e a inclusão no C11 na linha 236. |

A conferência cadastral exigida pela D1 alcança esses quatro dublês. A quebra em execução permanece [nao verificado].

## 2. Demais dublês sem banco localizados

Os seguintes substituem `colabs_nunca_bateu`, cujo corpo fica fora da cura. Sem quebra prevista pela leitura estática.

- `app/chamados/tests/test_e3_r3_c4_sem_banco.py:158`
- `app/chamados/tests/test_e3_r3_c14_sem_banco.py:394`
- `app/chamados/tests/test_e3_r3_c15_sem_banco.py:86`
- `app/chamados/tests/test_e3_r3_c16_sem_banco.py:72`
- `app/chamados/tests/test_e3_r3_c17_sem_banco.py:74`
- `app/chamados/tests/test_e4a2_c5_memoria.py:83`
- `app/chamados/tests/test_e4a2_matriz_memoria.py:172`

Os dois dublês já autorizados permanecem pendentes de adequação em `app/chamados/tests/test_e3_r3_c11_sem_banco.py:245` e `app/chamados/tests/test_e3_r3_c6_sem_banco.py:295`.

## 3. Decisões

| Decisão | Situação na base |
|---|---|
| D1 | Pendente. `app/escala/services/cadastro_realidade.py:542` e `:545`. |
| D2 | Pendente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121`. |
| D3 | Pendente. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112` e `:118`. |
| D4 | Asserção antiga localizada em `app/ponto/tests/test_tela_gestao_he_filtros.py:392`. O texto correto está em `app/templates/relatorios/index.html:130`. Nenhuma outra ocorrência da frase antiga encontrada no grep. |
| D5 | Cadastro da Empresa relido sob trava na pauta, linhas 104–105. Colaborador ainda sem releitura protegida antes das escritas das linhas 152 e 157. Reatador ainda sem reconferência cadastral antes da linha 118. |
| D6 | Parada acionada pelos quatro arquivos adicionais. |
| D7 | Asserções preservadas integralmente. Nenhuma edição realizada. |

## 4. Entrega e verificação

- HEAD confirmado em `33b432fead46989f3e0f8d008cc56bdd522f7cf3`.
- Árvore limpa, conforme `git status --short`.
- `ast.parse` aprovado nos sete arquivos autorizados e nos cinco arquivos envolvidos nos bloqueios adicionais.
- T6d–T6h, RED-CERTO, mutantes e selo F5 pendentes [nao verificado].

Duas janelas de leitura excederam o limite solicitado, em `app/folha/tests/test_consumidores_competencia_paga.py:527` e `app/chamados/tests/test_e3_r3_c6_sem_banco.py:270`.

**Nenhum arquivo alterado.** A retomada precisa incluir os quatro arquivos da seção 1, autorizando exclusivamente a adequação dos dublês, com suas asserções preservadas.

## 20/12 15:30 · sessao aa7b62596f70 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: concluir o contrato de ordem dos escritores | onde: app/folha/export.py:599

# MAPA-TRAVAS — Leitura dos bloqueios

**O recorte contém 85 laudos com causas concorrentes ou transacionais demonstráveis no domínio da obra, correspondentes a 80 defeitos distintos.** Destes, 10 teriam sido interceptados pela guarda existente do Colaborador e 33 envolvem uma ordem entre entidades. A contagem é demonstrada pelo inventário abaixo. A numeração original das linhas dos laudos está [nao verificado].

A ordem Empresa → Colaborador já está expressa em `app/folha/export.py:599-603`. A ordem Colaborador → Disputa → Chamado → Pergunta também está estabelecida em `app/chamados/models.py:3239-3249`. Existem escritores cuja sequência de aquisição contraria essas ordens.

## 1. Universo examinado

Classifiquei os 232 cabeçalhos efetivamente fornecidos no x_2.

| Data | Causa concorrente ou transacional | Menção ou outro defeito | Fora do domínio | Insuficiente | Total |
|---|---:|---:|---:|---:|---:|
| 20/12 | 14 | 4 | 2 | 0 | 20 |
| 19/12 | 10 | 1 | 2 | 0 | 13 |
| 18/12 | 3 | 6 | 9 | 1 | 19 |
| 17/12 | 8 | 14 | 8 | 1 | 31 |
| 16/12 | 5 | 5 | 5 | 0 | 15 |
| 14/12 | 5 | 3 | 4 | 0 | 12 |
| 13/12 | 16 | 12 | 14 | 3 | 45 |
| 12/12 | 5 | 3 | 5 | 3 | 16 |
| 11/12 | 18 | 20 | 1 | 10 | 49 |
| 10/12 | 0 | 5 | 1 | 1 | 7 |
| 06/12 | 1 | 1 | 0 | 3 | 5 |
| **Total** | **85** | **74** | **51** | **22** | **232** |

Fonte da contagem: cabeçalhos e trechos do anexo x_2. Linhas originais dos laudos [nao verificado].

### Resultado da classificação

- **85/232 (36,6%)** têm pelo menos uma causa concorrente ou transacional demonstrável dentro do domínio.
- **147/232 (63,4%)** ficaram nas outras três categorias.
- **121 laudos adicionais** mencionam os termos pesquisados fora das seções de bloqueio e ficaram sem classificação causal, conforme o universo de 353 informado no x_2.

Os percentuais de 25,8% e 58,2% do aval x_1 permanecem medidas de ocorrência textual. A relação completa entre os universos de x_1 e x_2 está [nao verificado].

A identidade do hash foi tomada pelo diretório da cópia fornecida. A confirmação independente pelo Git está [nao verificado], pois os metadados Git estão indisponíveis.

## 2. Inventário dos defeitos por porta

Critérios utilizados:

- **OI** — ordem invertida, incluindo inversão de PKs da mesma entidade.
- **CL** — cadastro lido antes da trava, com decisão posterior sobre esse cadastro.
- **ET** — efeito fora da transação que deveria protegê-lo.
- **TA** — trava ausente em um dos participantes.
- **OU** — outra causa concorrente ou transacional, como leitura incompatível, savepoint inadequado ou contagem de escrita alheia.

**G/O** indica a quantidade de defeitos da linha interceptáveis por `exigir_colaboradores_travados` e a quantidade dependente de ordem interentidades, respectivamente. A guarda é examinada conforme sua implementação em `app/chamados/services/trava_do_colaborador.py:92-100`.

As voltas identificam os respectivos laudos `logs/<obra>/verif_<volta>/r.md` do x_2. Quando a função exata da candidata ficou cortada, a identificação está marcada como [nao verificado].

### Abreviações das obras

| Abreviação | Obra |
|---|---|
| O50 | O50-CELULA-APOS-DESLIGAMENTO |
| CP | COMPETENCIA-PAGA-UM-JUIZ |
| ABAND | DIA-FILA-ABANDONO-COMPETENCIA |
| ORF | BUG-ORFAO-COM-PAR |
| FT | FOLGA-TRABALHADA-RESOLVE |
| MSG | APP-MENSAGENS-MSG-0 |
| DIA | DIA-DA-BATIDA-JUIZ-UNICO |
| ABONO | ABONO-LE-O-CATALOGO |
| AVISO | AVISO-ABONO-EM-DIA-TRABALHADO |
| PAR | PAR-PELO-TURNO |
| PREV | PREVISTO-ZERADO-SEM-GUARDA |
| DP | DP-LOTE-SEM-TRAVA |
| LOST | LOST-UPDATE-AUSENCIA |
| SAIDA | SAIDA-NOTURNA-NO-DIA-CERTO |
| FOLHA | FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO |
| INTERV | INTERVALO-ABAIXO-DO-MINIMO-1112-0912 |
| PORTA | PORTA-DO-EXPORT-SEM-BECO |
| BO | BO-[nome]-DESTRAVA |
| API | API-RETIDOS-ROTULO |
| ATOM | ATOMICIDADE-PORTA-NO-MAIN |
| ATELA | ATELA-PERGUNTA-PROPRIA-SEM-PAR |

### 2.1. Tabela consolidada

A coluna de laudos conta a incidência em cada porta. Um laudo com defeitos em duas portas aparece nas duas linhas.

| Porta | Defeitos | Laudos | Obras e voltas | Classe | G/O | Causa e evidência |
|---|---:|---:|---|---|---:|---|
| `ponto/portas/celula.py::regenerar_celulas_vinculo` | 1 | 2 | O50 c3, c15b | TA | 1/1 | Regeneração pode usar cadastro anterior ao desligamento. C é condicionado à existência de cobrança viva. `app/ponto/portas/celula.py:267-285,341-345`. |
| `ponto/portas/celula.py::gerar_celulas_periodo` | 1 | 1 | O50 c3 | TA | 1/1 | Materializa vínculos e colaboradores antes de criar células, sem nova trava do dono. `app/ponto/portas/celula.py:1435-1471`. |
| `ponto/portas/celula.py::_travar_donos_da_celula` | 1 | 1 | O50 c15b | OI | 0/0 | Ordenação de cada aquisição isolada permite acrescentar PK menor ao conjunto já travado. Função da candidata [nao verificado]. Contrato correspondente em `app/chamados/models.py:3277-3306`. |
| `escala/services/cadastro_tipo.py::salvar_tipo` | 1 | 1 | O50 c15d | OI | 0/1 | Inversão no ato completo de alteração do template. Propagação da cópia em `app/escala/services/cadastro_tipo.py:325-372`. Sequência integral da candidata [nao verificado]. |
| `chamados/views_cobrar.py::validar_inline` | 1 | 1 | O38 dz4 | OU | 0/0 | Contagem acumulada e estado final podem representar instantes diferentes da validação das irmãs. `app/chamados/views_cobrar.py:204-232`. |
| `chamados/services/validacao.py::validar_pergunta` | 2 | 2 | O38 dz2, SAIDA c6 | ET × 2 | 0/0 | Validação anunciada antes de desfecho posterior que pode desfazê-la. Plantio da âncora e fallback. `app/chamados/services/validacao.py:827-866`; função exata do fallback dz2 [nao verificado]. |
| `pautas/management/commands/pauta_folga_nao_definida_exportada.py::Command._rodar` | 2 | 2 | CP m4, m5 | CL, TA | 1/1 | Corte anterior à trava e filiação empresarial alterada entre consultas. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:92-115`; `app/escala/services/cadastro_realidade.py:538-545`. |
| `chamados/reconciliador.py::consumir_eventos_celula` | 1 | 1 | CP m4 | CL | 0/0 | Limite de HE consultado na foto anterior à aquisição da trava da etapa financeira. Trecho da candidata em `app/chamados/reconciliador.py:1721`; estrutura atual em `app/chamados/reconciliador.py:1710-1718`. |
| `ponto/management/commands/marcar_abandono_provisorio.py::Command.handle` | 3 | 4 | CP m4, ABAND ab2, LOST c4, c6 | CL, OI × 2 | 0/2 | Empresa desatualizada, ordem C→Empresa e ordenação por nome em vez de PK. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-45,71-112`. |
| `folha/services/competencia_paga.py::K10` | 1 | 1 | CP k3 | OU | 0/0 | Substituição concorrente de TXT pode produzir falso negativo na leitura de competência continuamente entregue. Arquivo histórico `app/folha/services/competencia_paga.py:49`; ausente nesta cópia [nao verificado] quanto à implementação da candidata. |
| `ponto/services/declarar_dia.py::_escrever_folga` | 1 | 2 | FT ft5, ORF or8_b | OI | 0/1 | Colaborador antes de entrar na regeneração que pode pedir Empresa. `app/ponto/services/declarar_dia.py:188-193`; `app/ponto/portas/celula.py:267-279`. |
| `chamados/services/disputa_emissao.py::_abrir_ou_agregar_disputa` | 1 | 1 | ORF or7 | OU | 0/0 | Outra emissão substitui evidência agregada antes da leitura usada na retratação. `app/chamados/services/disputa_emissao.py:592-619`. |
| `chamados/models.py::DisputaSupervisao.anotar_contexto / renovar_contexto` | 1 | 1 | ORF or8_a | TA | 1/0 | Gravação do JSON inteiro com foto antiga pode apagar evidência acrescentada por outro escritor. `app/chamados/models.py:2602-2626`; `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`. |
| `chamados/reconciliador.py::<retratação da evidência>` | 2 | 2 | ORF or7, or8_a | TA × 2 | 0/1 | Retratação atravessa entrega e pode perder nova entrada aberta depois da última leitura. Função exata da candidata [nao verificado]; trecho histórico `app/chamados/reconciliador.py:1963-1973`. |
| `chamados/services/disputa_emissao.py::criar_ou_atualizar_disputa` | 1 | 1 | ORF or2 | TA | 0/0 | Saída física pode nascer enquanto a emissão conserva C. `app/chamados/services/disputa_emissao.py:704-743`; `app/ponto/registro_batida.py:222-230`. |
| `ponto/services/fechamento.py::aprovar / aprovar_lote / reabrir / trancar_periodo` | 1 | 2 | FT ft5, PAR v6_8b | TA | 0/1 | Escritores de carimbo fora da proteção comum de Resolver e TXT. `app/ponto/services/fechamento.py:1621-1676,1759-1788`. |
| `ponto/services/veredito_celula.py::veredito_celula` | 1 | 1 | FT ft2 | TA | 0/1 | Resolver consulta e escreve sob C, concorrendo com entrega sob Empresa. `app/ponto/services/veredito_celula.py:365-399`; `app/folha/views.py:157`. |
| `api/views.py::<GET da pergunta no app>` | 1 | 1 | BO-ROTULO-FILA-DO-VERIF-RF2 i5 | OU | 0/0 | Pergunta e saldo de correções lidos em consultas incompatíveis. `app/api/views.py:986,1007-1011`; `app/chamados/services/pergunta_no_app.py:50-67`. Função exata [nao verificado]. |
| `ponto/views.py::<aprovação de ausência em lote>` | 1 | 1 | AVISO g2 | ET | 0/0 | Itens anteriores confirmados, item corrente revertido e resposta interrompida pela consulta do aviso. Entrada correspondente em `app/ponto/views.py:2361`; linha histórica da exceção [nao verificado]. |
| `ponto/services/ausencia.py::_pauta_de_ferias_recusada` | 1 | 1 | ABONO a9 | ET | 0/0 | Erro SQL da Pauta engolido pode desfazer os dias aceitos enquanto o agendamento permanece. A cópia contém savepoint em `app/ponto/services/ausencia.py:1665-1681`. |
| `ferias/services.py::_trocar_janela` | 1 | 1 | ABONO a8g_a | OI | 0/1 | Remarcação conserva trava anterior à solicitação da entrega. `app/ferias/services.py:711-746`; `app/ponto/services/ausencia.py:1624-1625`. |
| `ponto/services/cartorio.py::_julgar_colab_corpo` | 1 | 1 | ABONO a7 | ET | 0/0 | Nova recusa após alteração do catálogo pode chegar depois do push. `app/ponto/catalogo/ausencias.py:257-295`; `app/escala/utils.py:1310-1313` no trecho histórico. |
| `chamados/reconciliador.py::reemitir_chamado_do_dia` | 3 | 3 | MSG j2, c9, c10 | OU × 3 | 0/0 | Dedup anterior à trava, autorização vencida na passagem de costura para nascimento, SQL sem savepoint. `app/chamados/reconciliador.py:1141-1208`. |
| `ponto/management/commands/emitir_furo_retroativo.py::Command.handle` e `supra_juiz.py::Command.handle` | 1 | 1 | DIA j1 | OU | 0/0 | Primeira PK selecionada posteriormente pode estar ausente do mapa histórico. A cópia usa o próprio mapa em `app/ponto/management/commands/emitir_furo_retroativo.py:59-65` e `app/ponto/management/commands/supra_juiz.py:109-115`. |
| `colaboradores/management/commands/corrigir_escala_retroativa.py::Command._aplicar` | 1 | 1 | O317 f5 | OI | 1/1 | Atomic externo da candidata conserva UPDATE do vínculo antes de pedir Empresa/C. `app/colaboradores/services/vinculo.py:1012-1019`; `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212-234`. |
| `relatorios/management/commands/selo_leitores_no_mesmo_numero.py::Command.handle` | 1 | 1 | PORTA c8b | TA | 0/1 | Medição consulta entrega antes de travar retrato, concorrendo com TXT. Entrada em `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:104-120`; trava de entrega em `app/folha/export.py:599-619`. |
| `ponto/registro_batida.py::registrar_batida` | 2 | 2 | PORTA c6, SAIDA c17 | ET, OU | 0/0 | Intervalo entre commit e relavra de HE, e mudança da fronteira transacional da lavra comum. `app/ponto/registro_batida.py:228-241,267,408`. |
| `folha/management/commands/lavrar_retrato_folha.py::Command.handle` | 1 | 1 | BO c8 | TA | 0/1 | Entrega pode intercalar a consulta e a gravação da projeção. `app/folha/management/commands/lavrar_retrato_folha.py:64-79`. |
| `escala/views.py::_pessoas_por_tipo` | 1 | 1 | O122-ETAPA-2 c5 | OU | 0/0 | Catálogo e vínculos carregados em instantes diferentes. `app/escala/views.py:166-195,224-234`. |
| `chamados/services/passivo_validado.py::reparar / _trabalhar_o_par` | 3 | 3 | PAR v6_22b, INTERV c1, c3 | ET, OI × 2 | 0/2 | Dupla lavra, C→Empresa na REGEN e regressão de ordem no ensaio multiempresas. `app/chamados/services/passivo_validado.py:430-449,521-551`. |
| `ponto/services/fechamento.py::invalidar_previsto / invalidar_fechamento` | 4 | 4 | PREV c7, c9, c10, c11 | TA, OU, CL × 2 | 0/3 | Entrega entre guarda e UPDATE, `skip locked`, transferência entre empresas livres e transferência para empresa guardada. `app/ponto/services/fechamento.py:2007-2079`. |
| `api/views.py::api_espelho_v2` | 1 | 1 | ESPURIA-TELA-RETRATADA-UM-JEITO f2 | OU | 0/0 | Uma PK pode aparecer viva e retratada, ou desaparecer de ambas as listas. `app/api/views.py:1428,1540-1542`. |
| `ponto/services/ausencia.py::espelhar_ferias` | 1 | 1 | O10-D-PERMUTA-RECIPROCA j7 | TA | 1/1 | Férias confirmadas entre seleção e escrita da permuta. A cópia agora toma os donos em `app/ponto/services/ausencia.py:1624-1625`. |
| `chamados/management/commands/backfill_fio_morto_e4b.py::Command.handle` | 2 | 2 | API c8, ATOM c3 | OU × 2 | 0/0 | Oferta perdida antes de formar executáveis e recuperação por dia comprometida por savepoint manual. `app/chamados/management/commands/backfill_fio_morto_e4b.py:448,488-489,523,535-576`. |
| `ponto/services/veredito_celula.py::veredito_celula` e Haiku | 1 | 1 | AVISO c3 | ET | 0/0 | Consulta do aviso posterior ao commit pode devolver erro com ausência gravada. Cura do Resolver em `app/ponto/services/veredito_celula.py:535-543`. |
| `ponto/services/fechamento.py::restaurar_fechamento` | 1 | 1 | PAR v6_17b | TA | 0/1 | Restauração concorrente altera mensal conferido pelo TXT. `app/ponto/services/fechamento.py:1698-1756`; `app/ponto/management/commands/desvio_o68b.py:192-199`. |
| `folha/views.py::gerar_dominio_txt` | 1 | 1 | PAR v6_16b | OU | 0/0 | Rollback da Pauta de recusa pela exceção do atomic externo. Trecho histórico `app/folha/views.py:103-105,195`; fronteira atual específica [nao verificado]. |
| `ponto/services/fechamento.py::recalcular_fechamento_mes` | 1 | 1 | PAR v6_15b | CL | 0/1 | Apuração anterior à trava pode repor HE já zerada. `app/ponto/services/fechamento.py:991,1105-1141`. |
| `ponto/services/regularizacao.py::regularizar_turno_orfao` | 2 | 3 | DP c2, c5, c11 | OI × 2 | 1/2 | Justificativa→Colaborador contra lote C→D→Chamado→Justificativa, e retorno concorrendo com falta intermediária. `app/ponto/services/regularizacao.py:87-126`. |
| `ponto/admin.py::JustificativaAdmin` | 3 | 3 | DP c7, c9, c10 | OI × 3 | 1/3 | Edição na ordem inversa, exclusão com donos cruzados e aprovação que pede segundo colaborador tarde. O admin da cópia é somente leitura. `app/ponto/admin.py:19-23`; `app/core/admin.py:59-67`. |
| `ponto/portas/he.py::revogar_recusa_do_sistema` | 1 | 1 | PAR v6_5b | OI | 0/1 | C tomado antes da Empresa exigida pela relavra. `app/ponto/portas/he.py:151-167,542-550`. |
| `colaboradores/views.py::vincular_posto` | 1 | 1 | TROCA-DE-POSTO-SEM-VINCULO c2 | ET | 0/0 | Posto e histórico confirmados antes de falha no carregador da resposta. `app/colaboradores/views.py:357-377,401-421`. |
| `ponto/services/ausencia.py::_lancar_ausencia` | 1 | 1 | LOST c9 | ET | 0/0 | PDF novo pode sobreviver ao rollback da ausência. Limpezas atuais em `app/ponto/services/ausencia.py:731-746,770-775`. |
| `ponto/services/justificativa.py::enviar_justificativa_colaborador` | 1 | 1 | DP c6a | OI | 0/1 | API Justificativa→Chamado contra lote Chamado→Justificativa. `app/ponto/services/justificativa.py:71-73,132-133`. |
| `ponto/management/commands/detectar_ausencias.py::_abrir_chamado` | 1 | 1 | DP c6b | ET | 0/0 | Push síncrono antes da confirmação da rejeição. `app/ponto/management/commands/detectar_ausencias.py:787-799`. |
| `ponto/signals.py::_cartorio_post_save_justificativa` | 1 | 2 | DP c3d, c4 | OU | 0/0 | Consulta SQL síncrona fora do savepoint adequado pode reverter rejeição anunciada. `app/ponto/signals.py:97-114,200-204`. |
| `ponto/services/ausencia.py::rejeitar_ausencias_de_ferias` | 1 | 1 | LOST c3b | OI | 1/1 | Cancelamento Ausência→Empresa→C contra correção Empresa→C→Ausência. `app/ponto/services/ausencia.py:1750-1773`. |
| `ponto/services/ausencia.py::_abrir_ato` | 1 | 1 | LOST c2b | OI | 1/1 | Portas genéricas prolongavam trava de Ausência antes de pedir os donos pelo sinal. `app/ponto/services/ausencia.py:128-144`. |
| `ponto/services/veredito_celula.py::resolver_horario` | 1 | 1 | SAIDA c46 | OU | 0/0 | Rollback externo apaga motivo persistido e ocorrência da recusa. `app/ponto/services/veredito_celula.py:249-264,295-308`; `app/chamados/services/acoes_disputa.py:405-445`. |
| `pautas/management/commands/pauta_pago_x_devido_exportada.py::_medir` | 1 | 2 | PAR he_c5, he_c6 | OU | 0/0 | Insumos mudam entre as duas contas, atribuindo diferença à cura erroneamente. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:93-130,198-214`. |
| `chamados/services/becos.py::fechar_beco_da_disputa` | 1 | 2 | SAIDA c18, c31 | ET | 0/0 | Callback fecha disputa com irmã pronta ainda sem plantio. `app/chamados/services/becos.py:80-94`; `app/chamados/signals.py:253-265`. |
| `chamados/services/materializacao.py::_materializar_uma` | 1 | 1 | SAIDA c28 | OU | 0/0 | Memo de data pode sobreviver à releitura do objeto sob trava. `app/chamados/services/materializacao.py:2098-2122`. |
| `chamados/services/materializacao.py::materializar_perguntas_validadas_da_disputa` | 3 | 3 | SAIDA c10, c11, c24 | OU × 2, ET | 0/0 | Colisão sem reconfirmação, contagem de escrita de terceiro e beco fechando antes da quitação. `app/chamados/services/materializacao.py:2463-2495`. |
| `chamados/services/fio.py::processar_post_fio` | 1 | 1 | SAIDA c21 | OU | 0/0 | Atomic externo retira independência do commit da saída anterior. `app/chamados/services/fio.py:870-883`. |
| `chamados/services/relavra_via.py::desfazer_carimbo_sem_lastro` | 1 | 1 | SAIDA c1 | TA | 0/1 | Leitura da entrega sem a trava Empresa no caminho consumidor. `app/chamados/services/relavra_via.py:223-247`. |
| `escala/utils.py::montar_grade_prevista_periodo` e `ponto/services/adesao.py::primeira_batida` | 1 | 1 | DIA a6 | OU | 0/0 | Batida viva numa leitura e retratada na seguinte deixam universos incompatíveis. `app/ponto/supra_juiz.py:385`; função exata do comando histórico [nao verificado]. |
| `core/signals.py::_feriado_capturar_data_da_celula / _feriado_regenerar_futuras` | 1 | 3 | FOLHA c42, c43, c61 | ET | 0/0 | Alias e fronteira de rollback divergentes entre leitura, escrita e sinal. `app/core/signals.py:15-37`; `app/core/feriados.py:86-93`. |
| `ponto/management/commands/aplicar_janela_he_total.py::Command.handle` | 2 | 4 | FOLHA c31, c32, c33, c34 | ET × 2 | 0/0 | Publicação disco×banco e remoção de pendente sem conferir a autorização na trilha. `app/ponto/management/commands/aplicar_janela_he_total.py:77-89,116-145`; função histórica de limpeza [nao verificado]. |
| `ponto/portas/celula.py::salvar_e_emitir` | 1 | 1 | FOLHA c83b | ET | 0/0 | Callback posterior pode perder a retenção da foto da lavra original. `app/ponto/portas/celula.py:1557-1575`. |
| `ponto/services/cartorio.py::julgar_colab / julgar_celula` | 1 | 1 | ATELA c8 | TA | 0/1 | Entrega entre consulta da guarda e gravação do marcador. Ordem e releitura atuais em `app/ponto/services/cartorio.py:1066-1103,2445-2469`. |
| **Total** | **80** | **92 incidências** | **85 laudos únicos** | | **10/33** | |

### 2.2. Distribuição por classe

| Classe | Defeitos distintos |
|---|---:|
| Ordem invertida | 18 |
| Cadastro lido antes da trava | 6 |
| Efeito fora da transação | 17 |
| Trava ausente | 16 |
| Outra causa concorrente ou transacional | 23 |
| **Total** | **80** |

Contagem derivada da tabela 2.1.

Deduplicatei também três defeitos demonstrados por obras diferentes:

- Inversão do passivo validado entre PAR e INTERV. `app/chamados/services/passivo_validado.py:430-449,544-551`.
- Inversão da regularização de retorno reapresentada em DP c2 e c11. `app/ponto/services/regularizaca

[truncado em 20000 de 41914 caracteres]

## 20/12 15:29 · sessao de37a27b69ee · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar REDs, mutantes e conferir D8 | onde: app/ponto/tests/test_intervalo_identidade_f21d.py:356

## 1. Construção

**Obra INTERVALO-PRE-ASSINALADO-CONTRATO**

Base conferida na cópia `64b6ef1790a758c80bc153a5979683d1d9ea950f`.

| Decisão | Implementação |
|---|---|
| D1 | A impressão incorpora a família elegível e a duração aplicável, lidas pela mesma função que alimenta a publicação dos marcos escalares. `app/ponto/juiz_batida.py:342,848`, `app/ponto/services/cartorio.py:596` |
| D2 | A inclusão exige versão ≥ 6 e DNA com `intervalo_livre=True`. A reprodução das versões anteriores respeita esse recorte. A fotografia entregue fica protegida. `app/ponto/services/cartorio.py:596,1438,1457` |
| D3 | `entrada_de_marco` recupera a identidade escalar pelo motivo. `_marco_faltante` continua devolvendo somente a hora. `app/chamados/juizes.py:601,618` |
| D4 | O materializador utiliza o tipo da identidade escalar sem comparar sua resposta com as pontas nominais. `app/chamados/services/materializacao.py:556,560` |
| D5 | Retratação, marcação de órfãs, relavratura e projeções conservam a identidade escalar. `app/ponto/supra_juiz.py:148`, `app/ponto/management/commands/reconciliar_grade.py:468`, `app/escala/services/regeneracao.py:198` |
| D6 | Predicado compartilhado `marco_escalar`, localizado no módulo de marcos existente. Juízes novos = 0. `app/ponto/marcos.py:57` |

### Decisões de implementação

- A comparação das cobranças escalares utiliza motivo, tipo, hora e classe do marco. A comparação nominal conserva o comportamento histórico, inclusive o selo em que horários iguais dispensam a relavratura. `app/ponto/management/commands/reconciliar_grade.py:470`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:326`.
- O reconciliador recebe as identidades escalares da ata, inclusive quando a grade nominal considera o dia completo. A emissão dessas identidades segue pela fábrica do cartório. `app/ponto/management/commands/reconciliar_grade.py:189,242`.
- A proteção da competência entregue alcança também mudanças de duração que continuam sem produzir faltas escalares. `app/ponto/services/cartorio.py:1469`, `app/ponto/tests/test_intervalo_identidade_f21d.py:111`.

## 2. REDs entregues

Arquivo [test_intervalo_identidade_f21d.py](ponto/tests/test_intervalo_identidade_f21d.py).

| Teste | Evidência exigida | [nao verificado]
|---|---|
| T1 | Edição real de 295 para 60, relavratura ordinária, impressão diferente e nascimento das duas perguntas. `:77` |
| T1 — controles | Edição sem alteração efetiva, sentido inverso, entregue, reprodução da impressão anterior e hashes da BASE. `:83,104,111,124,147` |
| T2 | Respostas às 12h e 13h pelas portas de resposta e validação, com plantio S12h/E13h e testemunhas na ata. `:172` |
| T2 — nominal | Recusa por marco oposto. `:203` |
| T3 | Regeneração real, marcador das órfãs, projeções, reconciliador, relavratura e texto de retratação. `:221` |
| T4 | Dois vínculos com célula geradora, turno partido e contraexemplo de sobreposição sem célula. `:318,339,356` |

A execução dos testes e os motivos observados dos REDs permanecem **[nao verificado]**. [nao verificado]

## 3. Mutantes para o Code

Todos descritos para aplicação individual. Execução e morte efetiva **[nao verificado]**.

| Mutante | Trecho correto → trecho mutado | Asserção que deve matar |
|---|---|---|
| M1 | `(... intervalo_duracao ...)` → imprimir somente `intervalo_duracao[0]`, a família. `app/ponto/services/cartorio.py:597` | T1 exige `carimbadas > 0` e impressão diferente após a correção. `app/ponto/tests/test_intervalo_identidade_f21d.py:95` |
| M2 | `hora or marco_escalar(_mk)` → `hora`. `app/chamados/juizes.py:618` | T2 exige a entrada escalar inteira devolvida pelo motivo. `app/ponto/tests/test_intervalo_identidade_f21d.py:177` |
| M3 | `if marco_escalar(_e): return t1, False` → suprimir esse retorno. `app/chamados/services/materializacao.py:560` | T2 exige validação bem-sucedida da volta e o plantio das quatro batidas. `app/ponto/tests/test_intervalo_identidade_f21d.py:190` |
| M4 | `Counter(map(identidade, velho)) == Counter(map(identidade, novo))` → `sorted(m.get('hora') for m in velho) == sorted(m['hora'] for m in novo)`. `app/ponto/management/commands/reconciliar_grade.py:478` | T3 exige `ORFA_JA_CONFERE=1` para as duas identidades com hora `None`. A ordenação restaurada expõe o `TypeError`. `app/ponto/tests/test_intervalo_identidade_f21d.py:240` |
| M5 | Remover `regra is not None and regra >= VERSAO_INTERVALO_ESCALAR` da inclusão na impressão. `app/ponto/services/cartorio.py:596` | T1 exige que a reprodução da versão 5 devolva exatamente a impressão anterior. `app/ponto/tests/test_intervalo_identidade_f21d.py:144` |
| M6 | Suprimir o ramo de retratação que reconhece `escalares`. `app/ponto/supra_juiz.py:148` | T3 exige que o texto nomeie o intervalo por duração e seus dois motivos. `app/ponto/tests/test_intervalo_identidade_f21d.py:257` |

## 4. D8 — achado financeiro

**Contraexemplo identificado por leitura do código, com teste construído pela alimentação real.** A reprodução executada permanece [nao verificado]. `app/ponto/tests/test_intervalo_identidade_f21d.py:356`.

O caso contém duas vigências sobrepostas, uma comercial contínua e outra de turno partido, em um dia sem célula geradora.

1. O carregador admite as duas vigências, inclusive a encerrada cuja data final cobre o dia. `app/escala/alimentacao.py:150`.
2. Sem célula geradora, a apuração pode entregar o mesmo dia às duas fatias. `app/ponto/services/fechamento.py:297,330`.
3. O motor contínuo publica `decisao_intervalo`. O partido possui seu próprio cálculo de período. `app/ponto/motor_calculo_v2.py:2291,3401,3726`.
4. A composição reúne os períodos das duas fatias. A alimentação pode ativar `he_publicada` pela decisão do contínuo e somar também a HE do partido. `app/ponto/services/fechamento.py:429`, `app/ponto/calculador/alimentacao.py:617,722`.

O teste do achado exige períodos dos dois grupos e HE50 publicada superior à soma dos períodos com decisão. A fixture utiliza os carregadores reais de células e vínculos. `app/ponto/tests/test_intervalo_identidade_f21d.py:364,385,397`.

A incidência desse caso na produção, os valores efetivamente pagos e sua presença em competências entregues estão **[nao verificado]**.

Conforme D7 e D8, a cura financeira permanece pendente. Os arquivos do motor e do calculador estão fora do diff.

## 5. Leis da escrita

**O cadastro é relido sob a trava? Sim, pelas entradas ordinárias de produção.**

- O lote e a lavra unitária entram com `reler_lote=True`. `app/ponto/management/commands/processar_cartorio.py:71`, `app/ponto/services/cartorio.py:2609`.
- A trava do colaborador antecede a releitura das células e a consulta do vínculo. O carregador consulta a geradora junto com o tipo de escala. `app/ponto/services/cartorio.py:1103,1113`, `app/escala/servico_jornada.py:48`.
- O vínculo carregado é reutilizado entre as passadas do mesmo ato. O teste exige uma única consulta no recorte escalar e nenhuma consulta adicional no controle de versão anterior. `app/ponto/services/cartorio.py:1113,1120`, `app/ponto/tests/test_intervalo_identidade_f21d.py:101,155`.

A exclusão de toda possível edição concorrente do tipo de escala por outras portas permanece [nao verificado].

Os escritores existentes continuam responsáveis pela ata, impressão e contexto do chamado. `app/ponto/services/cartorio.py:2298,2327`, `app/ponto/management/commands/reconciliar_grade.py:501`.

## 6. Entrega e verificação

- **11 arquivos com sintaxe conferida**, mediante `compile()` em memória, sob `PYTHONDONTWRITEBYTECODE=1`.
- `git diff --check` passou. [nao verificado]
- Suite, Ruff, execução dos REDs e mutantes **[nao verificado]**. [nao verificado]

**Parecer do construtor:** cura D1–D6 escrita, controles entregues e achado D8 encaminhado para reprodução pelo Code. A homologação depende dos REDs, mutantes, inteira e opus verificador.

## 20/12 15:29 · sessao dd9a8dd59154 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: redesenhar | proximo: medir o alcance por classe e reconstruir as quatro exigencias do aval nas autoridades existentes | onde: app/ponto/portas/celula.py:400

## 1. Decisão do laço

**DECIDIDO PELA LEI — LEI-AKITA 1, 6 e 9, PARADA 3(c), ENTRADA-E-LACO-POR-CLASSE — REDESENHAR | contestavel.** `CLAUDE.md:11-32,162-179,204-241`; `app/docs/CORTES.md:854-859`.

A redução decidida na c13 resolveu problemas dos selos e da edição humana, mas a c15 continua apresentando a mesma classe de problemas de concorrência e leitura decisória. Surgiram também defeitos de classificação monetária e de integridade do passivo. `x_3_laco_c13.md`, seções 1 e 2; `app/ponto/portas/celula.py:400-443,500-523`; `app/ponto/calculador/regras.py:398-454`.

O redesenho conserva o aval dos quatro itens e exige uma construção centrada nas fontes existentes. O resultado da medição contemporânea pode reduzir a extensão das curas estruturais, conforme o corte de impacto do laço. `app/docs/CORTES.md:744,854-859`; `CLAUDE.md:175-179,233-241`.

### Consolidação dos bloqueios

Os 13 bloqueios informados pelas quatro partes agrupam-se em oito classes. As duas ocorrências de OD4 são manifestações distintas da primeira classe.

| Classe | Ocorrências dos laudos | Parecer |
|---|---|---|
| 1. Fotografia decisória desatualizada | a.B1, a.B2, b.B1 | Dois selos faltantes e um defeito de produção |
| 2. Inversão de travas no ato composto | b.B2, d.B2 | Confirmado |
| 3. Guarda ordinária da competência exportada | b.B3 | Comportamento confirmado, atribuição à O50 contestada |
| 4. Universo incompleto do DP | a.B3, também c.F3 | Confirmado |
| 5. Classificação monetária indevida | c.B1, c.B2 | Confirmado com condições adicionais |
| 6. Aviso falso de adiamento | c.B3, d.B1 | Confirmado |
| 7. Geradora apagada e DNA órfão | d.B3 | Confirmado |
| 8. Segundo juiz do dono | d.B4 | Confirmado |

Fontes da consolidação por classe nas seções seguintes.

## 2. Classes, contraexemplos, origem e destino

### Classe 1 — Fotografia decisória desatualizada

#### 1A. OD4 — empresa

**O código da c15 está correto neste ponto. O mutante revela falta de selo.** `app/ponto/services/veredito_celula.py:372-374`.

Contraexemplo refeito:

1. O Resolver HTTP carrega o colaborador uma vez e reutiliza a instância durante o lote. `app/ponto/views.py:3498-3509,3561-3576`.
2. Entre dois atos, o corte da mesma empresa muda de 21 para 26. Existe escritor produtivo desse cadastro. `app/colaboradores/views.py:551-578`; `app/colaboradores/services/estrutura.py:18`.
3. Para 22/10, o corte antigo indica competência 11 e o novo indica competência 10. `app/ponto/janelas.py:22-74`.
4. A trava relê o dono, mas a recusa por mudança de empresa compara seu identificador. Os atributos da mesma empresa podem ter mudado. `app/ponto/portas/celula.py:179-198`; `app/chamados/services/trava_do_colaborador.py:135-141`.
5. Sem a atribuição retirada pelo OD4, o juiz da tranca utiliza a empresa antiga armazenada na instância. `app/chamados/juizes.py:1119-1123,1172-1203`.
6. Se a competência 10 estiver trancada e a 11 aberta, o Resolver pode ultrapassar sua guarda inicial. `app/ponto/services/veredito_celula.py:379`.

**Guarda anterior ou posterior relevante:** flip e registro de batida possuem guarda própria que consulta novamente a competência pelo identificador da empresa. Portanto, o exemplo original precisa distinguir fechamento mensal aprovado/exportado de tranca isolada. `app/ponto/janelas.py:86-104`; `app/ponto/services/flip_batida.py:20-44`; `app/ponto/registro_batida.py:202-210`.

O caminho por ausência justificada, numa competência exclusivamente trancada, demonstra o risco restante porque essa porta possui tratamento próprio da tranca. `app/ponto/services/ausencia.py:457-486`; `app/ponto/services/veredito_celula.py:506-518`.

**Destino:** O50, selo obrigatório sobre a releitura introduzida pela obra. Escrita efetivamente ocorrida em produção [nao verificado].

#### 1B. OD4 — situação

**Também falta selo. A linha necessária está presente na c15.** `app/ponto/services/veredito_celula.py:373`.

Contraexemplo refeito:

1. Resolver carrega pessoa ativa e aguarda C.
2. Outra transação efetiva o desligamento antes da data do dia em julgamento. A operação toma C e grava a situação. `app/colaboradores/services/desligamento.py:156-184,230-232`.
3. Existe vínculo com início posterior à demissão, que a porta corrente conserva. `app/colaboradores/services/vinculo.py:893-903`.
4. O dia ainda carece de célula. O mutante relê `data_demissao`, mas conserva a situação ativa da instância antiga.
5. A grade associa essa instância aos vínculos carregados. `app/escala/utils.py:1442-1444`.
6. A autoridade de dia de trabalho pode recorrer ao previsto do vínculo, pois o juiz de desligamento recebe situação antiga. `app/escala/models.py:1241-1246,1283-1287`; `app/colaboradores/services/desligamento.py:27-41`.
7. O Resolver pode chegar ao plantio manual de batida. `app/ponto/services/veredito_celula.py:391-407,446-498`.

A guarda posterior de geração de célula ocorre no ramo que precisa materializar célula para pergunta aberta. Um ato sem essa pergunta não depende desse nascimento para alcançar o escritor de batida. `app/ponto/services/veredito_celula.py:521-528`; `app/ponto/views.py:3498-3509`.

**Destino:** O50, selo obrigatório da situação relida. Ocorrência produtiva medida [nao verificado].

#### 1C. Regenerador sem serialização

Aqui existe **defeito no código da própria c15**.

1. O regenerador carrega vínculo, colaborador, lavra e células. `app/ponto/portas/celula.py:355-400`.
2. Todas as células existem e inexiste cobrança viva. A porta dispensa C. `app/ponto/portas/celula.py:402-424`.
3. Outra transação efetiva desligamento.
4. A primeira conserva a fotografia ativa e a vigência antiga.
5. O veto pós-demissão recebe essa fotografia e deixa o ato seguir.
6. O `save(update_fields=...)` pode reescrever trabalho, DNA e geradora de uma célula agora pertencente ao passivo. `app/colaboradores/services/desligamento.py:156-184,230-232`; `app/ponto/portas/celula.py:428-443,495-523`.

A releitura anterior à decisão de dispensar C não protege o intervalo posterior. O teste existente exige ausência de trava nesse caso e o teste de desligamento prévio cobre outro instante da corrida. `app/ponto/tests/test_o50_celula_apos_desligamento.py:666-714,764-775`.

A reescrita sem trava é apontada como herdada pelo laudo b. A comparação direta com a main [nao verificado]. O compromisso novo de preservar o passivo torna esse caminho bloqueante nesta obra. `app/docs/BACKLOG.md:1513`; `x_2_aval_literal.txt`, item 2.

**Destino:** O50. A decisão e a escrita precisam compartilhar proteção suficiente para cumprir o veto. O custo dessa proteção deve ser tratado junto da classe 2.

**Par com x_3:** seção 1.1, K10c/D1. Em ambos os casos a decisão utiliza fotografia que pode ter perdido validade antes da escrita. A releitura do OD4 trata a mesma classe em outro objeto. `app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`; `app/ponto/portas/celula.py:901-925`.

---

### Classe 2 — Inversão de travas no ato composto

**Confirma b.B2 e d.B2.**

#### Calendário contra cron

1. O calendário percorre vínculos em um atomic exterior. `app/escala/views.py:627-655`.
2. A ordem padrão dos vínculos pode apresentar primeiro o colaborador de PK 20. `app/escala/models.py:1150`.
3. A troca de calendário toma C(20). `app/colaboradores/services/vinculo.py:488-496`.
4. O cron adquire E e inicia a aquisição ordenada dos donos, tomando C(10) e esperando C(20). `app/ponto/management/commands/gerar_celulas.py:350-374`; `app/chamados/models.py:3293-3297`.
5. O calendário chega ao segundo colaborador e espera C(10), mantendo C(20).

Ordenar os PKs novos em cada chamada não ordena o conjunto adquirido pela transação inteira. `app/ponto/portas/celula.py:185-193`.

#### Template contra edição

1. `salvar_tipo` mantém atomic exterior. `app/escala/services/cadastro_tipo.py:142,324-330`.
2. Regenera uma célula existente sem C.
3. O UPDATE toma a trava da célula.
4. O suplemento futuro tenta adquirir C, inclusive quando a seleção de futuras é vazia.
5. A edição concorrente pode deter C e esperar aquela célula.

`app/escala/services/cadastro_tipo.py:342-374`; `app/ponto/portas/celula.py:402-424,500-523,876,910`; `app/ponto/services/cadastro_futuro.py:23-40,59-65`.

Existe entrada produtiva pelo wizard e pelo cron. `app/escala/views_wizard.py:97-109`; `app/config/crons.py:467`.

O efeito comprovado por leitura é a possibilidade de ciclo de espera. Deadlock ocorrido, perda financeira ou corrupção persistida [nao verificado].

O laudo atribui as aquisições adicionais à O50. A comparação independente com a main [nao verificado].

**Destino:** curar nesta obra as inversões introduzidas por sua própria proteção. O contrato deve abranger o universo do ato exterior, antes da primeira escrita. A ampliação geral do protocolo dos atos humanos pertence à O10-B-FILA e à O10-D-PERMUTA-RECIPROCA, já cadastradas. `app/docs/BACKLOG.md:2804-2805`.

**Par com x_3:** seção 1.2, quatro vermelhos da ordem da O10-D. O precedente era falha na observação da primeira aquisição pelo teste. A c15 apresenta uma inversão possível no ato produtivo. `app/ponto/tests/test_o10d_permuta_reciproca.py:674-700,716-724`; `app/escala/views.py:642-655`.

---

### Classe 3 — Guarda ordinária da competência exportada

**Confirma o comportamento apontado em b.B3.**

1. Colaborador ativo, vínculo vigente, célula ausente e TXT vigente da competência.
2. Executa-se o gerador por intervalo explícito. `app/ponto/management/commands/gerar_celulas.py:344-349`.
3. O ramo ordinário admite o nascimento.
4. Cria a célula ou completa DNA nulo.
5. A data entra nas tocadas e pode alcançar o mensal.

`app/ponto/portas/celula.py:157-161,1653-1687,1709`.

A guarda específica de exportação está no ramo posterior ao desligamento. `app/ponto/portas/celula.py:1693-1707`.

**Distinção jurídica da lei do sistema:** a L-113 admite recálculo genérico fora da `GUARDA_COMPETENCIA`. O aval O50 impõe proteção específica às competências exportadas no seu próprio recorte. `app/docs/LEIS.md:160-161`; `x_2_aval_literal.txt`, PROIBIDO.

O contraexemplo ordinário caracteriza comportamento apontado como anterior à O50. Verificação direta da versão da main e alteração monetária efetiva [nao verificado].

**Destino:** a O50 deve provar que seus novos caminhos não escrevem em exportada. A guarda geral dos escritores ordinários pertence à família da lavra, relacionada à O10-B-FILA. Esta já registra TOCTOU e dispersão do predicado. Registro específico da lacuna do gerador ordinário [nao verificado]. `app/docs/BACKLOG.md:2804`.

Se o redesenho utilizar esse ramo ordinário para implementar a O50, o defeito passa a integrar seu caminho obrigatório e precisa ser resolvido antes do pouso, pela LEI-AKITA 6. `CLAUDE.md:19-24,162-169`. [nao verificado]

**Par com x_3:** seção 4/D2, guarda e significado da lavra. O problema anterior era a forma textual do selo, conservando a regra.

---

### Classe 4 — Universo incompleto do encaminhamento ao DP

**Confirma a.B3 e promove c.F3 a bloqueio.**

1. Pessoa desligada efetivamente, com passe livre ou pertencente a empresa inativa, possui batida própria apurável posterior.
2. A seleção do gerador não exclui essas condições. `app/ponto/portas/celula.py:209-234`.
3. Havendo competência admissível, pode nascer célula de previsto zero. `app/ponto/portas/celula.py:1693-1707`.
4. O universo da C14 exclui a pessoa antes de alcançar a exceção dos desligados. `app/escala/services/previsto_cego.py:139-187`.
5. O comando não recebe o fato e deixa de encaminhá-lo pela porta da pauta. `app/escala/management/commands/lavrar_previsto_cego.py:49-53,65-85`.

A fábrica da pauta possui caminho que admite o encaminhamento cadastral quando chamada nominalmente. Assim, a exclusão decisiva ocorre na seleção anterior. `app/chamados/services/fabrica_da_celula.py:388-408`.

O filtro ordinário da O143 é anterior segundo os laudos e seu teste existente. A O50 estendeu o contrato aos desligados sem completar o universo correspondente. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-237`.

**Destino:** curar nesta obra, dentro do item 4. O143-SALDO já registra a exclusão de desligados e afastados. O aval O50 autoriza a cura do desligado. `app/docs/BACKLOG.md:3359`; `x_2_aval_literal.txt`, item 4.

Os fatos individuais devem seguir como CADASTRO ao DP pela L-099. `app/docs/LEIS.md:124`.

Quantidade atual de pessoas excluídas [nao verificado].

**Par com x_3:** nenhum bloqueio de universo equivalente foi identificado na decisão anterior. [nao verificado]

---

### Classe 5 — Classificação monetária indevida

Os dois bloqueios de c pertencem à mesma família, com consequências diferentes.

#### 5A. Célula posterior interpretada como folga trabalhada

O contraexemplo precisa controlar guardas omitidas no laudo.

1. Competência 12, corte 21, demissão em 30/11.
2. Existe vínculo futuro iniciado em 01/12 e conservado pelo desligamento. `app/colaboradores/services/vinculo.py:893-903`.
3. Existem batidas próprias em 01/12.
4. A O50 cria célula sem geradora, com `trabalha=False`. `app/ponto/portas/celula.py:1693-1707`.
5. O juiz de vínculo pode encontrar a vigência pelo cadastro. `app/escala/alimentacao.py:240-267`.
6. O motor interpreta a resposta negativa de trabalho como possibilidade de folga trabalhada. `app/ponto/motor_calculo_v2.py:2729-2778`.

**Primeira guarda omitida:** existe tratamento anterior à classificação FT para dia sem previsto e fora da janela de HE. Com janela ativa, escala certa e ausência de autorização, esse tratamento pode zerar os minutos e gerar pendência. `app/ponto/motor_calculo_v2.py:1594-1675,2741-2753`.

Assim, o contraexemplo original não demonstra incondicionalmente FT remunerada. Para demonstrá-la, use a configuração sem a janela aplicável ou HE autorizada e escala certa. `app/ponto/motor_calculo_v2.py:1623-1629`; `app/escala/services/escala_certa.py:19-51`.

Nessas condições, o caminho alcança a rubrica de folga trabalhada. `app/ponto/calculador/regras.py:370-376,398-454`; `app/ponto/services/fechamento.py:1225-1252,1418-1428`.

**Segunda guarda omitida:** o universo mensal pode excluir desligados cuja demissão antecede toda a janela. A demissão em 30/11 dentro da competência 12 evita essa exclusão. `app/ponto/services/fechamento.py:505-566,748-753,854-870`.

O TXT mensal possui ainda a exclusão da rescisão. Não há prova de pagamento de rubrica incorreta por TXT nesse exemplo. `app/folha/export.py:54-60,974-989`.

A lei fornecida determina preservar a batida para o DP. A rubrica monetária correta para todo caso posterior à demissão está [nao verificado].

#### 5B. Contaminação da folga anterior à demissão

Este caso demonstra alteração indevida da classificação de uma jornada legítima.

1. Em 29/11 existe folga trabalhada legítima, numa escala certa.
2. Demissão em 30/11.
3. Três dias posteriores recebem células com `trabalha=False`, cada uma com turno e duas batidas.
4. Essas células alimentam A8 e A2.
5. A escala certa é julgada pela competência inteira.
6. A folga de 29/11 passa a ser classificada pelo ramo de escala errada.

`app/ponto/services/esmeril_espelho.py:81-91,122-132`; `app/escala/services/escala_certa.py:35-51`; `app/ponto/calculador/regras.py:427-454`.

Para provar a retirada de uma rubrica FT positiva, também se exige autorização correspondente ou janela inaplicável no caso de controle. Com a janela ativa sem autorização, pode surgir outra alteração monetária, de minutos zerados para horas comuns. `app/ponto/motor_calculo_v2.py:1594-1675`.

**Efeito:** o fechamento pode gravar rubrica diferente para dia anterior à demissão, por causa da assinatura das células novas. O dano monetário exato, pagamento rescisório e quantidade produtiva [nao verificado]. `app/ponto/services/fechamento.py:1225-1252`.

A interpretação de folga e as assinaturas são mecanismos anteriores segundo o laudo. O novo estado introduzido pela O50 pode alterar suas entradas. Comparação executada contra a main [nao verificado].

**Destino:**

- Curar a semântica da célula nova e impedir que ela falsifique a assinatura da escala são responsabilidades da O50. `CLAUDE.md:11-24`.
- Alterações de regra do motor exigem aval específico. Se a solução depender de modificar sua autoridade de turno ou dia, pertence à DIA-DA-BATIDA-JUIZ-UNICO, que absorveu MOTOR-LE-O-TURNO. `CLAUDE.md:119`; `app/docs/BACKLOG.md:1929,2553`; `app/docs/CORTES.md:855`.
- Decisão monetária individual sobre fato posterior vai ao DP conforme o item 3 do aval, preservando o realizado. `x_2_aval_literal.txt`, item 3.

**Par com x_3:** não existe bloqueio monetário dessa classe entre os sete grupos anteriores. [nao verificado]

---

### Classe 6 — Aviso falso de adiamento

**Confirma a duplicata c.B3 = d.B1.**

1. Uma competência está aberta, mas a ordem de aquisição impede naquele ato o nascimento posterior admissível.
2. O regenerador produz a mensagem de adiamento com encaminhamento ao DP. `app/ponto/portas/celula.py:635-642`.
3. O serviço conserva o texto em `_barrados`. `app/escala/services/cadastro_tipo.py:324-326`.
4. O POST do wizard transforma toda a coleção em quantidade de dias de competência lavrada. `app/escala/views_wizard.py:98-126`.

O teste existente termina antes dessa transformação. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1324-1359`.

A mudança do significado dos retornos nasce da O50. A falsidade apresentada ao administrador é demonstrável na porta produtiva. Impacto monetário direto [nao verificado].

**Destino:** O50. O wizard deve apresentar o motivo emitido pela fonte. A mesma conferência alcança os chamadores que descartam `barrados`. `app/escala/folgas.py:233-237`; `app/colaboradores/services/vinculo.py:1004-1011`.

**Par com x_3:** existe analogia com a seção 1.3, que distinguia callbacks de finalidades diferentes. Os efeitos concretos são distintos. Não há identidade de bloqueio demonstrada.

---

### Classe 7 — Geradora apagada e DNA órfão

**Confirma d.B3, condicionando o exemplo às guardas reais do desfazer.**

1. Ajuste automático válido cria vínculo com início em 15/03.
2. O vínculo anterior fica inativo, encerrado em 14/03.
3. São geradas células futuras pelo novo vínculo.
4. Efetiva-se desligamento retroativo em 10/03. O vínculo com início posterior é conservado pela porta corrente. `app/colaboradores/services/vinculo.py:893-903`.
5. O desfazer é chamado em 13/03, dentro do prazo de sete dias, com histórico e datas de vigência ainda coincidentes. `app/escala/services/escala_auto_executor.py:127-143`.
6. A guarda permite apagar o vínculo quando as células que o referenciam são geradas. `app/colaboradores/services/vinculo.py:1190-1204`.
7. `SET_NULL` apaga a referência da célula à geradora.
8. O DNA conserva a identificação anterior.
9. O regenerador subsequente pula o passivo pós-demissão. `app/escala/models.py:1857-1858`; `app/ponto/management/commands/gerar_celulas.py:106`; `app/escala/services/escala_auto_executor.py:145-148`; `app/ponto/portas/celula.py:428-443`.

Existe porta produtiva pelo comando `ajustar_escalas_auto --desfazer`. A restauração de snapshot também possui caminho de exclusão. `app/escala/management/commands/ajustar_escalas_auto.py:34-44`; `app/colaboradores/services/vinculo.py:1081-1093`.

A classe é antiga. Possui dona exata **SETNULL-ORFA-DNA**, já no BACKLOG. A O50 cria uma condição adicional em que a regeneração deixa de recompor a relação. `app/docs/BACKLOG.md:2867`; `app/ponto/portas/celula.py:428-443`.

**Destino:** cura geral em SETNULL-ORFA-DNA. A O50 precisa impedir que seu passivo protegido perca a geradora por essa composição, aguardando a porta da dona ou recusando a exclusão antes da escrita.

Corrupção silenciosa da relação demonstrável. Número de ocorrências atuais e perda monetária [nao verificado].

**Par com x_3:** não havia bloqueio da mesma classe de integridade referencial entre os sete gru

[truncado em 20000 de 44600 caracteres]

## 20/12 15:25 · sessao aae961c3cbce · - · - · origem=Ronald (tmux)

**C-B1 e C-B2 confirmados condicionalmente, na mesma classe de contaminação monetária pela classificação do dia pós-demissão.** Os laudos omitem uma guarda importante, executada antes de o motor classificar o período como folga trabalhada (`app/ponto/motor_calculo_v2.py:2741-2753`).

- **B1:** vínculo futuro iniciado em 01/12, conservado após desligamento em 30/11, pode responder pelo dia por vigência, embora a nova célula tenha geradora nula. O motor interpreta `trabalha=False` como FT. Com escala certa, sem feriado, empresa sem janela HE aplicável ou HE autorizada, o fechamento pode gravar a rubrica de 100%. Com janela HE aplicável e sem autorização, o motor zera os minutos e produz pendência de HE antes da classificação. `app/colaboradores/services/vinculo.py:893-903`, `app/escala/alimentacao.py:240-267`, `app/ponto/motor_calculo_v2.py:1594-1675,2729-2778`, `app/ponto/calculador/regras.py:370-376`, `app/ponto/services/fechamento.py:1244-1252`.
- **B2:** uma folga legítima anterior à demissão altera sua rubrica quando três novas células posteriores com pares de batidas desencadeiam A8/A2. A janela HE também altera o contraexemplo. Com autorização ou sem janela HE aplicável, FT passa a trabalhadas comuns. Sem autorização e com janela HE, pode passar de zero a trabalhadas comuns, porque o próprio bloqueio retorna antecipadamente para escala errada. `app/ponto/services/esmeril_espelho.py:81-91,122-132`, `app/escala/services/escala_certa.py:35-46`, `app/ponto/motor_calculo_v2.py:1623-1642`, `app/ponto/services/fechamento.py:1244-1252`.
- O universo mensal admite esse exemplo na competência 12 quando a demissão ocorreu em 30/11 e a janela começou em 21/11. Excluiria demissão anterior ao começo da janela. O TXT mensal exclui a rescisão. A alteração da rubrica gravada é demonstrável. O pagamento efetivo e a rubrica autorizada para batida pós-demissão estão [nao verificado]. `app/ponto/services/fechamento.py:505-566,1418-1428`, `app/folha/export.py:54-60,974-989`.

**D-B4 confirmado.** A C14 com vínculo posterior ainda vigente, folga definida e uma única batida recebe CADASTRO diretamente em dois lugares. O juiz existente recebe o cadastro desse mesmo dia sem os indicadores cadastrais e pode responder BATIDA. Quando inexiste vínculo, a primeira guarda do juiz já responde CADASTRO, ficando o conflito circunscrito ao vínculo que cobre o dia. `app/escala/services/previsto_cego.py:157-168`, `app/escala/services/cadastro_realidade.py:1319-1358`, `app/ponto/supra_juiz.py:198-224`, `app/ponto/management/commands/e6_oraculo.py:98-110,182-195`.

A cura pertence à O50, fazendo a autoridade existente receber o fato posterior à demissão e conservando a C14 e seu encaminhamento obrigatório. A L-099 sustenta essa arquitetura. `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1513,1599,3359`.

A quantidade em produção não altera a necessidade de curar essas regressões. O DIFF por competência exigido pelo aval possui finalidade distinta, conforme a L-114. `app/docs/LEIS.md:159`.

## 20/12 15:24 · sessao fd3736c2862a · - · - · origem=Ronald (tmux)

- **OD4/empresa:** falta selo. A linha existente é necessária para o juiz da tranca usar o corte relido. O mutante ultrapassa a guarda do Resolver. O escritor de batidas possui defesa adicional contra fechamento aprovado/exportado, mas a porta de ausência expressamente retirou a recusa pela tranca. RED deve usar ausência válida, célula existente e competência trancada, com alteração do corte entre dois dias do POST. `app/ponto/services/veredito_celula.py:372–386,506–528`; `app/ponto/janelas.py:86–104`; `app/ponto/services/ausencia.py:457–486`.

- **OD4/situação:** falta selo. A linha existente impede que a grade use situação ativa antiga após desligamento efetivado. O vínculo futuro preservado continua candidato. Asimulação pode alcançar materialização manual na competência aberta, sem pergunta anterior, tornando inaplicável a defesa posterior de nascimento. `app/escala/utils.py:1442–1444`; `app/escala/models.py:1241–1246,1283–1287`; `app/ponto/services/veredito_celula.py:403–407,446–528`. Ambos OD4 pertencem à classe de fotografia decisória desatualizada já encontrada em x3 §1.1/D1.

- **Universo DP:** a.B3 e c.F3 são uma classe. O gerador inclui desligados isentos e de empresas inativas, mas a medição os exclui antes de alcançar a exceção pós-demissão. O aval literal item 4 exige cobertura. Curar nesta obra, preservando os filtros ordinários da O143. RED do comando real, C14 e pauta com prazo, inclusive em competência entregue. `app/ponto/portas/celula.py:209–234,1693–1707`; `app/escala/services/previsto_cego.py:139–187`; `app/escala/management/commands/lavrar_previsto_cego.py:49–85`; `app/docs/BACKLOG.md:3359`.

- **Wizard:** c.B3 e d.B1 são a mesma regressão. O produtor entrega a razão verdadeira, o POST converte todos os adiamentos em lavra. Curar na apresentação, preservando os textos produzidos. RED pelo POST real, com adiamento em competência aberta e caso misto com lavra. `app/ponto/portas/celula.py:635–642`; `app/escala/services/cadastro_tipo.py:324–326`; `app/escala/views_wizard.py:98–126`.

- **Filas que merecem atenção:** a.F4 comprova que a proteção do nascimento não preserva necessariamente o previsto zero de uma célula nova diante da edição humana posterior. O passivo depende de autorização própria. A.F2 revela divergência de autoridade entre a classificação pela meia-noite civil e o fato atribuído ao dia do turno. O efeito concreto sobre o veredito da O66 permanece [nao verificado]. A.F1/c.F5/d.F2 podem ficar em lista, condicionados ao cumprimento integral da rota DP. `app/ponto/portas/celula.py:897–934`; `app/escala/services/leitor_celula.py:38–59`; `app/docs/BACKLOG.md:1513,1548`.

A cópia apresenta O50 na linha 1513 do BACKLOG, com redação de 17/12. O anexo x5 apresenta atualização de estado e linha 1514. A revisão exata da main e a incidência dos contraexemplos em produção permanecem [nao verificado].

Leitura limitada a 17 comandos, sem alterações de arquivos.

## 20/12 15:24 · sessao f6dd77d5069f · - · - · origem=Ronald (tmux)

**Classes confirmadas**

- **Fotografia concorrente do regenerador — bB1.** A dispensa de C permite escrever pela fotografia anterior ao desligamento efetivado. Cura obrigatória na O50, demonstrando preservação integral da célula quando o desligamento acontece depois da leitura preliminar. `app/ponto/portas/celula.py:350-443,500-523`; `app/colaboradores/services/desligamento.py:156-184,230-232`.
- **Inversão de travas — bB2=dB2.** Tanto o calendário contra o cron quanto o template contra a edição humana admitem inversão. A preparação deve compreender o ato exterior inteiro. O precedente x3 referente à O10-D era um defeito na observação da ordem pelo teste. Aqui existe uma inversão executável. `app/escala/views.py:627-655`; `app/colaboradores/services/vinculo.py:490-496`; `app/ponto/management/commands/gerar_celulas.py:350-374`; `app/escala/services/cadastro_tipo.py:324-374`; `app/ponto/services/cadastro_futuro.py:30-40,59-65`.
- **Guarda ordinária da competência exportada — bB3.** Confirma-se a escrita ordinária sem consulta à lavra. O segundo laço protege especificamente os nascimentos pós-demissão. A origem anterior à obra consta do anexo, comparação direta com a main [nao verificado]. A cura geral pertence à fatia da guarda ordinária, relacionada à O10-B-FILA. Registro específico desse gerador [nao verificado]. `app/ponto/portas/celula.py:157-161,1653-1709`; `app/docs/BACKLOG.md:2804`.
- **Geradora apagada com DNA órfão — dB3.** Existe dona exata já cadastrada, SETNULL-ORFA-DNA. O defeito é anterior, mas a preservação O50 impede que a regeneração subsequente restaure a consistência. A proteção imediata da O50 deve recusar a exclusão da geradora do passivo até que a dona implemente sua porta. O contraexemplo de desfazer exige histórico válido, prazo de sete dias, vínculo antigo inativo encerrado na véspera do início do novo, e novo ainda futuro quando o desligamento é efetivado. Essas guardas são compatíveis com o caso. `app/escala/services/escala_auto_executor.py:127-148`; `app/colaboradores/services/vinculo.py:893-903,1081-1093,1190-1204`; `app/ponto/portas/celula.py:428-443`; `app/docs/BACKLOG.md:2867`.

O histórico registrado de SETNULL-ORFA-DNA informa zero geradoras nulas na sonda de 13/11 e uma divergência passada entre geradora e DNA. A ocorrência contemporânea dos quatro defeitos em produção está [nao verificado]. `app/docs/BACKLOG.md:2867`.

Nenhum arquivo alterado.

## 20/12 15:23 · sessao 8095278d9195 · - · - · origem=Ronald (tmux)

### Portas de ponto localizadas por leitura

Abreviações empregadas somente nesta comunicação: C = Colaborador, V = EscalaColaborador, E = Empresa, CD = CelulaDia, FM = FechamentoMensal. C é `FOR NO KEY UPDATE`, `app/chamados/models.py:3304`. E também é `FOR NO KEY UPDATE`, `app/folha/export.py:613-614`. CH/D/P são ChamadoColaborador, DisputaSupervisao e PerguntaDisputa.

| Porta | Ordem real e atomic | Releitura / guarda | Efeitos e origem |
|---|---|---|---|
| `regenerar_celulas_vinculo` | Atomic `ponto/portas/celula.py:267`. Com cobrança, E :278 → C :279 → CD INSERT/UPDATE :327,345,356 → CH pelo marcador :373. Sem cobrança inicial, CD primeiro. | Parcial. Relê as cobranças :280, células :282, usa EC recebido :285,341-342 e guarda exportada prévia :251. | Outbox :382,410-416, julgamento de folgas no atomic :379-381 e rabo do ato :626. Cadastro/cron. |
| `regenerar_celulas_dia` | Delegação da anterior :1297-1300. | Igual. | Comando/pessoa. |
| `editar_dia` | Atomic :726, C :728 → CD SFU :737 → CD INSERT/UPDATE :749-758 → CH :779. | Parcial. V carregado sob C :729 salvo argumento fornecido. Guarda exportada consultada antes de C :709-711. | Trilha :761-772, outbox :780, rabo :784 e :626. Pessoa. |
| `trocar_plantao` | Atomic :862, C por PK :872 → Ausencia/CartaPermuta por PK :874-878 → CD por C/data :886-889 → edições :905-907. | Sim para cartas/donos, conferência :880-899. V via edição; guarda exportada parcial. | Rabo on_commit :930 e :810. Pessoa. |
| `permutar_plantoes` | Atomic :1150, C :1160 → CartaPermuta :1162-1163 → CD :1180 → dois pares :1236-1237. | Sim para C relido :1182, cartas :1162 e barreiras :1224-1232. | Trilha :1244, rabo on_commit :1253 e :810. Pessoa. |
| `reverter_regeneracao_dia` | Atomic :1354, CD UPDATE :1365; eventual FK V. | Parcial. DNA e origem por CAS :1364-1369, guarda da lavra antes da trava :1345. | Outbox :1375, limpa futura :1379, rabo pós-atomic :1393. Pessoa. |
| `gerar_celulas_periodo` | Atomic :1414, CD INSERT :1468/UPDATE :1481, sem C explícita. | Não. Lê universo V e cadastro :1432-1444 e células :1451; depois usa fotografia. | Agenda mensal :1493, serializado no commit :1410-1411. Cron ou serviço. | [nao verificado]
| `gerar_celulas` comando | Atomic abrangente `ponto/management/commands/gerar_celulas.py:345-353`, regen hoje por CID :321-325, depois geração :349. | Parcial, herda as anteriores. | Cron declarado `docs/CRONS.md:44`. MetricaSnapshot `vigia_cadastro_futuro.py:113`. |
| `salvar_e_emitir` | CD UPDATE :1564 no atomic :1563. | Não; guarda de campos apenas. | EventoCelula :1566, mensal on_commit :1578. Chamador. |
| `lavrar_veredito` | CD UPDATE via anterior :1704,1717,1734. | Não por si, decide sobre instância :1666-1706 e preserva humano se já conhecido. | Outbox e trilha. |
| `desfazer_julgamento_da_futura` | Atomic :1790, CD UPDATE :1803. | Não por si, lê carimbo/decisão humana :1784,1791. | Outbox e trilha obrigatória :1803-1811. |
| `carimbar` | CD UPDATE por :1838→1564. | Não por si, compara instância :1826-1834. | Outbox conforme campos. |
| `carimbar_precedencia` | CD UPDATE por :1852→1564. | Não por si, usa ata instância :1846-1850. | Outbox. |
| `carimbar_insumos_em_lote` | CD bulk UPDATE :1873, atomic próprio explícito ausente. | Não, usa itens :1864-1872. | Sem outbox explícito. `backfill_b5_insumos`:81/84. |
| `gravar_furos` | FuroDiario update_or_create :1894 e DELETE :1902-1904, atomic :1892. FK C modelo `escala/models.py:2044`. | Não, usa linhas fornecidas. | Sem outbox explícito. |
| `regenerar_futuras_do_cadastro` | Atomic `ponto/services/cadastro_futuro.py:52`, CD SFU por C/data :31-33 → regen :65-67. | Parcial, relê donos :58-61, usa V recebido. | Rabo da regen. Evento de cadastro. |
| `regenerar_futuras_por_feriado` | Seleção :83-91, chama anterior :94-95. | Não para a geradora pré-selecionada, parcial para donos na delegação. | Recalculo=False. Evento. |
| `julgar_colab` | `reler_lote=True`: E :1064-1076 → C :1096-1100 → CD (UPDATE via carimbar :2235). CH/D/P em diferentes fases :1872,1900,2004,2256-2261. `reler_lote=False`: E tardia :1422,1761; locks conforme ramo. | Parcial, células relidas :1101; vínculos sob trava :1333, mas C recebido não relido e sua empresa/isento usados :1408. | Outbox no salvo da célula, chamadas de emissão/fecho no ato :2132,2241-2247. Cron/pessoa. |
| `julgar_celula` | Delegação `cartorio.py:2505`, E→C quando ordem normal, ou C já tomado com E ausente :2446-2449. | Parcial, adia quando ata especial :2458-2463, e captura exigência E :2529-2532. | `on_commit` para lavra adiada. Pessoa/signal/cron. |
| `processar_cartorio --apply` | Command :69-71 usa `reler_lote=True`. | Parcial. | Cron `docs/CRONS.md:72`. |
| `lavrar_status_competencia --apply` | Command :56-57 usa `completar_status=True`, `cartorio.py:1009`→CD UPDATE. | Não relê sob C. | Não acorda consumidor conforme campos :995-1013. |
| `vigia_de_hora` | Advisory sessão E chave 7180000+empresa `services/vigia_de_hora.py:148`, julgar :183, unlock :189, outbox prazo :123-124. | Parcial, pré-seleção :156-181. | Cron. |
| `veredito_celula` | Atomic `services/veredito_celula.py:365`, C :367, ramos Batida :485/Ausencia :504/CD geração :517, fecho D/CH/P :200 e lavra CD :236. | Parcial, `empresa_relida_na_instancia` :371 confirma, relê empresa/situação (helper `chamados/services/trava_do_colaborador.py:146-151`), marcos :384. | Fio e trilha dentro, batida delegada. Pessoa. |
| `resolver_horario` | Atomic :259, C :260→portas perguntas/justificativas :291-345. | Parcial, mesma guarda :261, consulta tranca e competência :262-267. | Delegadas. Pessoa. |
| `fechar_o_fio_do_dia` | Atomic do chamador, C :193→D/CH/P :200→CD :236/CH :241. | Guarda de fios e universo delegada. | Fecho e trilha no atomic. |
| `veredito_celula_view` | `views.py:3514`, resolver :3551 e veredito :3567-69. | Herda serviço. | Pós-vínculo fora dos atomics individuais :3581. Pessoa. |
| `feriado_vira_trabalho_view` | `views.py:3651`→editar_dia. | Calendário é verificado antes :3642-3649; `so_se_folga=True` revalida folga na porta, guarda exportada anterior à trava. | Pessoa. |
| `declarar_dia` | `services/declarar_dia.py:159-166`, por dia. Folga atomic :188, C :190→FolgaDia `escala/folgas.py:356`, regen :358→:308→E eventual, CD, CH. Falta :215→veredito_celula. | Parcial, V lido antes :181-184. | Mesmo atomic para fio :205-209, rabo delegado. Pessoa. |
| `carta_permuta.registrar` | Atomic :32-38 INSERT CartaPermuta, FK C/contraparte `ponto/models.py:938-939`. | Não há C explícita. | Storage no save, compensação :38-42. Pessoa. |
| `carta_permuta.decidir` | Atomic :46, CartaPermuta SFU :64, UPDATE :72. | Sim status relido, guarda permissão :54. | Trilha atomic. Pessoa. |
| `recalcular_fechamento_mes` | Atomic por C `services/fechamento.py:1104`. Para GUARDA_COMPETENCIA (09/2026 somente :39-54), E :1127→C :1132→FM :1192. Fora da guarda FM :1198,1385,1405. DiaPago :1447,1499; Pauta :1548→Contador. | Parcial, empresa conferida :1133-1135; células, batidas, escalas, feriados/ausência :840-910 e cálculo pré-lock. | Pauta dentro. Pessoa/cron. |
| `recalcular_fechamento_frota` | :569-583 delega, E por PK :791 quando lote e guarda. | Idem. | Chamador. |
| `recalcular_por_evento` | `serializar=True` E→C :2311-2332, lê C de novo e retry, depois mensal; `no_atomic_do_ato=True` :2228 usa atomic do ato. | Sim para dono/insumos quando serializado; parcial nos outros. | on_commit :2282-84 para caso normal. |
| `recalcular_na_revisao` | :2334-2357 sob E→C→Batida do chamador. | Relê C :2350, calcula depois. | Dentro do ato. |
| `lavrar_efeito_mensal_no_ato` | :2290-2307 sob E/C do chamador → FM. | Parcial, verifica competência/entrega/tranca. | Dentro do ato. |
| `aprovar_lote` | FM UPDATE :1630. | Não, seleção externa. | Sem atomic próprio. Pessoa/export. |
| `aprovar` | FM save :1643 ou atomic :1650→CAS :1651. | Parcial, status CAS, export lido antes. | Pessoa. |
| `reabrir_lote`/`reabrir` | FM UPDATE :1666 ou :1674. | Não. | Sem atomic próprio. Pessoa. |
| `restaurar_fechamento` | Atomic :1739, FM SFU of=self :1741→UPDATE :1749→Pauta se exportada :1751→Contador. | Parcial, FM relido, C e empresa sem própria trava. | Pauta no atomic. Pessoa/comando. |
| `trancar_periodo` | PeriodoFechado get_or_create :1766/save :1778→chamados :1786. | Não. | Sem atomic próprio, fila best-effort. |
| `reabrir_periodo` | PeriodoFechado save :1800→chamados :1807→FM UPDATE :1811. | Não. | Sem atomic próprio. |
| `invalidar_previsto` | Atomic :2014→FM UPDATE :2019. | Não, guarda lida antes :2016-18. | Sem outbox. |
| `invalidar_fechamento` | Savepoint :2057, por competência :2060→FM UPDATE :2069. | Parcial, C/empresa relidos mas sem própria trava. | Best effort, sem outbox próprio. |
| `restaurar_previsto_exato` | Atomic `portas/regen_exportada.py:146`, E :148→C :149→FM SFU :152-153. | Sim para identidade/guard/carimbo :150-160. | Snapshot callback e trilha dentro :171-181. |
| `regenerar_em_exportada` | Atomic :271→regen :279→FM :286→DiaPago :296. | Não para plano de EC pré-atomic :249-268; herda delegadas. | Trilha no atomic. |
| `lavrar_dias_pagos` | Command :108 deriva DiaPago, ramo exportada :124 retrata. `services/dia_pago.py:393-395` DELETE/bulk_create, FK C; retrato :618-630 UPDATE/INSERT. | Não, FM lido :545 sem trava própria. | Pessoa/comando. |
| `apurar_furo_da_exportada` | Atomic :759→DiaPago UPDATE :761-763. | Não, NULL lido :740 antes do UPDATE por pk. | Trilha no atomic. |
| `decidir_he` | `portas/he.py:177` atomic, C :167→DecisaoHE SFU :215→save/INSERT :66,84. | Parcial, decisão relida, minutos recebidos. | on_commit mensal sem serializar :251. Pessoa. |
| `recusar_em_lote` | :285 chama anterior por dia. | Igual. | Pessoa. |
| `recusar_ponta_pequena` | Atomic :316, E opcional :161-163→C :167→DecisaoHE :372→LOCK TABLE ExportacaoDominio SHARE :396→write :409. | Parcial, decisão relida, limite/minutos recebidos :359-371. | Cron/evento. |
| `revogar_recusa_do_sistema` | Atomic :460, E opcional→C→DecisaoHE SFU :513-514→save :443→FM `no_atomic_do_ato` :549-550→snapshot HE. | Parcial, decisão relida, minutos/limite fornecidos. | Dentro do atomic. |
| `autorizar_em_lote` | Atomic por dia :622, C :629→DecisaoHE SFU :630-631→decidir_he :642. | Parcial, limite da empresa recebido. | Pessoa. |
| `autorizacao_he_periodo.confirmar` | Atomic :343→decisões :277→Pauta se exportada :299-303→contador. | Parcial, mede antes/no fim :270,281, confere diff :345. | Pauta dentro, mensal on_commit. |
| `autorizacao_he_periodo.previa` | Atomic :321 e rollback :323. | Igual ao confirmar. | Reverte escritas. |
| `lavrar_he_pendente` | Command :38, apurar_lote :186-215, revoga em atos separados, snapshot SFU :275 ou advisory :280, escreve :249/254. | Relê decisões :227,230; empresa/limite anteriormente :193. | Cron `docs/CRONS.md:57`. |
| `relavrar_colaborador` | `services/he_pendente_lavrado.py:286-311`, snapshot SFU/advisory :275-282. | Relê decisões :297, não relê cadastro. | Atomic da relavra. |

### Inversões e guardas

- C→E em declarar folga com cobrança viva (`declarar_dia.py:188-191`, `escala/folgas.py:353-358,308`, `celula.py:278`) e E→C no cartório (`cartorio.py:1093,1100`). Alcançabilidade concorrente estrutural; ocorrência em produção [não verificado].
- V→CD em `sincronizar_foto_futura_do_calendario`, `escala/folgas.py:667-671`; CD→V pela alteração da FK `escala_geradora` em `editar_dia`, `celula.py:737,758`, FK `escala/migrations/0030_celuladia.py:28`. Conflito com V SFU pleno quando check FK é necessário; implantação e timing [não verificado]. C→CD→V neste caso.
- CD→C potencial quando a regeneração começa sem cobrança (`celula.py:267-280`), reescreve CD :356, e o marcador encontra cobrança criada no intervalo :373→`gerar_celulas.py:252-265`→`chamados/services/contexto.py:103-106`; inverso `editar_dia` C→CD :728,737. Também futuro gerado com trava explícita CD (`cadastro_futuro.py:32,52-67`) antes do marcador. Ocorrência [não verificado].
- Pauta cabeça→Contador→Pauta filha no recálculo exportado (`fechamento.py:1548,613-624`, `chamados/services/passivo_validado.py:257-263`, `pautas/services.py:203,211,392`). Pauta existente UPDATE→Contador nos atos `marcar_lida`, `marcar_feita`, `marcar_feita_pelo_sistema`, `cancelar`, `pautas/services.py:238,270,295,317` e respectivos `lavrar`.
- `exigir_colaboradores_travados` cabe onde C já adquirido, como editar_dia, troca/permuta, veredito/resolver horário, HE, recálculo serializado. Não cabe sem alterar fluxo em geração, regeneração sem cobrança, reversão, carimbos independentes, aprovação/invalidação/restauração mensal, retrato e lavras sem C. Não aplicar à batida de chão. A guarda verifica registro, não releitura (`trava_do_colaborador.py:92-112`).

### Chamadores adicionais encontrados pelo `rg`

`views.py:1278,1388,1393,1451,1486,1541,1569` chama recálculo, lote aprovação, tranca, lote reabertura, reabertura individual, aprovação individual, reabertura período. `views.py:538,621,716,762` chama HE dia, recusa lote, prévia, confirmação.

Comandos `aplicar_09_corte_b`:249,296; `aplicar_09_he_intra`:147; `desvio_o68b`:94,197; `diff_reclassificar_partido`:194,285; `aplicar_col900`:188,236; `diff_col900`:72; `plano_b_no_dinheiro`:110; `folga_que_sumiu`:70; `celula_veredito_velho`:172; `rejulgar_ausencia_em_folga`:78; `curar_residuo_bug115`:138,146; `backfill_b5_insumos`:81,84; `apurar_furo_da_exportada`:111,131; `zerar_dados_operacionais`:93→`fechamento.py:2181` (DELETE). Atomics externos, flags e disponibilidade efetiva desses comandos, quando não detalhados acima, [não verificado].

### Arquivos

Varridos por `rg` os fontes de `app/ponto/` excluindo testes/migrações, por classes e métodos de gravação/trava solicitados. Janelas efetivamente lidas em `ponto/portas/{celula,he,carta_permuta,regen_exportada}.py`, `ponto/services/{cartorio,veredito_celula,declarar_dia,fechamento,dia_pago,cadastro_futuro,vigia_cadastro_futuro,vigia_de_hora,he_pendente_lavrado,autorizacao_he_periodo}.py`, `ponto/management/commands/{gerar_celulas,processar_cartorio,lavrar_status_competencia,lavrar_dias_pagos,recalcular_fechamento}.py`, `ponto/{views,signals,models}.py`, `escala/{models,folgas}.py`, `escala/migrations/0030_celuladia.py`, `chamados/models.py`, `chamados/services/{trava_do_colaborador,contexto,passivo_validado}.py`, `pautas/services.py`, `folha/export.py`, `docs/CRONS.md`.

Demais comandos listados acima foram localizados por `rg`, sem leitura integral das rotas. Testes, migrações remanescentes e trechos não atingidos pelas janelas [não verificado]. Ausência, registro_batida e outros serviços de chamados de ponto foram atribuídos a outro explorador. Nenhuma alteração realizada. [nao verificado]

## 20/12 15:22 · sessao e6d974588f24 · - · - · origem=Ronald (tmux)

RESUMO: achado | próximo: consolidar ordens incompatíveis de Posto, Empresa, Colaborador, vínculo e célula | onde: app/colaboradores/services/feriado_do_posto.py:325-372; app/ponto/portas/celula.py:267-282.

Inventário de férias, Posto e calendário de feriados entregue ao agente principal, incluindo portas HTTP, serviços, comandos, crons, guardas, efeitos transacionais e referências.

Destaques:

- `sincronizar_feriado_admin` decide pela fotografia anterior à trava. O serviço escritor possui atomic, mas não relê cargo, marca ou vínculo antes do UPDATE. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73; app/colaboradores/services/vinculo.py:896-930.
- A marca do Posto trava primeiro o Posto e pode alcançar Colaborador, chamados, vínculo e células. app/colaboradores/services/feriado_do_posto.py:325-373.
- Férias utiliza travas próprias de agendamento e ciclo aquisitivo, adquirindo Empresa e Colaborador posteriormente quando materializa ausências. app/ferias/services.py:646-650; app/ponto/services/ausencia.py:115-125,1625.
- As confirmações de férias têm precondições verificadas antes da trava que o escritor não revalida integralmente. app/ferias/views.py:946,994-995; app/ferias/services.py:903-929.
- O backfill das origens das férias trava agendamentos e períodos por JOIN, depois ausências, com releitura e recusa caso apareçam origens novas. app/ponto/services/ausencia.py:1935-1959.

A ocorrência dessas concorrências em produção permanece [nao verificado]. Nenhum arquivo foi alterado.

## 20/12 15:22 · sessao d05f953d7472 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ampliar ARQUIVOS para adequar os dublês existentes | onde: app/chamados/tests/test_e3_r3_c11_sem_banco.py:231

**Construção interrompida conforme D6.** A cura exige adequação de testes fora da lista autorizada. [nao verificado]

| Arquivo adicional | Motivo |
|---|---|
| `app/chamados/tests/test_e3_r3_c11_sem_banco.py:231–256` | D3 exige releitura sob trava real. O teste simula a transação e a aquisição da trava, sem fornecer a releitura. |
| `app/chamados/tests/test_e3_r3_c6_sem_banco.py:295` | A testemunha do predicado compartilhado fornece um colaborador sem filiação empresarial, necessária à conferência de D1. |

D4 está localizado. A asserção antiga permanece em `app/ponto/tests/test_tela_gestao_he_filtros.py:392`, enquanto o texto atualizado está em `app/templates/relatorios/index.html:130`.

**Nenhum arquivo alterado.** D1–D5, T6d–T6h e mutantes pendentes de construção e certificação [nao verificado].

A leitura de `app/folha/tests/test_consumidores_competencia_paga.py:520–670` excedeu a janela solicitada, sem justificativa prévia.

## 20/12 15:22 · sessao b64900449426 · - · - · origem=Ronald (tmux)

Leitura de ausência, registro de batida, cadastro futuro, justificativas, cobertura, geofence, Pautas e comandos relacionados enviada ao agente principal, com referências por porta.

Principais inversões identificadas:

- Regularização de turno órfão escreve Justificativa antes da aquisição de Colaborador, enquanto a aprovação individual trava Colaborador antes da Justificativa. `app/ponto/services/regularizacao.py:88-116`, `app/ponto/services/justificativa.py:319-333`.
- Cobertura passada pode atualizar Pauta e ContadorPauta antes da catraca de chamados, enquanto o escalonamento de ausência adquire Colaborador antes de escrever Pauta e contador. `app/ponto/services/cobertura.py:292-327`, `app/ponto/services/ausencia.py:1438-1500`, `app/pautas/services.py:382-396`.
- Cadastro futuro trava CelulaDia antes da regeneração. A aquisição posterior de Colaborador depende do ramo executado e permanece [não verificado]. `app/ponto/services/cadastro_futuro.py:31-66`, `app/ponto/portas/celula.py:267-279`.

Ocorrência simultânea em produção e impactos financeiros [não verificado]. Nenhuma alteração realizada.

## 20/12 15:22 · sessao e3a9a30bf239 · - · - · origem=Ronald (tmux)

**Achado prioritário:** a recusa de mudança de escala adquire VinculoEscala → CelulaDia → Colaborador, na mesma transação. A sequência decorre de `app/chamados/services/acoes_chamado.py:143-157` e `app/colaboradores/services/vinculo.py:1053-1073`. A ocorrência simultânea em produção é [nao verificado].

**ContadorPauta:** o fechamento S143 adquire o contador DP antes das âncoras advisory ordenadas e da escrita das pautas, após a transição do chamado (`app/chamados/services/fecho_runtime.py:130-141`, `164-174`, `181-188`). As demais rotas de pauta seguem a escrita normal de Pauta → atualização do contador (`app/pautas/services.py:203`, `392`).

**Guardas ausentes relevantes:** relavra de veredito e via, notas e regularizações possuem escritores sem aquisição própria registrada de Colaborador (`app/chamados/veredito_lavrado.py:240-250`, `263-288`, `app/chamados/services/relavra_via.py:106-127`, `app/chamados/services/nota.py:103-110`, `app/chamados/services/regularizacao_ext.py:265-277`, `334-368`). O erro efetivamente ocorrido em produção é [nao verificado].

O inventário detalhado das portas, respectivas linhas, efeitos, releituras e arquivos examinados foi enviado ao agente principal. A cobertura integral das janelas restantes dos arquivos longos é [nao verificado]. Nenhum arquivo foi alterado.

## 20/12 15:22 · sessao 7cf33efb5d14 · - · - · origem=Ronald (tmux)

**Pautas e ContadorPauta**

O fluxo comum é `Pauta INSERT/UPDATE → trilha → ContadorPauta UPDATE`. O fecho E4B adquire `ContadorPauta → advisory da âncora → Pauta INSERT`, salvo quando a transição anterior já emitiu pauta. Existe inversão de ordem entre entidades. A ocorrência de deadlock entre essas portas está [nao verificado]. `app/pautas/services.py:203–211,238–241,270–274,295–299,317–320,390–395`; `app/chamados/services/fecho_runtime.py:103–139`.

**Referências comuns para a tabela**

- E — `escrever`: atomic `services.py:175`, Pauta INSERT `:203–207`, trilha `:209`, lavrar `:211`.
- L — `marcar_lida`: atomic `:226`, Pauta UPDATE `:238`, lavrar `:241`.
- F — `marcar_feita`: atomic `:255`, Pauta UPDATE `:270`, lavrar `:274`.
- S — `marcar_feita_pelo_sistema`: atomic `:278`, Pauta UPDATE `:295`, lavrar `:299`.
- C — `cancelar`: atomic `:303`, Pauta UPDATE `:317`, lavrar `:320`.
- Em todos, `lavrar`: ContadorPauta `get_or_create :390–391`, UPDATE `:392–395`. Trilha síncrona `:407–411` e `app/core/observ.py:143–152`. Os COUNT da lavra são avaliados antes do UPDATE do contador.
- FK Pauta→Pauta pai `app/pautas/models.py:101–102`, Pauta→User `:78–80,106–108`, Contador→User `:159–160`. A âncora é string `:83–88`, inclusive para Colaborador, chamado, Posto, dia e competência. Momento exato da checagem FK SQL [nao verificado].

Todos os `services.py` acima são `app/pautas/services.py`.

| Porta | Ordem e transação | Cadastro sob trava e guarda | Efeito e agente |
|---|---|---|---|
| POST escrever | E, `app/pautas/views.py:72–88` | Não. Remetente/setor `services.py:42–67`; dia lê C/Celula antes do INSERT `:191–192,449–471`; valida destino e âncora `:180–187` | Trilha interna, pessoa |
| POST lida | L, `views.py:93–96` | Não. Pauta lida antes do atomic, guarda destinatário/lida `services.py:236,245–252` | Trilha interna, pessoa |
| POST feita | F, `views.py:101–104` | Não. Guarda destinatário/feita `services.py:263–269` | Trilha interna, pessoa |
| POST responder | E com FK pai, `views.py:109–115`, `services.py:215–224` | Não. Pai lido antes do atomic | Trilha interna, pessoa |
| POST cancelar | C, `views.py:120–124` | Não. Guarda autor/feita/cancelada `services.py:311–316` | Trilha interna, pessoa |
| Serviço `marcar_feita_pelo_sistema` | S | Não. Testa `pauta.feito_em` antes UPDATE `services.py:292–295` | Trilha interna, sistema |
| Serviço `travar_contador` | Contador GOC `:374`, S4U `:375–376`, atomic sem savepoint `:373` | N/A, exclusivo contador; chamado por fecho E4B `fecho_runtime.py:131` | Sistema |
| Serviço `lavrar` e cron `lavrar_pautas` | Contador GOC `:390`, UPDATE `:392`; cron sem atomic externo `management/commands/lavrar_pautas.py:24–52` | Não. Contagem antes UPDATE `:392–395`; guarda `--apply` | Cron 5min `app/config/crons.py:417` |
| `escrever_semanal` | E ou S por item `app/pautas/semanal.py:227–233,277–280` | Não. contadores recebidos, dedup `:240–243`, Empresa lida `:275` | Trilha interna, cron, chamadas `app/escala/services/fase_12x36.py:257`, `app/ponto/services/vigia_ausencia.py:274` |
| `suporte_hasner --responder` | E com pai, opcional F em atomic separado `management/commands/suporte_hasner.py:127–141` | Não. Pauta lida `:119–125`, autor/destinatário nos serviços | Pessoa por comando |
| `suporte_hasner --feita` | F `:143–150` | Não. Igual anterior | Pessoa por comando |
| `suporte_hasner --instalar` | Setor INSERT e FK Empresa `:69–82`, Group e Setor UPDATE `app/colaboradores/signals.py:9–32`, vínculo User/Group `:89–94`; sem atomic conjunto | Não. Empresa lida `:75–80`. `app/colaboradores/services/estrutura.py:110–113`; FK Empresa `app/colaboradores/models.py:604` | Pessoa. Cron usa apenas `--fila`, `app/config/crons.py:809` |
| `pauta_pago_x_devido_exportada --escrever` | C por `_PD.trava_na_ordem` `:202` (`app/chamados/models.py:3304,3306`) → FechamentoMensal S4U `:205` → E cabeça `:216` → Contador → E filhas `:220`; atomic `:198` | Parcial. Hash gravado conferido `:208`, dedup `:211`, não relê C/Empresa/entrega/devido do plano `:102–143`. `exigir_colaboradores_travados` caberia após `:202`. | Arquivo de reversão antes `:160` e dentro atomic `:226`. Pessoa, ato único `app/config/crons.py:918–921` |
| `pauta_pago_x_devido_exportada --reverter` | C (cancelar) por pauta `:269–296` | Não. Marca/schema/estado antes do atomic `:277–293` | Pessoa |
| `pauta_folga_nao_definida_exportada` | E cabeça `:134` → Contador → E filhas `:139`; atomic `:133` | Não. Empresa/entrega/dias/nomes `:92–119`, dedup `:125` antes atomic | Reversão em arquivo dentro atomic `:137,142`; ato único `app/config/crons.py:912–915` |
| `pauta_folga_nao_definida_exportada --reverter` | C (cancelar), por item `:48–65` | Não. Estado lido antes do atomic | Pessoa |
| `pauta_dia_em_aberto` / `--completar` | E cabeça `:139` e filhas `:142`, ou filhas `:127`; atomics separados | Não. Empresa/passivo `:96–106`, dedup `:107,117` antes | Pessoa, ato deploy `app/config/crons.py:1367–1370` |
| `avisar_quebra/recuperacao` | E ou S por item, `app/core/services/crons_quebrados.py:57–83`; comando `app/core/management/commands/cron_quebrado.py:22–38` | Não. Empresa `:67`, dedup `:63` | Cron/evento `bin/cron_run.sh:29–35` |
| `alarme_arvore` | E `:50` ou S `:32`, `app/core/management/commands/alarme_arvore.py` | Não. Dedup `:29`, Empresa `:45` | Vigia hora em hora `app/config/crons.py:1291–1293`, `bin/vigia_arvore.sh:173,182` |
| `alarme_esteira` | E `:54` ou S `:31`, `app/core/management/commands/alarme_esteira.py` | Não. Dedup `:39`, Empresa `:49` | Vigia 10min `app/config/crons.py:1282–1284`, `app/core/esteira_vigia.py:941` |
| API batida → `cobrar_supervisao` | E `app/ponto/services/afastado_avisa.py:74–78`, API `app/api/views.py:419–422`, `views_core.py:403–406` | Não. Afastamento/situação `afastado_avisa.py:21–44`, dedup `:62–68` | Pessoa, catch/log de exceção `:80–83`. Zona inviolável. |

Os caminhos de comando da tabela abaixo de suporte são `app/pautas/management/commands/<nome>.py`.

**Emissores de chamados**

- `pauta_cadastro_sem_turno`: atomic e C `app/chamados/services/fabrica_da_celula.py:383–384`, dedup sob C `:386`, E `:393–396`. Guarda de C caberia depois de `:384`. Cadastro/condição anterior não relidos `:203–207,390–391`.
- `pauta_dp_do_limbo_exportado`: dedup `:278`, E `:280–286`, sem atomic/C próprio. A condição da célula e empresa entregue é anterior `:216–234`, dedup histórico por motivo `:253–267`.
- `perguntar_por_eventos`: cron `app/config/crons.py:429`, atomic e C `app/chamados/reconciliador.py:1713–1718`, relê C e depois Celula/C/Empresa `app/chamados/services/fabrica_da_celula.py:300–303`; loop por dias. Pode emitir Pauta/Contador em um dia e adquirir D/Ch por outro. Ordem invertida em relação ao fecho E4B, cuja transição adquire Ch antes da Pauta/Contador. Mesmo dono fica serializado pelo C. Ciclo com outros donos [nao verificado]. Outros chamadores da fábrica `app/chamados/management/commands/backfill_fio_morto_e4b.py:232`, `app/ponto/services/cartorio.py:1180`.
- `passivo_validado.reparar`: atomic `app/chamados/services/passivo_validado.py:431`, trava plantio `:436`, reread Pergunta, C/Empresa, Celula `:437–445`, reconfere entrega `:443` e classificação `:445`, planta `:541`, regen `:548`, Pauta `:555/562`. Cabeça E `:256–258`, Contador, filhas E `:259–262`. C/Ch precedem contador no caminho de plantio. `pauta_de_quem_saiu` standalone `:266–295` dedup/E sem C ou atomic próprio. `_pauta_da_competencia` também chamado pelo recálculo de exportada `app/ponto/services/fechamento.py:613–625,1548,1751`.
- `competencia_trancada.encerrar`: atomics por chamado/disputa `app/chamados/services/competencia_trancada.py:207,222`, Pauta posterior `:237,259`, dedup e relatório anterior `:188–192,247`, sem C próprio na emissão final.
- `resposta_tardia.receber`: lê status/Celula antes `app/chamados/services/resposta_tardia.py:34–48`, nota `:51` e E `:65` sem atomic próprio, depende do chamador.

**Inversões e cadastro**

A distinção entre Pauta nova e Pauta existente é relevante. O E4B faz INSERT de Pauta nova após Contador. Cancelar/lida/feita atualizam pauta existente antes do Contador. A ordem invertida é provada em `app/chamados/services/fecho_runtime.py:131–139` e `app/pautas/services.py:238–241,270–274,295–299,317–320`. Um ciclo pelas mesmas linhas SQL e simultaneidade efetiva de produção estão [nao verificado]. Os comandos de cabeça/filhas e passivo ainda realizam Pauta→Contador→Pauta dentro do mesmo atomic.

`lavrar` pode sobrescrever contagem antiga porque COUNT ocorre antes de UPDATE `app/pautas/services.py:392–395`, concorrendo com cada escrita e com o cron. A lavra concorrente já produz dano real [nao verificado].

`feita` e `cancelar` podem decidir pelo mesmo estado anterior e ambas gravarem, associando os dois carimbos à mesma linha. Lida/feita concorrentes podem sobrescrever datas. As releituras são posteriores ao UPDATE `app/pautas/services.py:263–274,311–320,236–241`. Efeitos reais em produção [nao verificado].

O guardião de Colaborador não cabe genericamente nas Pautas comuns porque nenhuma trava de C foi adquirida e a âncora admite objetos sem dono individual (`app/pautas/models.py:32–43,83–88`; `app/pautas/services.py:175–321`). Serve para os caminhos que já possuem C travado, como comando pago x devido `:202` e fábrica cadastro `:384`. A guarda apenas verifica registro e não substitui releitura `app/chamados/services/trava_do_colaborador.py:92–116`.

**Inventário de leitura**

- Todos escritores de `app/pautas/`: `services.py`, `views.py`, `models.py`, `semanal.py`, `urls.py`, `context_processors.py`, `management/commands/{lavrar_pautas,pauta_dia_em_aberto,pauta_folga_nao_definida_exportada,pauta_pago_x_devido_exportada,suporte_hasner}.py`. Varridos `apps.py`, `__init__.py` e `migrations/0001_initial.py` por rg. `migrations/0002,0003` e testes sem leitura de janela.
- Chamadores/janelas: `app/core/services/crons_quebrados.py`, `app/core/management/commands/{alarme_arvore,alarme_esteira,cron_quebrado}.py`, `app/core/observ.py`, `app/core/utils.py`, `app/api/views{,_core}.py`, `app/api/views_mensageria.py`, `app/chamados/services/{fecho_runtime,fabrica_da_celula,passivo_validado,competencia_trancada,resposta_tardia,trava_do_colaborador}.py`, `app/chamados/models.py`, `app/chamados/reconciliador.py`, `app/config/crons.py`, `app/colaboradores/{models,signals}.py`, `app/colaboradores/services/estrutura.py`, `app/ponto/{registro_batida.py,services/afastado_avisa.py,services/cartorio.py,services/fechamento.py}`.
- `api_mensageria_pautas` exclusivamente leitura `app/api/views_mensageria.py:1327–1367`; context processor escreve apenas cache `app/pautas/context_processors.py:24–34`.
- Fronteiras exteriores ao recorte identificadas por rg, sem auditoria integral: `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py`, `app/folha/management/commands/pre_fechamento.py`, `app/ferias/management/commands/pautas_de_ferias.py`, `app/ponto/services/{pautas_do_esmeril,autorizacao_he_periodo,pautas_dos_deslogados,pautas_dos_discordantes,ausencia,vigia_ausencia,cobertura,afastado_avisa,fechamento}.py`, `app/escala/services/fase_12x36.py`. Provas integrais dessas fronteiras [nao verificado].

## 20/12 15:22 · sessao 58f54353cfda · - · - · origem=Ronald (tmux)

Classificação de 77 laudos entre 06 e 12/12:

| Data | Causal | Menção/outra | Insuficiente | Fora do domínio |
|---|---:|---:|---:|---:|
| 12/12 | 5 | 3 | 3 | 5 |
| 11/12 | 18 | 20 | 10 | 1 |
| 10/12 | 1 | 4 | 1 | 1 |
| 06/12 | 1 | 1 | 3 | 0 |
| **Total** | **25** | **28** | **17** | **7** |

Identifiquei 19 defeitos distintos nos trechos, incluindo três casos limítrofes explicitados ao agente principal. Quatro envolvem ordem interentidades. Nenhum dos 19 possui evidência suficiente de prevenção somente por `exigir_colaboradores_travados`. A guarda verifica o registro da trava de C, conforme `app/chamados/services/trava_do_colaborador.py:92–100`.

A ordem Empresa → Colaborador já está expressa em `app/folha/export.py:599–619`, com conferência opcional da precedência em `app/folha/export.py:650–672`. A cobertura permanece divergente no passivo, que toma Colaborador antes de alcançar a regeneração que pode pedir Empresa (`app/chamados/services/passivo_validado.py:426–445`, `app/ponto/portas/celula.py:263–280`).

Encaminhei ao agente principal a classificação individual dos 77 laudos, os 19 defeitos, respectivas portas, referências e verificações da cópia. Impacto em produção [nao verificado].

## 20/12 15:22 · sessao 76dc72d7e33f · - · - · origem=Ronald (tmux)

- Portas humanas e API inventariadas por rota e encaminhamento aos serviços, com referências enviadas ao agente principal. A abertura, cobrança, arquivamento e certas atualizações de contexto usam dados lidos antes da trava.
- `arquivar_lote` e `arquivar_prescritos` adquirem travas por chamado dentro de uma transação abrangente, podendo adquirir o segundo Colaborador depois do primeiro Chamado. Respectivamente, `app/chamados/views_arquivar.py:146-159` e `app/chamados/management/commands/arquivar_prescritos.py:91-101`, via `app/chamados/models.py:529-540`.
- A limpeza de token FCM constitui escritor indireto de Colaborador sem a guarda de travas. `app/chamados/fcm_utils.py:30-43`, `app/colaboradores/fcm.py:49-60`, `app/colaboradores/services/colaborador.py:164-173`.
- A regularização externa possui operações independentes sem trava do Colaborador para editar itens, enviar, recusar e confirmar inicialmente. Sua materialização adquire Colaborador, Disputa, Chamado e Pergunta antes de escrever batidas e concluir o lote. `app/chamados/services/regularizacao_ext.py:104-209,265-278,334-368`.
- Comandos agendados e manuais, respectivos caminhos de escrita, arquivos examinados e limites da leitura foram enviados ao agente principal. Nenhuma escrita foi executada. A concorrência efetivamente ocorrida em produção permanece [nao verificado].

_5731 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
