# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 11:22** · publicado em **18/12/2026 11:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 11:22 · sessao fc0166286c6a · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: sessão conferir recorte e mutante | onde: app/ponto/motor_calculo_v2.py:2186.

### Cura c66

- Localização das janelas no fuso da casa ao recebê-las do cadastro. Os demais usos estavam preparados para receber instantes localizados. `app/ponto/motor_calculo_v2.py:2186`
- Contador das atas corrigido para exigir incremento de dois por passada. `app/ponto/tests/test_intervalo_pre_assinalado.py:1101`
- A6 corrigido para 960 minutos líquidos, preservando o aviso de teto `(1020, 960)`. `app/ponto/tests/test_o280_bateria_da_lei.py:2250`

### RED existente

O caso `test_comercial_desconta_so_a_intersecao_com_a_janela` já cobre o defeito. A presença de 375 minutos alcança somente 30 minutos da pausa cadastrada, resultando em 345 trabalhados. Sem a cura, a comparação da pausa parcial provoca o TypeError relatado em x_1. `app/ponto/tests/test_intervalo_pre_assinalado.py:726`, `app/ponto/motor_calculo_v2.py:2231`

### Revisão dos dez ERROR

| Caso | Gabarito conferido por leitura | Referência |
|---|---|---|
| C64 entrada reconhecida | 375 − 30 = 345, I=0 | `test_intervalo_pre_assinalado.py:1040` |
| Col1023 | 502 − 22,1 = 479,9. Base normal 440, sobra de 39,9, paga com piso ou autorização | `test_intervalo_pre_assinalado.py:1153` |
| Pausa parcial no início | 500 − 19,9 = 480,1. Base 460, pendência 20,1. Com piso 25, pendência zero | `test_intervalo_pre_assinalado.py:1209` |
| I26-E3 | Retorno a dois minutos do hfi, atraso zero | `test_o280_bateria_da_lei.py:5808` |
| Comercial | Trabalhados 525, 345 e 540, respectivamente | `test_intervalo_pre_assinalado.py:726` |
| D4 | 240 + 270 − 30 = 480, HE e I zeradas | `test_he_jornada_longa_pendente.py:252` |

Nenhum gabarito adicional precisou de ajuste nos casos acima.

### Mutante `c66_janela_sem_fuso`

Remove a localização na origem, restaurando a comparação entre instantes naive e aware em `app/ponto/motor_calculo_v2.py:2231`.

```diff
diff --git b/app/ponto/motor_calculo_v2.py a/app/ponto/motor_calculo_v2.py
--- b/app/ponto/motor_calculo_v2.py
+++ a/app/ponto/motor_calculo_v2.py
@@ -2183,7 +2183,6 @@ class MotorBase:
     def _intervalos_da_jornada(self, dia, pares, reconhecidos, escala, vinculo, pausas_posicionais=None):
         """Valora a pausa do dia e entrega seu rateio nos pares que o laço já atribuiu."""
         cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(dia, escala, vinculo)
-        janelas = tuple((localizar(a), localizar(z)) for a, z in janelas)
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
         pausas_posicionais = pausas_posicionais or {}
```

**Conferência local:** sintaxe dos três arquivos, `git diff --check` e `git apply --check` do mutante passaram. Suite e morte efetiva do mutante reservadas à sessão [nao verificado]. [nao verificado]

## 18/12 11:19 · sessao 260d83bdd0f8 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessão executar a prova real no host | onde: bin/tests/test_suite_impacto_host_mundo.sh:591

Cura entregue em [app/r.md](/home/ronald/wt-codex-selos-lentos-censo-300-110438/app/r.md:1), com diff integral, resultados por caso e descrição dos mutantes.

- Contrato sintético passou. [nao verificado]
- A base e os 10 mutantes produziram RED pelos motivos registrados em `app/r.md:34`.
- Prova com bwrap real e certificação pelo Code/opus [nao verificado].

## 18/12 11:19 · sessao ff060ab7e5da · O317 · leitura · origem=Code

RESUMO: achado | proximo: centralizar a prova e a publicacao da lavra no escritor mensal, com escopo transacional do ato | onde: app/ponto/services/fechamento.py:648

# O317 — Dossiê para o construtor, fatia 2/2

**DECIDIDO PELA LEI do escritor único: desenho A, mapa do ato consultado e publicado pelo escritor mensal.** Reaproveitar a estrutura da 1/2, ampliar a prova dos insumos e transmitir o contexto do ato pelas portas financeiras comuns. `app/docs/GLOSSARIO.md:12` · `app/core/portas.py:505` · `app/ponto/services/fechamento.py:636-653,1563-1568`

A fila exclusivamente pós-commit tem incompatibilidades com a REGEN síncrona, a revisão administrativa, a revogação de HE e o consumidor durável. `app/ponto/portas/regen_exportada.py:286-307` · `app/ponto/services/fechamento.py:2229-2242,2337-2360` · `app/chamados/reconciliador.py:1644-1659`

A análise utiliza os anexos fornecidos e a cópia. Hash independente, execução dos RED, concorrência real e resultados do desenho proposto [nao verificado].

## 1. Comparação dos desenhos

### A. Consulta e publicação dentro de `recalcular_fechamento_mes`

Reúne no escritor a decisão hoje dividida entre a REGEN e o callback financeiro. Reutiliza a chave `(empresa_id, colaborador_id, mes, ano)`, `_insumos_da_lavra_conferem` e `lavras_completas`. `app/ponto/portas/regen_exportada.py:299-305` · `app/ponto/services/fechamento.py:636-645,1563-1568,2261-2267`

O mapa acompanha o ato e seus efeitos financeiros. Uma lavra posterior aproveita a chave quando existe prova de lavra completa, sobrevivente à transação e ainda válida diante dos insumos atuais. A implementação dessa prova integral está [nao verificado].

### B. Fila por transação externa

Os produtores registrariam solicitações financeiras e o processamento seria concentrado no fim do ato. Reutilizaria `on_commit`, `EfeitoMensalDeUmDia` e o agrupamento por competência já presente em `recalcular_por_evento`. `app/ponto/services/efechamento.py:2244-2287` · `app/ponto/services/efeito_mensal.py:6-12`

Esse desenho resolve a multiplicidade de solicitações diferidas quando todos os fatos antecedem o processamento. A premissa deixa de valer diante de callbacks que modificam fatos, como a reavaliação de células e o julgamento adiado. `app/ponto/portas/celula.py:612-627` · `app/ponto/services/cartorio.py:2428-2435`

### Comparação dos contratos

As soluções da tabela são propostas para construção. Sua execução está [nao verificado].

| Situação | A — Mapa no escritor | B — Fila ao fim da transação |
|---|---|---|
| Savepoint revertido | Descartar a publicação pertencente ao savepoint. | Descartar as solicitações dele. |
| Rollback externo | Descartar provas provisórias e callbacks. | Descartar todas as solicitações. |
| Atomic aninhado | Compartilhar o contexto do ato, respeitando a vida transacional de cada publicação. | Acumular até o commit externo. | [nao verificado]
| `on_commit` dentro de `on_commit` | Reativar o contexto capturado, reavaliar a validade da prova. | Pode haver nova solicitação depois da drenagem inicial. |
| Autocommit | Cada ato independente tem seu próprio contexto. | A solicitação pode ser executada imediatamente, sem oportunidade de agrupamento posterior. |
| Callback modifica insumo | Nova lavra quando a prova anterior envelheceu. | Exige nova drenagem ou conhecimento prévio de todos os callbacks. |
| Falha da lavra | Chave permanece disponível para recuperação. | A fila precisa preservar a possibilidade de nova tentativa. |
| Dois atos concorrentes | Mapas independentes, travas existentes. | Filas independentes, travas existentes. |

Existe precedente vivo para associar registros em memória à vida dos savepoints por meio de `connection.run_on_commit`, incluindo descarte por rollback. `app/chamados/services/trava_do_colaborador.py:16-29,39-68` · `app/folha/export.py:618-636`

| Contrato específico | A | B |
|---|---|---|
| `apos_lavra` | A cobertura financeira precisa entregar a obrigação do solicitante no atomic correspondente. | Adiar a lavra desloca a obrigação para fora do ato. `app/ponto/portas/he.py:544-550` |
| `pautas_dp` | Reutilizar os IDs das pautas realmente produzidas, conservando a coleta e sua ordem. | A drenagem precisa terminar antes do consumidor desses IDs. `app/ponto/services/fechamento.py:2254-2272` · `app/ponto/management/commands/aplicar_col900.py:187-210` |
| `lavras_regen` | Evolui para o mapa geral do ato. | A prova da REGEN síncrona continua necessária. `app/ponto/portas/regen_exportada.py:286-305` |
| PEDIDO financeiro | Baixa exige cobertura demonstrada daquele pedido ou veto definitivo. | Adiar a lavra interfere na baixa transacional do consumidor. `app/chamados/reconciliador.py:1644-1659` |
| Evento de célula | Preserva as demais obrigações da entrega. | Requer coordenação entre a drenagem financeira e a entrega. `app/ponto/portas/celula.py:1517-1545` |
| E4B | Execução síncrona usa o mesmo escritor e a mesma cobertura. | A fotografia posterior ficaria anterior à lavra diferida. `app/chamados/services/foto_e4b.py:70-95` |
| REGEN síncrona | Preserva mensal, retrato, confirmação e emissão dos pedidos. | Exigiria alterar a sequência síncrona. `app/ponto/portas/regen_exportada.py:286-307` |
| `no_atomic_do_ato` | Conserva propagação de falha, tratamento de veto e `apos_lavra`. | A falha pós-commit já não pode desfazer a decisão. `app/ponto/services/fechamento.py:2229-2242` |
| `recalcular_na_revisao` | Conserva a revisão e a lavra no mesmo ato. | Deslocaria a possibilidade de falha para depois da revisão. `app/ponto/services/fechamento.py:2337-2360` |
| `TestCase.captureOnCommitCallbacks` | Exercita contexto e efeitos, com teste complementar de commit real. | A captura artificial pode simular uma drenagem diferente da real. `app/chamados/tests/_ato_da_fixture.py:7-27` |

**Recomendação:** A. A lei literal determina publicação da chave pelo escritor. O código oferece a estrutura correspondente e possui obrigações síncronas que impedem a adoção uniforme de B. O agrupamento de fatos antes da lavra, quando permitido pelo contrato da porta, complementa A. `app/ponto/services/fechamento.py:648,1563-1568,2229-2242` · `app/docs/LEIS.md:65`

## 2. Desenho recomendado

### 2.1. Função dona e assinatura

Dona da decisão: `recalcular_fechamento_mes`. O escritor já devolve contagem, vetos e a prova das lavras completas. `app/ponto/services/fechamento.py:648-682,1563-1568,1609-1612`

Proposta de assinatura [nao verificado]:

```python
recalcular_fechamento_mes(
    mes, ano, empresa_id=None, colaborador_ids=None,
    # demais argumentos atuais
    *,
    # demais argumentos nomeados atuais
    lavras_completas=None,
)
```

A assinatura conserva os argumentos atuais. Evoluir `lavras_completas` para informar a prova obtida por lavra efetiva ou cobertura válida, distinguindo ambas. Preservar a semântica dos contadores e dos vetos. A REGEN e os consumidores síncronos precisam conseguir distinguir sucesso efetivo, cobertura e ausência de cobertura. `app/ponto/services/fechamento.py:682,1562-1568,1609-1612`

A porta `recalcular_por_evento` continua sendo o despacho comum, com captura automática do contexto. A decisão financeira atualmente situada em `:2261-2264` migra para o escritor. `app/ponto/services/fechamento.py:2210-2287`

### 2.2. Vida do mapa

Proposta para construção [nao verificado], baseada nos registros transacionais e contextos já existentes. `app/chamados/services/trava_do_colaborador.py:16-68` · `app/ponto/juiz_batida.py:191-208`

1. **Nascimento.** Nas entradas compostas, o proprietário do ato abre o contexto junto à sua fronteira transacional. No passivo, essa fronteira já existe por par. `app/chamados/services/passivo_validado.py:431-449,534-540`

2. **Descoberta.** Para os despachos exclusivamente diferidos, localizar o contexto sobrevivente da transação pela própria fila de callbacks, seguindo o padrão de `_TravaDoColaborador`. As solicitações da mesma transação capturam a mesma referência. `app/chamados/services/trava_do_colaborador.py:39-68`

3. **Propagação.** Cada callback financeiro reativa o contexto capturado durante sua execução e restaura o anterior em `finally`. Os callbacks que modificam fatos e podem produzir novos mensais também precisam dessa captura. `app/ponto/services/fechamento.py:2283-2287` · `app/ponto/portas/celula.py:612-627` · `app/ponto/services/cartorio.py:2428-2435`

4. **Publicação provisória.** Uma lavra síncrona registra o comprovante associado ao savepoint que a contém. Enquanto a transação está aberta, a cobertura depende de o registro continuar sobrevivente na fila transacional. `app/chamados/services/trava_do_colaborador.py:19-24,46-68`

5. **Confirmação.** Antes de entregar os callbacks ao commit do ato composto, consolidar somente os comprovantes sobreviventes. O sucesso da REGEN exige também o retrato. Um callback executado após commit recebe a referência já consolidada. `app/ponto/portas/regen_exportada.py:286-305`

6. **Morte.** Na saída do ato, restaurar o contexto anterior. Os callbacks sobreviventes conservam apenas a referência necessária à sua execução. Rollback ou descarte do callback elimina sua possibilidade de propagação. `app/ponto/registro_batida.py:255-277` · `app/ponto/juiz_batida.py:201-208`

**Armadilha que o construtor precisa fechar:** publicar num dicionário Python dentro de um savepoint revertido deixa a chave viva em memória. Além disso, registrar a confirmação da REGEN como callback posterior aos callbacks das batidas confirma tarde demais. A implementação precisa respeitar ambos os casos, usando o escopo proprietário e registros sujeitos ao rollback. `app/ponto/portas/regen_exportada.py:299-305` · `app/chamados/services/trava_do_colaborador.py:19-24` · [nao verificado]

Evitar reordenar `run_on_commit`: existe leitor que utiliza a própria ordem dos registros de trava. `app/folha/export.py:627-636`

### 2.3. Prova de insumos

A prova atual possui janela e feriados. Isso explica os bloqueios apontados no anexo b11. `app/ponto/services/fechamento.py:627-645,1563-1568`

A prova ampliada deve decorrer das mesmas autoridades lidas pelo escritor.

| Insumo | Fonte a conferir |
|---|---|
| Empresa atual e competência | `app/ponto/services/fechamento.py:2254-2262,2314-2333` |
| Janela e feriados | `app/ponto/services/fechamento.py:627-645` |
| Batidas, cobertura de ausências, justificativas e vínculos | `app/ponto/services/fechamento.py:869-900` |
| CCT efetivamente consumida | `app/ponto/services/fechamento.py:972-978` · `app/core/views_config.py:309-324` |
| Ata, DNA, decisões HE e dados da apuração | `app/ponto/services/fechamento.py:831-871,972-989` |
| Teto temporal e encerramento do dia | `app/ponto/services/fechamento.py:850,1142-1145` |
| Invalidação da projeção | `app/ponto/services/fechamento.py:2028-2072` |

O carimbo `derivado_em` é particularmente útil para detectar a ausência aprovada sem célula. Sua suficiência para todos os insumos permanece [nao verificado]. `app/ponto/services/ausencia.py:1285-1286` · `app/ponto/services/fechamento.py:2067-2072`

Também seria insuficiente tomar `impressao_da_regua` como prova integral da CCT. A função possui escopo próprio. `app/core/regua_cct.py:383-425`

O construtor deve compartilhar a coleta dos insumos efetivamente consumidos pelo escritor e provar sua igualdade sob as travas pertinentes. Uma impressão feita somente depois da lavra poderia representar fatos que a lavra jamais leu. O fechamento transitivo de todas essas dependências está [nao verificado]. `app/ponto/services/fechamento.py:831-900,972-989,1104-1139`

Importante: parte da pré-carga atual antecede as travas internas da GUARDA. A prova operacional de uma pessoa deve ser obtida após reler o dono sob a ordem de travas já utilizada pelo evento. `app/ponto/services/fechamento.py:831-871,1104-1139,2314-2333`

### 2.4. Condições da publicação

| Resultado | Cobertura proposta |
|---|---|
| Mensal, diária motor, oráculo aplicável e grade completos | Publicar. |
| Grade incompleta | Deixar chave disponível para recuperação. |
| Falha do motor diário | Descartar publicação. |
| Falha do oráculo | Deixar chave disponível. |
| Rollback | Descartar comprovante. |
| Veto da GUARDA | Preservar veto e sua trilha. |
| Insumo alterado | Lavrar novamente quando permitido. |

Referências: `app/ponto/services/fechamento.py:1106-1139,1367-1373,1502-1503,1546-1568,1585-1602` · `app/ponto/portas/regen_exportada.py:300-305`. Implementação [nao verificado].

`processados` sozinho é insuficiente como confirmação de lavra completa, pois a falha do oráculo pode coexistir com o mensal motor. `app/ponto/services/fechamento.py:1546-1568`

### 2.5. Efeitos obrigatórios

- **`apos_lavra`:** a revogação de HE atualiza a decisão e solicita a relavratura de seu retrato no mesmo atomic. Se houver cobertura válida, a obrigação ainda pendente precisa ser cumprida, conservando a propagação das falhas. `app/ponto/portas/he.py:544-550` · `app/ponto/services/he_pendente_lavrado.py:287-310`

- **Pautas DP:** entregar ao coletor os IDs efetivamente produzidos pela lavra correspondente. Preservar `pauta_dp_propria` e a ordem de coleta. `app/ponto/services/fechamento.py:1569-1570,2254-2272` · `app/ponto/portas/regen_exportada.py:307-330`

- **Baixa durável:** pedidos nascidos cobertos pela lavra do ato podem receber baixa antes do commit. Pedidos anteriores e pedidos nascidos após alteração de insumo conservam a obrigação financeira própria. O R13 já fixa essa distinção. `app/chamados/tests/test_o317_b1_lavra_unica.py:651-712` · `app/ponto/portas/celula.py:1539-1545`

- **Consumidor:** cada pedido possui transação durável própria. A baixa financeira deve acompanhar a lavra completa ou o veto definitivo. A entrega do evento de célula tem suas demais condições. `app/chamados/reconciliador.py:1590-1626,1644-1659`

- **E4B:** conservar o tipo reconhecido `EfeitoMensalDeUmDia`, a execução antecipada e a fotografia subsequente. `app/chamados/services/foto_e4b.py:70-95` · `app/ponto/services/fechamento.py:2293-2311`

- **Savepoint manual do E4B:** o command descarta explicitamente a cauda de callbacks quando recusa uma unidade, inclusive depois da fotografia. O comprovante da unidade recusada precisa morrer junto. `app/chamados/management/commands/backfill_fio_morto_e4b.py:538-576`

- **Concorrência:** cada ato mantém contexto próprio. As travas existentes serializam os caminhos que passam pela porta de evento. A cobertura dessas travas sobre todos os escritores de cadastro e CCT está [nao verificado]. `app/ponto/services/fechamento.py:2314-2333`

## 3. Produtores que mudam e produtores que herdam

### 3.1. Mudança direta proposta

| Sítio | Mudança necessária |
|---|---|
| `app/ponto/services/fechamento.py:648,2210,2293,2337` | Centralizar consulta/publicação e tratar os contratos síncronos. |
| `app/ponto/services/efeito_mensal.py:6-12` | Transportar o contexto, preservando a representação reconhecida pelo E4B. |
| `app/ponto/registro_batida.py:255-277,404-420` | Retirar o transporte por atributo da instância, integrar a revisão síncrona. |
| `app/chamados/services/passivo_validado.py:534-549` | Abrir o contexto por par, em aberta e exportada. |
| `app/ponto/portas/regen_exportada.py:271-307` | Usar publicação central, condicionada ao retrato completo. |
| `app/ponto/portas/celula.py:570-572,1400-1411` | Retirar o transporte manual do mapa. |
| `app/ponto/portas/celula.py:612-627,791-810` | Propagar o contexto pelos callbacks que podem produzir novos fatos. |
| `app/ponto/services/cartorio.py:2428-2435` | Capturar contexto no julgamento adiado. |
| `app/chamados/signals.py:127-171` | Conferir propagação nas retomadas e materializações diferidas. |
| `app/ponto/portas/he.py:544-550` | Preservar retrato, `apos_lavra` e atomic da revogação. |
| `app/chamados/services/foto_e4b.py:70-95` | Manter execução antecipada pela decisão central. |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:538-576` | Vincular a vida da cobertura à unidade fotografada. |
| `app/chamados/reconciliador.py:1644-1659` | Consumir confirmação completa na baixa financeira. |
| `app/escala/folgas.py:794-843` | Participar do contexto na conclusão financeira síncrona. |
| `app/ponto/management/commands/celula_veredito_velho.py:172-177` | Contexto da composição julgamento seguido de lavra explícita. |

Delta proposto [nao verificado].

### 3.2. Passam a obedecer pela porta comum

Estes produtores podem continuar chamando suas portas habituais, desde que a propagação central do contexto esteja selada.

| Família | Sítios |
|---|---|
| Batidas novas, alteração, retratação e exclusão | `app/ponto/registro_batida.py:222-229,330-400,424-447` |
| Aceite de folga e validação | `app/chamados/services/validacao.py:634-635,808-817` |
| Decisão ordinária de HE | `app/ponto/portas/he.py:177-250` |
| Autorização HE por período | `app/ponto/services/autorizacao_he_periodo.py:249-301,343-359` |
| Edição de célula, ata, troca, permuta, reversão e geração | `app/ponto/portas/celula.py:784-810,930-932,1253-1255,1393-1395,1493,1558-1577` |
| Reversões de vínculo e escala | `app/colaboradores/services/vinculo.py:1058-1060,1144-1164` |
| Signals de batida, ausência e justificativa | `app/ponto/signals.py:97-114,167-188,197-207` |
| Signal de chamado | `app/chamados/signals.py:195-230` |
| Vigência, âncora e feriado | `app/escala/signals.py:35-135` · `app/core/signals.py:29-42` · `app/ponto/services/cadastro_futuro.py:70-96` |
| Veredito e julgamentos decorrentes de cadastro | `app/ponto/services/veredito_celula.py:236` · `app/colaboradores/services/pos_vinculo.py:80` · `app/escala/regua_defesa.py:690` |
| Reconciliação e cobrança | `app/chamados/services/cobrar_dia.py:41` · `app/chamados/reconciliador.py:892` · `app/ponto/services/furos_sem_cobranca.py:128` |
| Gerador, cartório e vigia | `app/ponto/management/commands/gerar_celulas.py:323-349` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/services/vigia_de_hora.py:183` |
| Rejulgamentos corretivos | `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78` · `app/ponto/management/commands/curar_residuo_bug115.py:146` |

A herança automática desses produtores é resultado esperado do desenho [nao verificado].

### 3.3. Poda pela L-111

Após a migração, retirar:

- `acompanhar_lavra_da_regen` e `_lavras_regen_do_plantio`. `app/ponto/registro_batida.py:255-277`
- Os parâmetros e repasses de `lavras_regen` que perderem seus consumidores. `app/ponto/portas/celula.py:570-572,1400-1411` · `app/ponto/services/fechamento.py:2212,2261-2264`
- A publicação direta do mapa pela REGEN e a consulta descentralizada no callback. `app/ponto/portas/regen_exportada.py:299-305` · `app/ponto/services/fechamento.py:2261-2264`

A confirmação pós-retrato continua tendo função. A proteção local `_BATIDA_QUE_AGENDA_MENSAL` também possui consumidores próprios e deve ter seu contrato conferido antes de eventual retirada. `app/ponto/portas/regen_exportada.py:290-307` · `app/ponto/registro_batida.py:27-51` · `app/ponto/portas/celula.py:1576`

A L-111 exige retirada da função que perdeu o último chamador de produção, de seus testes exclusivos e do pendente correspondente. `app/docs/LEIS.md:139`

## 4. Alcance de “todos os caminhos”

A unidade exigida na O317 é a lavra financeira decorrente do mesmo ato, por pessoa e competência, em aberta e exportada. Mudança posterior dos fatos exige nova apreciação, conforme L-113. `app/docs/LEIS.md:160-161` · `app/ponto/services/fechamento.py:636-645,2261-2267`

### Caminhos que devem ficar fora da supressão automática

| Família | Motivo e sítios |
|---|---|
| Leitura do devido | Precisa entregar a derivação atual em memória. `app/ponto/services/fechamento.py:2169-2177` · `app/folha/views.py:181-183` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125-126` |
| DIFF e medição | Precisam executar a apuração solicitada pelo instrumento. `app/ponto/services/diff_frota.py:84-87` · `app/ponto/management/comm

[truncado em 20000 de 36050 caracteres]

## 18/12 11:19 · sessao b4ff7ea04680 · MOTOR-LE-O-TURNO · construtor · origem=Code

**t13b entregue para conferência do Code.**

- Cura dos bloqueios 1–5 e do crédito R3. `app/ponto/motor_calculo_v2.py:3779`
- Casos H1–H9, controles e verificações da publicação. `app/ponto/tests/test_he_jornada_longa_pendente.py:340`
- [r.md](</home/ronald/wt-codex-motor-le-o-turno-105907/app/r.md:1>) com as contas, motivos previstos do RED e 34 mutantes nomeados em blocos diff.

**Dois pontos registrados no relato**

- H3 do x_5 tem uma variante cuja HE paga é zero devido aos 60 minutos de intrajornada suprimida. A conta foi explicitada. `app/r.md:21`
- O rótulo de CXR permanece pendente pela restrição expressa de somente leitura. `app/ponto/services/cxr_na_lista.py:134`

Sintaxe AST e `git diff --check` conferidos. RED, suíte inteira e morte dos mutantes [nao verificado], conforme o rito de certificação pelo Code. [nao verificado]

## 18/12 11:15 · sessao f4717ab57a72 · - · - · origem=Ronald (tmux)

**Recomendo o mapa por ato, com consulta e publicação no escritor mensal.** A fila exclusivamente pós-commit conflita com três contratos síncronos: REGEN, revogação de HE e pedidos duráveis. `app/ponto/portas/regen_exportada.py:271-307` · `app/ponto/portas/he.py:544-550` · `app/chamados/reconciliador.py:1644-1659`

- **Escopo automático:** há precedente para descobrir registros pertencentes à transação corrente pela fila `run_on_commit`. Django elimina registros do savepoint revertido. `app/chamados/services/trava_do_colaborador.py:16-29,41-68`. O registro não está disponível depois do commit, exigindo captura explícita pelo callback. Compartilhar um dicionário mutável sozinho não resolve a publicação síncrona seguida de rollback. A implementação completa dessa solução está [nao verificado].
- **REGEN:** manter a confirmação após mensal, `retratar_exportada`, grade completa e emissão do pedido. A cobertura do mensal depende dessa sequência. `app/ponto/portas/regen_exportada.py:286-307`.
- **HE:** a revogação exige lavra e atualização do retrato no mesmo atomic, propagando falhas. `app/ponto/services/fechamento.py:2229-2242` · `app/ponto/portas/he.py:544-550` · `app/ponto/services/he_pendente_lavrado.py:287-310`. Alteração de decisão invalida prova anterior. Se houver cobertura válida, cumprir a obrigação de retrato ainda pendente sem inventar contagem de lavra.
- **R23:** testar `autorizacao_he_periodo.confirmar`, que envolve a autorização em transação externa. Dois dias autorizados na mesma competência produzem hoje dois despachos, devendo convergir para uma lavra. O ensaio `previa` deve permanecer com zero. `app/ponto/services/autorizacao_he_periodo.py:249-301,306-359`. Já `recusar_em_lote` declara cada DIA como ato independente. Dois dias significam dois atos e duas lavras. `app/ponto/portas/he.py:254-285`.
- **Pautas DP:** guardar somente IDs efetivamente gravados e transferir ao coletor depois da saída da trava. `app/ponto/services/fechamento.py:1569-1570,2254-2272`. O command de reversão depende da FIFO dos callbacks para fotografar o resultado e registrar as pautas. `app/ponto/management/commands/aplicar_col900.py:187-210`.
- **Pedido durável:** cada pedido atual possui atomic `durable=True` e trava própria, baixa financeira no commit da lavra ou veto definitivo. O evento de célula permanece pendente até cumprir as demais etapas. `app/chamados/reconciliador.py:1590-1626,1644-1659` · `app/ponto/portas/celula.py:1517-1545`. Dois pedidos independentes não compartilham automaticamente um ato. Agrupá-los exige preservar a baixa transacional e a falha.
- **E4B:** manter execução imediatamente síncrona de `lavrar_efeito_mensal_no_ato`, com suas guardas atuais, usando escopo de cobertura exclusivo da unidade fotografada. `app/chamados/services/foto_e4b.py:70-95` · `app/ponto/services/fechamento.py:2293-2311`. O backfill usa savepoint manual, invisível a `savepoint_ids`, e apaga explicitamente callbacks após recusa, inclusive recusa posterior à lavra. O mapa também precisa morrer com a unidade recusada. `app/chamados/management/commands/backfill_fio_morto_e4b.py:538-576`.
- **Callbacks:** `EfeitoMensalDeUmDia` é um tipo exato reconhecido pelo E4B. Eventos multi-dia usam outra representação; preservar essa distinção. `app/ponto/services/efeito_mensal.py:6-12` · `app/ponto/services/fechamento.py:2283-2287`. Callbacks genéricos que agendam novo mensal após commit precisam herdar expressamente o escopo pela captura no ponto onde são registrados. `app/ponto/portas/celula.py:612-627,791-810`.
- **Frota:** preservar `invalidar_mensal_da_frota`, que agrupa datas por competência e invalida a projeção em vez de despachar mensal. `app/ponto/portas/celula.py:117-135,1569-1577`.

**Delta e poda.** Centralização elimina `acompanhar_lavra_da_regen`, `_lavras_regen_do_plantio` nas instâncias, e a passagem manual pelos parâmetros de batida e célula. `app/ponto/registro_batida.py:255-277` · `app/chamados/services/passivo_validado.py:534-540` · `app/ponto/portas/celula.py:143,470,482,570-572,1400-1411`. A emissão de pedidos e a confirmação pós-retrato da REGEN permanecem necessárias. `app/ponto/portas/regen_exportada.py:271-307`.

Reprodução, desempenho e implementação do desenho proposto [nao verificado]. Somente leitura.

## 18/12 11:15 · sessao 10585a9b5717 · - · - · origem=Ronald (tmux)

### Matriz RED revista

Contagens previstas para uma pessoa, competência e fixture com os despachos indicados. A execução dos RED está [nao verificado]. A cópia possui instrumentação para contar atualizações mensais e lavras diárias separadamente. `app/chamados/tests/test_o317_b1_lavra_unica.py:92-108`

| RED | Porta e cenário | Hoje → cura | Mutante |
|---|---|---|---|
| R14 | Passivo aberto, três batidas. `app/chamados/services/passivo_validado.py:534-540` | 3 → 1 | Mapa somente exportada |
| R15 | Três batidas, primeira falha no motor diário. `app/ponto/services/fechamento.py:1490-1494` | 3 tentativas, 2 completas → 2 tentativas, 1 completa | Publicação sem lavra |
| R16 | Feriado alterado entre callbacks. `app/ponto/services/fechamento.py:636-645` | 2 → 2 | Ausência de conferência do insumo |
| R17 | Dois atos independentes, uma batida cada. `app/ponto/registro_batida.py:255-277` | 2 → 2 | Mapa sobrevive ao ato |
| R18 | Duas batidas em cada uma de duas competências. `app/ponto/services/fechamento.py:2261-2267` | 2+2 → 1+1 | Chave omite competência |
| R19 | Passivo exportado e julgamento por mudança de chamado. `app/chamados/signals.py:195-230` | 2/3/2 → 1/1/1, conforme e2 | Célula desconhece cobertura |
| R20 | Passivo aberto com três batidas. `app/chamados/services/passivo_validado.py:534-540` | 3, mais eventuais efeitos de célula → 1 | Cobertura só exportada |
| R21 | `validar_pergunta`, uma resposta e duas marcas novas no mesmo atomic. `app/chamados/services/validacao.py:755-850` | 3, mais eventuais efeitos de célula → 1 | Despacho da validação independente |
| R22 | Aceite de folga com um efeito de célula. `app/chamados/services/validacao.py:588-635,797-798` | 2 → 1 | Exclusão do aceite |
| R23 | `confirmar` HE em dois dias. `app/ponto/services/autorizacao_he_periodo.py:277,343` | 2 → 1 | Despacho independente por decisão |
| R24 | Revogação HE com outro efeito da mesma competência. `app/ponto/portas/he.py:549-550` | 2 → 1, preservando `apos_lavra` | Efeito obrigatório perdido no reaproveitamento |
| R25 | Save de vínculo sob atomic, dois trechos da mesma competência efetivamente despachados. `app/escala/signals.py:73-83,125-135` | 2 → 1 | Mapa limitado à batida |
| R26 | Gerador hoje e criação de outra célula. `app/ponto/management/commands/gerar_celulas.py:323-349` | 1 → 1 diretamente. Variante com reavaliação que efetivamente despacha 2 → 1 | Propagação perdida na reavaliação |
| R27 | Três efeitos financeiros equivalentes capturados pelo E4B. `app/chamados/services/foto_e4b.py:70-95` | 3 → 1 | Execução manual contorna cobertura |
| R28 | Pedido emitido coberto pela REGEN. `app/ponto/portas/celula.py:1539-1545` | 1 → 1, consumidor com zero lavras financeiras | Baixa indevida ou entrega repetindo mensal |
| R29 | Primeiro ato e pedido independente após alterar CCT. `app/core/views_config.py:309-324` | 2 → 2 | Baixa por mera identidade da chave |
| R30 | Restaurar marca com efeito financeiro de célula. `app/ponto/registro_batida.py:404-420` | 2 → 1 | Revisão síncrona desconhece cobertura |
| R31 | Plano de Folgas confirmado com conclusão direta e efeito de célula. `app/escala/views_plano_folgas.py:167-175,239-252` | 2 → 1 | Cobertura não preserva Pauta ou foto financeira |
| R32 | `celula_veredito_velho --aplicar` com uma lavra explícita de frota e um callback equivalente. `app/ponto/management/commands/celula_veredito_velho.py:155-195` | 2 → 1 na composição coberta. Ensaio padrão, uma tentativa e zero commits | Supressão da lavra explícita ou repetição do efeito coberto |
| R33 | Primeira grade indisponível, outras duas disponíveis. `app/ponto/services/fechamento.py:1367-1373` | 3 tentativas, 2 completas → 2 tentativas, 1 completa | Publicação de chave com grade incompleta |
| R34 | Aprovar ausência sem célula entre callbacks. `app/ponto/views.py:2877-2879` | 2 → 2 | Prova omite ausência |
| R35 | `form_sindicato` altera CCT entre callbacks. `app/core/views_config.py:261,309-324` | 2 → 2 | Prova omite CCT |
| R36 | Julgamento adiado altera ata. `app/ponto/services/cartorio.py:2428-2435` | 2 → 2 | Prova omite ata |
| R37 | Julgamento adiado preserva insumo e efetivamente agenda outro mensal. `app/ponto/services/cartorio.py:2428-2435` | 2 → 1. Controle sem novo despacho 1 → 1 | Callback adiado perde contexto |
| R38 | Competência entregue pela GUARDA. `app/ponto/services/fechamento.py:1106-1139` | 0 → 0 | Desvio da guarda |

### Ressalvas de desenho

- A validação chama a materialização adicional depois da saída de seu atomic principal. Uma fila exclusivamente transacional não cobre automaticamente essa composição. `app/chamados/services/validacao.py:850-858`
- A prévia de HE utiliza o mesmo ato da confirmação e reverte deliberadamente a transação, inclusive os despachos. `app/ponto/services/autorizacao_he_periodo.py:306-327`
- O gerador utiliza `recalculo=False` para a regeneração de hoje. R26 precisa provar que a reavaliação efetivamente produz outro efeito. `app/ponto/management/commands/gerar_celulas.py:323-325`
- As telas do Plano de Folgas são atômicas. A fotografia anterior e a conclusão guardada são leituras e precisam continuar funcionando. `app/escala/views_plano_folgas.py:134-135,181-182`, `app/escala/folgas.py:776-790,839-843`
- O cartório deliberadamente não executa o julgamento adiado durante uma captura manual enquanto existe atomic aberto. R36 e R37 exigem commit real. `app/ponto/services/cartorio.py:2428-2435`
- O registro transacional de travas já utiliza sentinelas em `run_on_commit`, com a vida dos savepoints. É molde reutilizável, porém o contexto pós-commit deve ser capturado antes que a fila seja esvaziada. `app/chamados/services/trava_do_colaborador.py:19-24,46-68`
- O E4B reverte savepoints manuais e remove explicitamente os callbacks da tentativa. A nova representação precisa participar do mesmo descarte. `app/chamados/management/commands/backfill_fio_morto_e4b.py:574-576`
- `TestCase` não comita. As fixtures existentes simulam o fim do ato retirando exclusivamente os sentinelas de travas. O R17 precisa confirmar independência real mediante `TransactionTestCase`. `app/chamados/tests/_ato_da_fixture.py:7-9,22-27`, `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:29-34`

R14–R18 constam do anexo b11. A implementação deles nesta cópia permanece [nao verificado]. Os mutantes descritos na matriz representam os defeitos que os testes devem detectar. Sua morte por asserção permanece [nao verificado]. [nao verificado]

## 18/12 11:14 · sessao 85af6e47b202 · - · - · origem=Ronald (tmux)

**Recomendação A, com mapa de escopo explícito e decisão no escritor.** A centralização aproveita `recalcular_fechamento_mes`, a prova de insumos e a saída de lavras completas já existentes. `app/ponto/services/fechamento.py:636-653,1561-1568`.

- A consulta deve ocorrer sob as travas Empresa → Colaborador, antes de carregar insumos. Hoje feriados, células e batidas são carregados antes das travas internas da GUARDA. `app/ponto/services/fechamento.py:831-870,1104-1139,2314-2333`.
- A prova atual cobre janela e feriados. Deve abranger os insumos consumidos, incluindo ausência, CCT, ata, HE e teto temporal. `app/ponto/services/fechamento.py:636-645,869-900,972-989,1142-1145`. Completude dessa prova [nao verificado].
- `derivado_em` auxilia a verificação de ausência, porém sua cobertura integral [nao verificado]. `invalidar_previsto` zera outro carimbo. `app/ponto/services/fechamento.py:2019-2025,2067-2072`.
- Publicar somente após mensal, diária motor, oráculo quando aplicável e grade completa. O contador `processados` pode aumentar quando o oráculo falhou. `app/ponto/services/fechamento.py:1367-1373,1502-1503,1546-1568`.
- Publicar depois do atomic interno ainda permite rollback do externo ou de savepoint ancestral. O mapa precisa pertencer ao escopo transacional real da lavra e seus callbacks. Uma publicação provisória jamais pode cobrir uma lavra revertida. `app/ponto/services/fechamento.py:1104,1561-1568`.
- A aplicação já registra marcadores transacionais em `run_on_commit`. `app/chamados/services/trava_do_colaborador.py:46,55,68`, `app/folha/export.py:618,627,636`. A possibilidade de reutilizar esse padrão sem alterar a ordem dos callbacks está [nao verificado].
- A fila pós-commit pura contraria as obrigações síncronas da revisão, revogação de HE e E4B. `app/ponto/services/fechamento.py:2229-2242,2293-2311,2337-2360`.
- `apos_lavra` recebe confirmação de lavra efetiva. Pautas DP são gravadas e coletadas no caminho de escrita. A supressão atual pula esses efeitos. `app/ponto/services/fechamento.py:2237-2238,2261-2272,1559-1570`. Caso esses contratos exijam nova escrita, manter chamada até construir cobertura apropriada.
- Pedidos duráveis têm identificação própria inclusive na trilha de veto. `app/ponto/services/fechamento.py:746-749,1585-1602`. Uma chave genérica não autoriza sua baixa.
- Já existe deduplicação local em `recalcular_por_evento` e `recalcular_na_revisao`. `app/ponto/services/fechamento.py:2244-2268,2349-2360`.
- Leitura, backfill diário, restauração, invalidação e frota conservam contratos próprios. `app/ponto/services/fechamento.py:569-585,648-682,1383-1390,1710-1765,2019-2072,2169-2177`.

A assinatura nova, gestão de rollback e prova integral são requisitos do construtor [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 11:08 · sessao b251fdde67a9 · O317 · censo · origem=Code

RESUMO: achado | proximo: unificar a consulta e publicacao da chave no escritor mensal | onde: app/ponto/services/fechamento.py:648

## 1. Censo dos produtores

A classe é maior que batida + lavra da célula. Há entradas síncronas que chegam diretamente ao escritor, inclusive um consumidor de pedido durável e um executor que antecipa callbacks para dentro do ato. `app/ponto/services/fechamento.py:2293-2311,2337-2360` · `app/chamados/reconciliador.py:1635-1659`

Na tabela, **A/E** significa aberta e exportada, observados os vetos da `GUARDA_COMPETENCIA`. **Mapa** significa especificamente `lavras_regen`, existente na fatia 1/2. `app/ponto/services/fechamento.py:855-857,1106-1139,2210-2212`

### Produtores operacionais

| Sítio | Gatilho | Execução | Competência | Conhece o mapa? | Pode coincidir no ato? |
|---|---|---|---|---|---|
| `app/ponto/registro_batida.py:222-229,267-277` | Batida nova | Pós-commit | A/E | Sim, quando fornecido pelo passivo exportado | Sim |
| `app/ponto/registro_batida.py:330-400` | Alteração de tipo, origem ou retratação | Pós-commit | A/E | Não | Sim |
| `app/ponto/registro_batida.py:424-447` | Exclusão de batida | Pós-commit | A/E | Não | Sim |
| `app/ponto/registro_batida.py:404-420` · `app/ponto/services/fechamento.py:2337-2360` | Restauração administrativa de batida | Síncrona | A, pelo veto da revisão | Não | Sim, com julgamento da célula |
| `app/ponto/portas/celula.py:1558-1577` | Escrita de ata/veredito | Pós-commit | A/E | **Não** | Sim |
| `app/ponto/portas/celula.py:567-581,1400-1411` | Regeneração ou edição de células | Pós-commit, agrupada por competência | A/E | Opcional | Sim |
| `app/ponto/portas/celula.py:612-627` | Reavaliação posterior à regeneração | Pós-commit, podendo agendar outro mensal | A/E | Parcial, pelo fechamento de `_agendar_mensal` | Sim |
| `app/ponto/portas/celula.py:784-810,930-932,1253-1255` | Edição humana, troca e permuta de plantão | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/celula.py:1393-1395` | Reversão da regeneração de um dia | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/celula.py:1493` | Geração de células novas e enriquecimento das existentes | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/celula.py:407-420,1525-1545` | Regeneração que emite pedido financeiro durável | Consumo posterior | A/E | Recebe `chave_lavrada` na emissão pela REGEN | Sim |
| `app/chamados/reconciliador.py:1590-1592,1635-1659` | Pedido durável pendente | Síncrona no atomic do consumidor | A/E | Não | Sim, entre pedidos distintos da mesma competência |
| `app/ponto/portas/regen_exportada.py:271-307` | REGEN do passivo validado | Síncrona no ato | E | Sim | Sim |
| `app/chamados/services/validacao.py:634-635` | Aceite de folga | Pós-commit | A/E | Não | Sim |
| `app/chamados/services/validacao.py:808-817` | Validação de resposta | Pós-commit | A/E, conforme guardas da validação | Não | **Sim, expressamente documentado** |
| `app/ponto/portas/he.py:177-250` | Decisão humana de HE | Pós-commit | A/E | Não | Sim |
| `app/ponto/portas/he.py:254-285,609-649` | Recusa ou autorização de HE em lote | Um despacho por decisão | A/E | Não | Sim |
| `app/ponto/portas/he.py:460-549` | Revogação de recusa automática de HE | Síncrona, com `apos_lavra` | A/E | Não | Sim, se houver outros efeitos financeiros |
| `app/chamados/services/foto_e4b.py:70-95` · `app/ponto/services/fechamento.py:2293-2311` | Consumo antecipado de `EfeitoMensalDeUmDia` no backfill E4B | Síncrona dentro do ato | A, com guardas próprias | Não | **Sim, um efeito por callback** |
| `app/colaboradores/services/vinculo.py:1058-1060` | Reverter vínculo para snapshot | Pós-commit | A/E | Não | Sim, com regeneração das futuras |
| `app/colaboradores/services/vinculo.py:1144-1164` | Desfazer ajuste de escala | Pós-commit | A/E | Não | Sim |
| `app/escala/folgas.py:794-843` | Conclusão da correção de folgas do Plano | Síncrona | A/E fora da guarda, leitura do devido na guardada | Não | Sim, com efeitos de célula |
| `app/ponto/views.py:1250-1276` | Botão Recalcular | Síncrona | A/E | Não | Possível em ato composto |
| `app/ponto/services/fechamento.py:569-585` | Recálculo de frota | Síncrona | A/E | Não | Possível com julgamentos anteriores no mesmo ato |

### Signals e produtores indiretos

Todos os caminhos abaixo precisam alcançar a mesma decisão de cobertura financeira quando produzirem uma nova lavra de célula. A passagem pelo escritor está em `app/ponto/portas/celula.py:1558-1577`.

| Sítio | Gatilho | Execução | Competência | Mapa? | Coincidência possível? |
|---|---|---|---|---|---|
| `app/chamados/signals.py:195-230` | Nascimento ou mudança de status de chamado | Julgamento síncrono, mensal pós-commit | A/E | Não | Sim, com plantio de batida |
| `app/ponto/signals.py:97-114,167-176` | Save/delete de batida | Julgamento síncrono, mensal pós-commit | A/E | Cobertura local da batida, sem consulta ao mapa | Sim |
| `app/ponto/signals.py:179-188` | Save/delete de ausência | Idem | A/E | Não | Sim |
| `app/ponto/signals.py:197-207` | Save de justificativa | Idem | A/E | Não | Sim |
| `app/chamados/signals.py:127-171` | Fechamento de disputa, retomada de regularizações e materialização | Síncrona ou pós-commit | A/E | Sem propagação explícita | Sim |
| `app/ponto/services/cartorio.py:2428-2435` | Julgamento adiado pela ordem das travas | Pós-commit | A/E | Não | Sim |
| `app/escala/signals.py:35-83` | Alteração de vigência de vínculo | Regeneração síncrona, efeito posterior | A/E, conforme guardas da regeneração | Não | Sim |
| `app/escala/signals.py:87-135` | Alteração da âncora de escala | Idem | A/E, conforme guardas | Não | Sim |
| `app/core/signals.py:29-42` · `app/ponto/services/cadastro_futuro.py:70-96` | Alteração/exclusão de feriado | Regeneração de futuras | Conforme dias alcançados | Não | Sim |
| `app/ponto/services/veredito_celula.py:236` | Veredito humano | Lavra da célula e mensal pós-commit | A/E | Não | Sim |
| `app/colaboradores/services/pos_vinculo.py:80` · `app/escala/regua_defesa.py:690` | Julgamento decorrente do cadastro | Idem | A/E | Não | Sim |
| `app/chamados/services/cobrar_dia.py:41` · `app/chamados/reconciliador.py:892` · `app/ponto/services/furos_sem_cobranca.py:128` | Toques e julgamentos de reconciliação | Idem | A/E | Não | Sim |

A proteção `_BATIDA_QUE_AGENDA_MENSAL` cobre somente lavras síncronas dentro do escopo daquela batida, para a mesma pessoa e dentro da margem de apuração. É uma cobertura mais estreita que a chave por competência da O317. `app/ponto/registro_batida.py:27-51,222-229`

### Commands e crons

| Sítio | Gatilho | Execução | Competência | Mapa? | Coincidência possível? |
|---|---|---|---|---|---|
| `app/chamados/management/commands/materializar_passivo_validado.py:104-113` | Apply do passivo | Ato + callbacks | A/E | Só para a exportada | Sim |
| `app/chamados/management/commands/consumir_eventos_celula.py:26-31` · `app/config/crons.py:429` | Consumidor a cada minuto | Atomic por pedido financeiro | A/E | Baixa durável, sem mapa | Sim |
| `app/ponto/management/commands/gerar_celulas.py:323-349` · `app/config/crons.py:467` | Gerador diário | Pós-commit | A/E | Não | Sim |
| `app/ponto/management/commands/processar_cartorio.py:68` · `app/config/crons.py:671` | Cartório com `--apply` | Lavra de célula e efeito posterior | A/E | Não | Sim |
| `app/ponto/services/vigia_de_hora.py:183` · `app/config/crons.py:402` | Julgamento por vencimento do horário | Idem | A/E | Não | Sim |
| `app/ponto/management/commands/lavrar_he_pendente.py:38` · `app/ponto/services/he_pendente_lavrado.py:167,195-199` · `app/config/crons.py:1691` | Revogação de recusas de HE encontradas na apuração | Síncrona por decisão | A/E | Não | Sim |
| `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78` · `app/ponto/management/commands/curar_residuo_bug115.py:146` | Rejulgamentos corretivos | Lavra e efeito posterior | A/E | Não | Sim |
| `app/ponto/management/commands/recalcular_fechamento.py:130` | Recálculo explícito com apply | Síncrona | A/E | Não | Possível |
| `app/ponto/management/commands/aplicar_janela_he_total.py:145` | Delegação por `call_command` | Síncrona | Conforme competência-alvo | Não | Possível |
| `app/ponto/management/commands/celula_veredito_velho.py:172-177` | Rejulga células e recalcula a frota | Síncrona + callbacks | A/E | Não | **Sim** |
| `app/ponto/management/commands/aplicar_09_corte_b.py:228-233,304-305` | Ensaio/apply nominal | Síncrona | Conforme vetos do command | Não | Possível |
| `app/ponto/management/commands/diff_reclassificar_partido.py:194-197,256-275` | Ensaio e correção de classificação | Síncrona | Conforme vetos do command | Não | Possível |
| `app/folha/management/commands/simular_folha.py:121-123` | Simulação com `--recalcular` | Síncrona | A/E, em banco de ensaio | Não | Possível |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:547` | Captura e execução dos efeitos mensais da unidade | Síncrona no ato | A | Não | Sim |
| `bin/r5_idempotencia_frota.py:117` | Ensaio de idempotência | Síncrona | A/E | Não | Sim |

O command genérico de recálculo está catalogado como operação sob demanda. O gerador e o consumidor possuem agendamento explícito na configuração da cópia. Instalação efetiva dos crons em produção está [nao verificado]. `app/config/crons.py:429,467,1234-1242`

### Chamadas em leitura, ensaios e escritores adjacentes

Estes caminhos também entram no censo, pois a supressão indiscriminada no escritor quebraria seus contratos.

| Sítio | Natureza |
|---|---|
| `app/ponto/services/fechamento.py:2169-2177` | `fechamento_lido`, derivação em memória |
| `app/folha/views.py:181-183` | Alias `_recalc`, leitura para a folha |
| `app/folha/management/commands/simular_folha.py:129-131` | Simulação `--lido` |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125-126` | Leitura do devido |
| `app/escala/folgas.py:776-790` | Foto financeira anterior à correção |
| `app/ponto/services/diff_frota.py:84-87` | DIFF em leitura |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:109-113` | Leitura dos furos seguida de escrita específica por outra porta |
| `app/ponto/management/commands/lavrar_dias_pagos.py:108` | Lavra diária com mensal em memória |
| `app/ponto/management/commands/diff_calculador.py:126,138-143` | Alias `_recalc`, captura da apuração com lavra diária interceptada |
| `app/ponto/management/commands/folga_que_sumiu.py:69-71` · `app/ponto/management/commands/desvio_o68b.py:93-95` · `app/ponto/management/commands/plano_b_no_dinheiro.py:109-112` | Execuções reais revertidas |
| `app/ponto/management/commands/medir_p95_juiz_unico.py:60-65` | Lavra de frota em ensaio revertido |
| `app/scripts/medir_custo_frota_razao.py:58` · `bin/diff_o118_col221.py:16` | Instrumentos de leitura |

`restaurar_fechamento`, `invalidar_fechamento`, `invalidar_previsto`, aprovação e reabertura também escrevem no modelo mensal. São operações com contratos próprios de restauração, invalidação ou estado, distintas da derivação financeira da O317. `app/ponto/services/fechamento.py:1633-1686,1710-1765,2019-2072`

## 2. Como busquei e limites

- Busquei com `rg -n` os três nomes pedidos, os equivalentes `recalcular_fechamento_frota`, `recalcular_na_revisao`, `lavrar_efeito_mensal_no_ato`, e segui os despachos correspondentes com `sed -n`. `app/ponto/services/fechamento.py:569,648,2210,2293,2337`
- **Aliases:** encontrei `_recalc` na folha e no DIFF do calculador, além da reexportação das portas de regeneração pelo command `gerar_celulas`. `app/folha/views.py:181` · `app/ponto/management/commands/diff_calculador.py:126` · `app/ponto/management/commands/gerar_celulas.py:13`
- **`partial`:** há um caso importante, `partial(_emitir_pedido_recalculo, ...)`, guardado para emissão posterior à lavra da REGEN. `app/ponto/portas/celula.py:419-420` · `app/ponto/portas/regen_exportada.py:306-307`
- **`EfeitoMensalDeUmDia`:** o objeto é chamável e invoca o callback capturado. O E4B tem um tratamento especial que executa a lavra diretamente, contornando `_rodar`. `app/ponto/services/efeito_mensal.py:6-12` · `app/ponto/services/fechamento.py:2284-2285` · `app/chamados/services/foto_e4b.py:75-79`
- **Despacho por string:** encontrei `call_command('recalcular_fechamento', ...)`, nomes de commands na configuração de crons e registro da rota da tela. `app/ponto/management/commands/aplicar_janela_he_total.py:145` · `app/config/crons.py:429,467` · `app/ponto/urls.py:31`
- Fiz a busca complementar por escritores de `FechamentoMensal`, `getattr`, `import_module`, `partial`, `on_commit` e entradas do cartório. A arquitetura registra o escritor do modelo em `app/core/portas.py:505`.

**Limite da exaustividade:** os sítios de chamada explícitos dos símbolos centrais estão censados. O fechamento transitivo de todos os possíveis emissores de signals, chamadas dinâmicas construídas em runtime e scripts externos permanece [nao verificado].

A cópia apresenta os nomes e linhas da fatia 1/2. `app/ponto/registro_batida.py:255-277` · `app/ponto/portas/regen_exportada.py:298-307`. O `git rev-parse HEAD` falhou porque a cópia não possui repositório Git disponível. Hash independente [nao verificado].

A revisão foi somente leitura. Algumas janelas se sobrepuseram ao recuperar resultados truncados. Não executei testes, código operacional ou consultas de banco. Execução independente [nao verificado]. [nao verificado]

## 3. Atos que hoje permitem mais de uma lavra

### 3.1. Passivo validado em exportada — ocorrência medida no anexo

Cadeia principal:

```text
reparar
  → _trabalhar_o_par
    → _plantar_o_dia
      → _materializar_uma
        → registrar_batida
          → recalcular_por_evento
    → regenerar_em_exportada
      → recalcular_fechamento_mes
      → publicar lavras_regen
```

`app/chamados/services/passivo_validado.py:431-449,521-554,618-635` · `app/chamados/services/materializacao.py:2201-2207,1702-1704` · `app/ponto/registro_batida.py:228-229,274-277` · `app/ponto/portas/regen_exportada.py:286-305`

Cadeia adicional encontrada:

```text
_materializar_resposta_hora
  → _reconciliar_destino_e_clones
    → transicionar_com_pauta / reconciliar
      → post_save do chamado
        → cartorio.julgar_celula
          → carimbar
            → salvar_e_emitir
              → recalcular_por_evento
                → EfeitoMensalDeUmDia sem mapa
```

`app/chamados/services/materializacao.py:1791,1879,1447-1486` · `app/chamados/signals.py:195-230` · `app/ponto/services/cartorio.py:2212,2482-2485` · `app/ponto/portas/celula.py:1837,1573-1577` · `app/ponto/services/fechamento.py:2284-2285`

O fechamento dos chamados ocorre depois da chamada à porta da batida. A proteção local da batida já saiu de escopo quando esse julgamento acontece. Portanto, existe uma cadeia concreta capaz de produzir o callback extra. A atribuição dessa cadeia aos três pares medidos permanece [nao verificado], conforme a limitação da própria sonda do `laudo_e2.md`.

| Par medido no anexo | Main | Fatia 1/2 | Esperado na 2/2, com insumos iguais |
|---|---:|---:|---:|
| col224 08/2026 | 3 | 2 | 1 |
| col831 08/2026 | 4 | 3 | 1 |
| col865 08/2026 | 4 | 2 | 1 |

Contagens fornecidas no `laudo_e2.md`. Reprodução independente [nao verificado]. O sítio capaz de explicar as sobras é `app/ponto/portas/celula.py:1577`.

### 3.2. Validação de resposta que planta batida

A validação agenda seu próprio mensal antes da materialização. A materialização de hora chama `registrar_batida`, que agenda outro. Com duas marcas novas na mesma competência, podem existir três despachos, além dos relacionados à célula. `app/chamados/services/validacao.py:801-831` · `app/chamados/services/materializacao.py:1702-1704,1989` · `app/ponto/registro_batida.py:276-277`

**Esperado:** uma lavra completa para a competência após todos os fatos do ato. Ocorrência em produção [nao verificado].

### 3.3. Outros atos com multiplicidade possível, demonstrável pelo código

| Ato | Cadeia |
|---|---|
| Passivo aberto | N batidas → N callbacks, pois o mapa nasce somente no ramo exportado. `app/chamados/services/passivo_validado.py:534-540` · `app/ponto/services/fechamento.py:2261-2287` |
| Autorização de HE por período | N decisões → N despachos mensais no ato confirmado. `app/ponto/services/autorizacao_he_periodo.py:277,343` · `app/ponto/portas/he.py:621-649,250` |
| Recusa de HE em lote | N decisões individuais, cada uma com sua transação e despacho. `app/ponto/portas/he.py:177-178,250,283-285` |
| Correção de vigência/âncora | Regeneração do passado e das futuras, inclusive dentro do mesmo save. `app/escala/signals.py:73-83,125-135` |
| Gerador diário | Regeneração de hoje + criação/enriquecimento de células. `app/ponto/management/commands/gerar_celulas.py:323-349` · `app/ponto/portas/celula.py:1493,612-615` |
| Restauração de batida | `anotar` dispara signals da célula e `recalcular_na_revisao` lavra dentro do ato. `app/ponto/registro_batida.py:377-380,417-420` · `app/ponto/signals.py:167-171` |
| Correção de folgas | Edições/regenerações → conclusão financeira síncrona → possíveis julgamentos posteriores. `app/escala/folgas.py:387-418,839-843` · `app/ponto/portas/celula.py:612-627` |
| E4B | N efeitos mensais → N chamadas diretas de `lavrar_efeito_mensal_no_ato`. `app/chamados/services/foto_e4b.py:70-81` |
| Pedidos duráveis | Dois pedidos pendentes para a mesma competência → duas chamadas, uma por evento. `app/chamados/reconciliador.py:1590-1592,1644-1656` |
| Rejulgar frota e recalcular | Cartório de células → escritor de frota → callbacks das células. `app/ponto/management/commands/celula_veredito_velho.py:172-177` |

As contagens efetivas desses cenários em produção estão [nao verificado].

## 4. Ponto único de consulta e publicação

**O dono deve ser `recalcular_fechamento_mes`, na unidade pessoa/competência.** Concentrar a decisão apenas em `recalcular_por_evento` deixaria de fora a REGEN, a revisão, o E4B, o consumidor durável e os chamadores síncronos. `app/ponto/services/fechamento.py:648,2231,2266,2307,2360` · `app/ponto/portas/regen_exportada.py:286` · `app/chamados/reconciliador.py:1651`

### Desenho proposto para a 2/2

1. Reutilizar o mapa do ato, sua chave `(empresa_id, colaborador_id, mes, ano)` e a restauração de contexto existente. Os produtores devem receber a mesma referência, inclusive quando recebem apenas o ID da pessoa. `app/ponto/registro_batida.py:255-277` · `app/ponto/portas/regen_exportada.py:299-305` · `app/ponto/portas/celula.py:1577`

2. Reunir a decisão de reaproveitamento em `fechamento.py`, sob as travas pertinentes e após reler a pessoa, antes da apuração e escrita. O mecanismo existente é `_insumos_da_lavra_conferem`, atualmente usado no callback. `app/ponto/services/fechamento.py:636-645,2253-2267,2314-2333`

3. Reutilizar `lavras_completas` como saída da lavra efetiva. A publicação deve exigir sucesso mensal, diário motor, oráculo e grade completa. A REGEN entrega sua confirmação depois do retrato, usando a mesma decisão central de publicação. `app/ponto/services/fechamento.py:1490-1494,1545-1568` · `app/ponto/portas/regen_exportada.py:286-305`

4. Agrupar as mutações financeiras de um ato antes da lavra definitiva, quando o contrato daquele ato permite. Isso importa nos lotes de HE e no E4B, em que hoje há uma execução por unidade. `app/ponto/portas/he.py:283-285,621-649` · `app/chamados/services/foto_e4b.py:70-81`

### Quando a chave envelhece

A prova atual contém somente janela e feriados. Ela precisa representar os insumos efetivamente lidos pelo escritor. `app/ponto/services/fechamento.py:636-645,1563-1568`

| Mudança posterior à lavra | Consequência |
|---|---|
| Empresa ou janela | Reavaliar a chave e a competência. `app/ponto/services/fechamento.py:2254-2262,2314-2333` |
| Feriados | Invalidar a cobertura existente. `app/ponto/services/fechamento.py:627-645` |
| Batidas, ausência, justificativa, vínculo, ata, DNA ou HE | Invalidar se mudou a entrada financeira consumida. `

[truncado em 20000 de 28210 caracteres]

## 18/12 11:08 · sessao 4cbdd65e86ea · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**c65 construída na cópia autorizada.**

O [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-105123/app/r.md:1) contém os testes separados da cura, os gabaritos D2/D4 e 21 mutantes, incluindo perda do dia julgado, herança indevida, duplicação da pendência, piso, pausa e autorização. [nao verificado]

Todos os mutantes passaram em `git apply --check`. A análise sintática dos 12 arquivos Python passou. [r.md:39](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-105123/app/r.md:39) [nao verificado]

Django não foi executado. RED efetivo, morte dos mutantes, suíte e impacto na frota permanecem [nao verificado]. [nao verificado]

Próximo passo da sessão: RED-CERTO, conferência dos mutantes e opus final.

## 18/12 10:51 · sessao ecf8cbe41a0c · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: corrigir os contraexemplos, rodar RED na base e inteira na candidata | onde: app/ponto/motor_calculo_v2.py:1947

**VERMELHO para o pouso da t11.** A cópia contém as alterações do x_1 nos sítios examinados. O SHA e a identidade integral do diff estão [nao verificado], pois a cópia não contém `.git`. [nao verificado]

O portão exige regressão curada, suíte verde e impacto conferido. CLAUDE.md:162-174. [nao verificado]

Para as referências abaixo:

- **M** = `app/ponto/motor_calculo_v2.py`
- **J** = `app/ponto/janela_he.py`
- **T** = `app/ponto/tests/test_he_jornada_longa_pendente.py`

## 1. Escopo dos dois avais

Os dois sítios de agregação do Comercial foram alcançados pelo ! complementar. A publicação do saldo é consequência direta da obrigação de torná-lo pendente. M:3644-3652, M:3728-3763, J:382-410.

A extrapolação funcional do aval original está nestas linhas:

| Linha | Extrapolação |
|---|---|
| M:1719-1724 | Troca de vigência também para pares de duração ordinária. |
| M:1840 | Troca da autorização consumida igualmente pelo clipador de entrada. |
| M:1944-1947 | Deslocamento do marco de qualquer par L-084, independentemente da duração da jornada. |
| M:1963-1966 | Preservação e publicação pelo simples fato de ser L-084, mesmo sem jornada longa. |
| M:3072 | Propagação do dia pago para Plantão e Intermitente por herança ou reutilização do método. M:3893-3896, M:3930-3939. |

**Partido e PartidoNoturno:** equivalência aritmética com a base no caminho examinado. Continuam pedindo quatro valores. `com_cauda` fica falso, e L-084 devolve as pontas reais. O acumulador novo pertence ao Comercial. A classe PartidoNoturno herda o Partido diretamente. M:1937-1941, M:1986-1987, M:3216-3217, M:3644-3763, M:3921-3928.

Há mudança interna de consultas em dias L-084 que anteriormente retornavam antes de carregar decisões e extra declarada. M:1764-1765, M:1821-1841.

Equivalência monetária integral dessas classes [nao verificado].

## 2. Saldo do Comercial

### O que fecha na leitura estática

| Figura | Resultado esperado | Referência |
|---|---|---|
| Dois turnos de 480 min | Base 480, paga 0, pendência 480 | T:210-220 |
| Segundo turno usa saldo | Base 480, paga 0, pendência 300 | T:222-230 |
| Suprimido de 60 min | Base 540, paga 0, pendência 330 | T:232-240 |
| Autorização do dia pago | Base ordinária 480, paga 480 | T:242-248 |
| Vários períodos do primeiro turno conhecido | Preserva HE diária de 30 min | T:250-258 |
| Saída desligada | Preserva pagamento da base | T:138-148 |

A ordem de produção é cronológica, pois os períodos são ordenados pela entrada antes do laço mensal. M:770, M:2678, M:2796.

Com três ou mais turnos conhecidos, os posteriores consomem sucessivamente o saldo. O recorte percorre as pausas carimbadas que o motor descontou e grava conjuntamente minutos e instante. M:3740-3762.

A recusa segue o mesmo cálculo da ausência de autorização. A vigência controla a entrada no ramo. A dobra de feriado sai antes do recorte agregado. O banco lê a soma admitida e o DSR lê as rubricas recalculadas. M:1544-1566, M:3672-3694, M:3731-3735, M:3796-3811, M:3843-3856.

### Bloqueio 1 — Entrada sem turno identificado permite HE crua

O `None` serve simultaneamente como ausência de identidade e como primeiro turno ainda indefinido. M:3736-3745.

Contraexemplo aritmético com limite de 480 minutos:

| Período | Identidade no mapa | Base admitida |
|---|---|---:|
| Primeiro | `None` | 480 |
| Segundo | T2 | 480 |
| **Total** | | **960** |

T2 passa a ser considerado primeiro turno. O resultado paga 480 minutos que deveriam consumir saldo zero. M:3740-3763, M:3770-3779.

**Porta de produção alcançável.** O mapa usa o tipo gravado das batidas, enquanto a autoridade da ata pode fornecer uma entrada cujo tipo gravado era `S`. A substituição dos períodos pela ata ocorre depois da construção do mapa. M:987-997, M:650-668, M:730-735, M:2617-2625.

Reprodução executada [nao verificado].

### Bloqueio 2 — HE remanescente atribuída a período com base zero

O saldo pode zerar integralmente a base do último período, mas a HE legítima remanescente do primeiro continua sendo atribuída a `ultimo`. M:3671, M:3756-3779.

Contraexemplo calculado pelas regras do código:

- Comercial 14h–23h, pausa 18h–19h, extra declarada de 30 min.
- Primeiro turno 14h–23h30, base 510 min.
- Segundo turno 04h–05h30 do dia seguinte, herdado pelo intervalo de 4h30.
- A base do segundo fica zero. Os 30 minutos pagos pertencem ao primeiro, mas são atribuídos ao segundo.

J:85-104, M:2685-2707, M:3744-3779.

O split noturno recebe o instante da base vazia do segundo período e perde os 30 minutos de HE noturna do primeiro. O oráculo também recebe a ponta com HE positiva e base vazia. M:399-429, M:1127-1147, `app/ponto/calculador/alimentacao.py:121-124`.

**Porta de produção**, pelo Comercial mensal. Reprodução executada [nao verificado].

## 3. L-084 com saída ativa

### Bloqueio 3 — Marco deslocado inventa pendência em jornada ordinária

A preservação das pontas reais continua funcionando. A dispensa de pontualidade também conserva seu juiz anterior. M:1880-1881, M:1967-1968, M:2262-2275.

Entretanto, o deslocamento do marco ocorre antes de qualquer exigência de jornada longa. M:1944-1947, M:1956-1964.

Contraexemplo sintético:

| Dado | Valor |
|---|---:|
| Cadastro | 07h–19h |
| Jornada líquida prevista | 660 min |
| Entrada real | 02h |
| Saída real | 15h |
| Pausa batida | 12h30–14h30 |
| Trabalhado líquido | 660 min |
| Marco deslocado pela t11 | 14h |
| Base líquida da HE na t11 | 630 min |
| Minutos publicados pelo relato | 60 min | [nao verificado]

As duas pontas distam mais de três horas dos marcos. O par dura 13 horas, abaixo do teto de 16 horas. Na base, a L-084 deixa os 660 minutos trabalhados integralmente admitidos, sem HE. Na t11, 30 minutos líquidos são excluídos da base e o relato acusa 60 minutos brutos. M:2204-2220, M:1944-1966, M:3074-3109, `app/ponto/turnos.py:73-90`, x_1_delta_t11.patch.

**Porta de produção**, pelo cálculo do período com pausa reconhecida pela autoridade. A reprodução integral com o pareador [nao verificado].

A pausa pré-assinalada contratual também fica sem resposta adequada. O marco deslocado usa a duração bruta das bordas, e a base somente desconta as janelas de intervalo recebidas. O juiz fornece minutos cadastrados mesmo sem batidas completas, mas o adaptador exige os instantes reais para alimentar as pausas. M:1947, M:737-769, M:3087-3100, `app/ponto/juiz_batida.py:397-440`.

**Fila 1:** INTERVALO-PRE-ASSINALADO-CONTRATO, conforme x_3 item 2. A regressão do marco deslocado pertence à t11 e continua bloqueando esta obra.

## 4. Dia pago e leitores

### Bloqueio 4 — Duas datas continuam decidindo e publicando pendências

A autorização principal e a vigência passaram a usar `dia_pago`, assim como o relato de saída. A acusação de entrada ainda usa o dia geométrico. M:1719-1724, M:1840, M:1900-1902, M:1965-1966.

Além disso, `Motor12x36ComEscala` consulta novamente `_entrada_efetiva` sem transmitir `dia_jornada`. Uma entrada pode ser autorizada pelo dia pago na primeira consulta e recusada pelo dia geométrico na segunda. M:3908-3918.

O espelho calcula a pendência geométrica usando a grade e a extra declarada da data exibida. A publicação pelo relato utiliza o dia pago. Isso permite que a mesma cauda apareça em datas diferentes ou que o dia pago perca a parcela geométrica. J:298-318, `app/ponto/services/espelho.py:740-762`.

**Porta de produção.** A fábrica instancia `Motor12x36ComEscala` para a escala 12x36 com início declarado. M:4012-4013. Reprodução executada [nao verificado].

| Leitor | Veredicto |
|---|---|
| Espelho | Pode divergir da data e da quantidade julgadas pelo motor. `espelho.py:740-762` |
| Cadastro x Realidade | Lê a data publicada e deduplica o item integral. Pode atribuir ao vínculo do dia pago um marco originário de outro dia. `cxr_na_lista.py:79-108` | [nao verificado]
| Retrato lavrado | Soma todas as pontas recebidas do espelho. `he_pendente_lavrado.py:71,99-115` |
| Gestão de HE | Lê o retrato e a decisão pela data da linha. `gestao_he.py:299-314,426` |
| Export | Recebe a quantidade do espelho. Deduplica a retenção por colaborador e dia, mas herda eventual duplicação ou omissão dos minutos. `app/folha/porta_export.py:190-243,556` |

Os caminhos do retrato e da gestão estão em `app/ponto/services/`.

## 5. C2 e publicação das parcelas

### Bloqueio 5 — A base é recortada mesmo quando a pendência não chega ao leitor

Para o C2, a conta do motor fecha em 580 trabalhados, 480 de base, zero pagos e 100 de cauda. O relato é emitido mesmo abaixo do teto de 180 minutos. T:168-175, M:1963-1968.

| Estado da grade | Publicação |
|---|---:|
| Célula `missing`, marco 23h50 | 100 uma vez |
| Célula atribuída com `delta=100` | 100 pela grade |
| Ponta correspondente já marcada | Zero adicional pelo relato |
| Nenhuma célula (`[]`) | **Zero** |
| Outra ponta `depois` já marcada | Pode suprimir a parcela de 100 |

J:298-318, J:355-410.

A célula atribuída é uma figura efetivamente produzível. O alinhamento por papel pode atribuir a saída ao último marco mesmo fora do raio de 90 minutos. `app/escala/utils.py:581-582,643-659`.

A grade vazia também tem produtor na porta do espelho. `app/ponto/services/espelho.py:695-712`.

Existe ainda perda potencial em três turnos com duas caudas geométricas distintas no mesmo dia pago. O saldo agregado tem identidade por período, enquanto a publicação geométrica mantém apenas uma ponta por sentido. J:382-409.

**Porta de produção.** Reprodução executada e incidência em colaboradores reais [nao verificado].

É uma regressão relevante na conservação dos minutos. A identidade de base admitida + HE paga + pendência deve fechar com o trabalhado líquido preservado. O teste verifica essa propriedade nas fixtures, mas o leitor pode devolver uma quantidade diferente. T:199-208. [nao verificado]

## 6. RED, mutantes e PRONTO

### Bloqueio 6 — O portão de prova permanece aberto

O x_9 informa candidata `rc=1`, 1.009 testes, erros de compatibilidade das simulações antigas e um módulo ausente. A ausência de `l084` nesses dicionários está confirmada na cópia. M:1880, `app/ponto/tests/test_ramo2b_c2h_saida.py:83-88,240-245`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:446-456`.

**Reprodução somente em memória** para os `KeyError` apresentados. O produtor normal da janela fornece a chave. M:1835-1841.

A correção anunciada para a t12 e o RED efetivamente executado sem a cura estão [nao verificado].

Os casos novos têm asserções numéricas capazes de distinguir vários erros da regra, mas usam respostas do pareador, pausas e células fabricadas. T:45-71, T:84-100. O x_9 não demonstra a morte na base.

### Ramos sem mutante específico entre os 23 apresentados

| Lacuna | Onde |
|---|---|
| Primeiro período sem identidade e período posterior sem identidade | M:3740-3743 |
| Ordem dos turnos e terceiro turno | M:3738-3761 |
| Vários períodos do segundo turno | M:3743-3761 |
| HE remanescente atribuída ao último período de base zero | M:3756, M:3770 |
| L-084 sem jornada longa com pausa atravessando o marco deslocado | M:1944-1947 |
| Relato bruto discrepante da cauda líquida | M:1965-1966, M:3087-3109 |
| Recusa explícita e vigência do saldo mensal | M:3731-3735 |
| Segunda leitura da autorização no 12x36ComEscala | M:3913-3914 |
| C2 com grade vazia ou outra ponta do mesmo sentido | J:384-392 |
| Propagação de data a Plantão e Intermitente | M:3072, M:3895-3896, M:3930-3939 |
| Feriado mensal Comercial e reflexo no DSR | M:3672-3694, M:3843-3856 |

Os 23 mutantes antigos da t9 e a execução efetiva dos 46 mutantes estão [nao verificado].

O impacto fornecido é de quatro colaboradores no x_4 item 3 e um colaborador no x_3 item 1. Impacto consolidado da t11, sobreposição entre esses universos, competências exportadas e publicação efetiva das pendências [nao verificado].

## 7. Rótulos, comentários e docstrings

- M:1850-1858 — afirma que `cadastrado` é o marco cru. O saldo publica `fim_base`, um instante calculado. M:3757-3759.
- M:2211-2215 — ainda afirma que a L-084 retira o dia da janela. A t11 mantém o julgamento da HE com saída ativa. M:1764-1765.
- M:2574 — descreve o contador como dias retirados da janela. Agora também contém dias sujeitos à classificação de saída. M:1755-1765.
- J:151, J:168-178 — a assinatura admite quatro valores, mas a descrição principal continua apresentando o retorno de três como contrato geral.
- J:321 — o texto sobre célula inexistente induz erro. A ausência completa de célula impede a tradução geométrica. J:387-389.
- `app/ponto/services/cxr_na_lista.py:134` — o rótulo de real distante do cadastrado também passou a abranger o saldo contra uma base calculada.

Esses textos devem acompanhar a correção dos bloqueios correspondentes. CLAUDE.md:29-30, CLAUDE.md:169.

**Parecer final:** manter a t11 fora do pouso. Há contraexemplos envolvendo dinheiro, conservação dos minutos e publicação na data remunerada, além do PRONTO pendente. CLAUDE.md:162-174. [nao verificado]

## 18/12 10:49 · sessao b895780e39be · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: medir a frota e fechar os REDs da c65 sobre a t11 | onde: app/ponto/motor_calculo_v2.py:745

## 1. D9 — produtores nas portas de produção

### Bloqueio 1 — a herança desfaz o dia publicado pela ata [nao verificado]

**Fato lido**

O caminho de produção existe.

- Entrada pelo cartório unitário, pelo processamento em lote e pelos sinais de ponto. `app/ponto/services/cartorio.py:2397,2477-2484`, `app/ponto/management/commands/processar_cartorio.py:61-69`, `app/ponto/signals.py:98-114`.
- O cartório monta a grade, produz a ata e a entrega ao escritor existente. `app/ponto/services/cartorio.py:1352-1370,1606-1610,2183,2212`.
- A grade padrão processa os dias em ordem cronológica reversa. O envelope de 90 minutos pertence ao turno inteiro. `app/escala/utils.py:1534-1540,666-705`.
- A c64 publica o dia da entrada reconhecida pela ata e depois permite que a herança altere esse dia. `app/ponto/motor_calculo_v2.py:745-755,2816-2847`.

**Dedução pela porta real**

Uma variante do contraexemplo de x_1 evita o empate entre marcos das 01h00. Use intervalo por duração, deixando somente as duas bordas na grade.

| Dia | Cadastro | Registro |
|---|---|---|
| D−1 | 19h–07h | 19h E, 01h10 S |
| D | 03h–08h | 02h S, 07h S |

A grade de D consome as últimas duas batidas. A batida de 01h10 fica fora do envelope de D, que começa às 01h30, e pode ocupar a saída de D−1. As duas atas passam a guarda L-084. O vão posterior de 50 minutos permite a herança que desfaz D. `app/escala/utils.py:617-705,1788-1851`, `app/ponto/turnos.py:1710-1715`, `app/ponto/motor_calculo_v2.py:2816-2847`.

**Veredito: bloqueia.** Há caminho estático pela grade de produção. Execução do contraexemplo e incidência na frota [nao verificado]. `CLAUDE.md:163-170`.

### Bloqueio 2 — a segunda ata toma a entrada aceita

**Fato lido**

- A grade padrão compartilha `consumed` dentro da montagem. `app/escala/utils.py:1534-1540`.
- A grade legacy continua acessível por configuração e monta segmentos de vínculo com envelopes sobrepostos e consumo independente. `app/config/settings/base.py:166`, `app/escala/utils.py:1096-1119,2245-2252`.
- A guarda L-084 pode impedir a emissão dos papéis antes da recusa por reivindicação duplicada. `app/ponto/turnos.py:1710-1715,1813-1820`.
- O leitor direto da ata pode aceitar esse período e alterar a chave já publicada. `app/ponto/juiz_batida.py:398-400`, `app/ponto/motor_calculo_v2.py:693-755`.

**Dedução pela porta configurável**

Considere dois vínculos contíguos, ambas as batidas gravadas S e somente duas bordas cadastradas por turno.

| Ata | Cadastro | Batidas reivindicadas | Distâncias |
|---|---|---|---|
| D−1 | 23h–10h | 04h, 08h de D | 300, 120 min |
| D | 00h–12h | 04h, 08h de D | 240, 240 min |

Os segmentos independentes podem produzir as duas atas. A reconstrução das luzes identifica os mesmos instantes reais. A primeira emite papéis. A segunda cai na L-084 antes da guarda de colisão, mas pode passar pelas guardas do período direto. `app/escala/utils.py:1096-1119`, `app/ponto/juiz_batida.py:89-105`, `app/ponto/turnos.py:1710-1715`, `app/ponto/motor_calculo_v2.py:730-755`.

**Veredito: bloqueia.** Existe produtor configurável. A configuração efetiva em produção e a execução da figura estão [nao verificado]. Tampouco está demonstrada a exclusão de colisões entre atas lavradas em rodadas distintas pela porta unitária. `CLAUDE.md:163-170`.

## 2. Cura mínima do D9

| Figura | Cura na origem |
|---|---|
| Herança desfaz a ata | Transportar o dia do par integralmente aceito pelo mapa existente. A herança só decide o pertencimento quando a ata não resolveu aquele par. `app/ponto/motor_calculo_v2.py:745-755,2804-2847`. |
| Segunda ata toma a primeira | Fazer a exclusividade da reivindicação incidir no aceite integral da ata, antes da decisão de emitir papéis pela L-084. Reutilizar `atas_recusadas` e as guardas de aceite existentes. `app/ponto/turnos.py:1710-1715,1813-1820`, `app/ponto/juiz_batida.py:398-400`, `app/ponto/motor_calculo_v2.py:693-737`. |

**DECIDIDO PELA LEI L-002, L-007, L-020, L-085 e L-087:** a ata integralmente aceita responde pelo par reconhecido, com os instantes reais da batida. A precedência da primeira reivindicação já existe no juiz. O mesmo aceite precisa alcançar os consumidores. `app/docs/LEIS.md:60,65,71,119,121`, `app/ponto/turnos.py:1813-1820`.

A cura tem duas guardas importantes.

- Uma ata que passa pelo aceite integral pode continuar válida quando a emissão dos papéis se cala. Vincular o aceite à existência do papel quebraria novamente o mapa vazio. `app/ponto/motor_calculo_v2.py:693-755`, `app/ponto/tests/test_intervalo_pre_assinalado.py:982-1005`.
- A herança legítima da t11 continua valendo para os pares sem atribuição definitiva pela ata. Usar `origem_julgada` indistintamente bloquearia também a herança geométrica autorizada. `app/ponto/motor_calculo_v2.py:2816-2847`, `x_3_delta_t11.patch`, teste `test_D_comercial_mensal_linha_herdada_sem_he`.

### Retirar D9 cumpre o PRONTO?

**Não.** Deixa pelo menos estes casos abertos, ambos com preparação pela grade e pelo cartório reais.

| Caso | Resposta exigida |
|---|---|
| Entrada S reconhecida em D, geometria na véspera | Um período, 360 brutos, 300 trabalhados, 60 descontados, I=0, HE=0, lavra em D com 5 horas. `app/ponto/tests/test_intervalo_pre_assinalado.py:938-980`. |
| Entrada S reconhecida com mapa vazio | Um período, 480 trabalhados, 60 descontados, I=0, mapa e jornada em D. `app/ponto/tests/test_intervalo_pre_assinalado.py:982-1005`. |

Esses casos pertencem à INTERVALO porque o cadastro da pausa depende do dia julgado. Retirar a publicação pode deixar a pausa sem origem, contrariando o aval COMBOIO-PELA-REGRA e a bateria obrigatória. `app/ponto/motor_calculo_v2.py:2804-2809`, `app/docs/PROMPTS.md:3700`, `app/docs/LEIS.md:159`.

## 3. Col1023 — composição com a t11

**Fato fornecido:** x_2 registra 39,8769 e 39,9003 minutos de HE50 na c64. Na main, HE50 zero nas duas datas. Configuração efetiva da janela, decisões administrativas e gravado de produção [nao verificado]. `x_2_pendencia_c64.md`, itens 1 e 4.

### A t11 ainda deixa o caso aberto

A t11 mantém a janela ativa no dia L-084, preserva as pontas reais, desloca o marco pela duração bruta cadastrada e publica a sobra antes de conhecer o desconto da pausa. `x_3_delta_t11.patch`, hunk `@@ -1932,37 +1934,53`.

Para col1023, o marco deslocado por 500 minutos alcança praticamente toda a presença. A pausa parcial descontada pela c64 deixa aproximadamente 479,9 minutos líquidos dentro dessa base. A HE reaparece na soma diária do Comercial. `app/ponto/motor_calculo_v2.py:2167-2181,3618-3623,3747-3786`.

### Cura e endereços na t11

Os endereços da t11 abaixo foram reconstruídos pelos hunks fornecidos. A árvore t11 independente está [nao verificado].

| Sítio | Intervenção |
|---|---|
| `motor_calculo_v2.py:1935-1941` | Preservar as guardas de autorização, saída ativa, L-084 e feriado. |
| `motor_calculo_v2.py:1943-1955` | Concluir o marco da L-084 depois de adquirir a medida da pausa parcial. |
| `motor_calculo_v2.py:1963-1969` | Publicar o excedente líquido no relato existente. |
| `motor_calculo_v2.py:1971-1987` | Transportar o julgamento já realizado e o dia pago pela preparação do par. |
| `motor_calculo_v2.py:1994-2011` | Gravar base e instante pela porta existente. |
| `motor_calculo_v2.py:3747-3755` | Reaproveitar a caminhada pelos intervalos já apurados. |
| `janela_he.py:379-411` | Traduzir o excedente já julgado para pendência, inclusive quando há ponta geométrica correspondente. |

Referência dos sítios t11: `x_3_delta_t11.patch`, hunks `+1934,53`, `+3725,42` e `+379,33`. A preparação da pausa que entra da c64 está em `app/ponto/motor_calculo_v2.py:2122,2138-2223`.

**Dedução:** no ramo L-084 com pausa fixa pré-assinalada parcialmente alcançada, usar:

```text
W = presença efetiva − desconto da pausa alcançada
N = jornada líquida cadastrada
F = minutos_fora_da_extra(W − N, extra_depois)
```

Aplicar o piso existente a F. Quando houver excedente pendente, a base fica `W − F`, e seu instante é obtido percorrendo os intervalos já apurados. Entregar essa mesma medida ao escritor da base e ao relato. `app/ponto/janela_he.py:70-105`, `app/ponto/motor_calculo_v2.py:1965-1983,2167-2181`, `x_3_delta_t11.patch`, hunk `+3725,42`.

| Data | Trabalhado | Base HE | HE50 paga | Pendente publicado | [nao verificado]
|---|---:|---:|---:|---:|
| 06/11 | 479,8769 | 440 | 0 | 40 |
| 12/11 | 479,9003 | 440 | 0 | 40 |

Gabarito deduzido do `x_2_pendencia_c64.md`, item 2, e do aval `x_4_aval_0900.txt:3`, com saída ativa, sem autorização, sem extra declarada e excedente acima do piso.

A testemunha deve usar a medida líquida da ponta correspondente. A parcela do segundo turno introduzida pela t11 é aditiva. A correção de uma mesma ponta substitui a medida geométrica correspondente, inclusive quando o resultado líquido for zero. `app/ponto/janela_he.py:286-310`, `app/ponto/services/espelho.py:746-762`, `x_3_delta_t11.patch`, hunk `+379,33`.

### Cabe no aval sem novo `!`?

**Sim, para a consequência estrita da pausa parcial.** O item 2 manda descontar somente o pedaço alcançado e submeter o excedente à L-097. A reforma geral do classificador L-084 continuaria exigindo ampliação do aval. `x_4_aval_0900.txt:3`, `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:689`, `CLAUDE.md:189-192`.

Há uma divergência no próprio dado fornecido. X_2 descreve marcos cadastrados 14h40–23h00. X_4 menciona escala até 18h20. Qual desses horários é o `hf` efetivo do DNA de col1023 está [nao verificado]. A sonda precisa distinguir pausa parcialmente alcançada pela presença de pausa cadastrada que ultrapassa o fim da escala.

### Outro caso que muda por tabela

O caso t11 `test_D2_saldo_inclui_suprimido_do_limite_unico` muda pela apuração diária da pausa da INTERVALO.

| Medida | t11 | Gabarito deduzido c65 |
|---|---:|---:|
| Trabalhado | 870 | 870 |
| Intra indenizada | 60 | 0 |
| Base do segundo turno | 150 | 90 |
| Base diária | 540 | 480 |
| HE paga | 0 | 0 |
| Pendente | 330 | 390 |

A pausa batida de 60 do segundo par satisfaz o devido diário único. Dedução pela L-031 e pela apuração agrupada da c64. `app/docs/LEIS.md:79-82`, `app/ponto/motor_calculo_v2.py:2149-2197`, `x_3_delta_t11.patch`, teste D2.

Há também um controle a revisar na fixture t11 D4. O vão de 30 minutos foi montado sem carimbo de pausa reconhecida. Com esse insumo, a c64 pode descontar 30 minutos alcançados da janela cadastrada, chegando a 480 trabalhados e HE zero. Se o vão for reconhecido como pausa batida, o gabarito passa a 510 trabalhados, I=30 e HE=0. Dedução estática. `app/ponto/turnos.py:485-530,781-825`, `app/ponto/motor_calculo_v2.py:2149-2186`, `app/docs/LEIS.md:80`.

## 4. Conflitos x_5 × x_3

### Sobreposição textual

| Base comum | x_3, t11 | x_5, c64 | Precedência |
|---|---|---|---|
| Motor12x36, linhas 3050–3057 | Hunk `-3051,+3069`, passa `dia_jornada` | Hunk `-3050,+3249`, substitui a leitura e o cálculo da pausa | Apuração diária da c64, transportando `dia_jornada` da t11. L-031, L-032 e L-097. `app/docs/LEIS.md:79-82,117`. |
| MotorComercial, linhas 3506–3513 | Hunk `-3507,+3525`, mesma passagem | Hunk `-3506,+3615`, mesma substituição | Idem, incluindo a preparação da janela antes do cálculo. `app/ponto/motor_calculo_v2.py:2122,2904,3618-3623`. |

### Conflitos semânticos da composição

- A passagem de `dia_jornada` deve alcançar `_janela_para_intervalo`, inclusive cálculo avulso, laço mensal e crédito R3. `app/ponto/motor_calculo_v2.py:2122,2203,2904,2959`, `x_3_delta_t11.patch`, hunk `+1971`.
- Prevalece o saldo único do Comercial da t11, alimentado pela base líquida da c64. A caminhada do marco precisa considerar também a duração sem posição já apurada. `x_4_aval_0900.txt:2`, `x_3_delta_t11.patch`, hunk `+3725,42`, `app/ponto/motor_calculo_v2.py:2174-2180,2211-2213`.
- A identidade de turno no hunk `+3639,15` da t11 precisa acolher entradas S reconhecidas pela ata. A L-087 dá precedência ao papel reconhecido. `app/docs/LEIS.md:121`, `app/ponto/motor_calculo_v2.py:583-590,748-755`.

## 5. Sonda de leitura

Proposta para `bin/sombra.sh --rodar sonda_d9.py`, apontando `SOMBRA_ARVORE` para o `app` da c64. O wrapper executa scripts de `logs/sombra` no schema indicado pelo próprio instrumento. `bin/sombra.sh:613-628`.

A sonda usa a porta real de fechamento em memória, inclusive para competências guardadas, observando as linhas de aceite, herança e apuração por rastreamento Python. Cada figura conta pessoas distintas e pares pessoa-dia distintos. O dia de D9 é o da ata afetada. `app/ponto/services/fechamento.py:627-655,505-566`, `app/ponto/motor_calculo_v2.py:737,1743,2192,2848,3780`.

Inclui ainda o censo cadastral independente solicitado no aval. A relação nominal dos 45 colaboradores não consta do dado fornecido [nao verificado].

```python sonda_d9.py
import json
import sys
import logging
import io

from pathlib import Path
from datetime import timedelta
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.db import connection, transaction
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
)
from ponto import motor_calculo_v2 as mc
from ponto.models import DecisaoHE
from ponto.janelas import janela_fechamento
from ponto.janela_he import dentro_da_janela, marco_de_saida
from ponto.juiz_batida import cadastro_intervalo_do_dia, _time
from ponto.services.fechamento import (
    universo_da_competencia, recalcular_fechamento_mes,
)

FIGURAS = (
    "d9_1", "d9_1_amplo", "d9_2",
    "col1023", "col1023_familia",
    "cadastro_pausa_alem_escala", "cadastro_indisponivel",
)


def emit(**obj):
    print("JSONDUMP " + json.dumps(
        obj, default=str, ensure_ascii=False
    ), flush=True)


def contagens(hits):
    return {
        k: {
            "pessoas": len({cid for cid, d in hits[k]}),
            "dias": len(hits[k]),
        }
        for k in FIGURAS
    }


def erro_seguro(exc):
    causas = []
    while exc is not None:
        locais = []
        tb = exc.__traceback__
        while tb is not None:
            locais.append((
                Path(tb.tb_frame.f_code.co_filename).name,
                tb.tb_lineno,
            ))
            tb = tb.tb_next
        causas.append({
            "classe": type(exc).__name__,
            "locais": locais,
        })
        exc = exc.__cause__
    return causas


def censo_cadastro(cid, ini, fim, hit):
    # escala/alimentacao.py:54-79,165-182,240-306
    cels = celulas_do_periodo([cid], ini, fim)
    ecs = escalas_do_periodo(
        cid, ini, fim,
        mais={
            c.escala_geradora_id for c in cels.values()
            if c.escala_geradora_id
        },
    )

    d = ini
    while d <= fim:
        cel = cels.get((cid, d))
        ec = vinculo_do_dia(
            cid, d, ecs, celulas=cels,
            para_dna=bool(cel and cel.escala_geradora_id),
        )
        trabalha = (
            cel.trabalha if cel is not None
            else ec is not None
            and ec.eh_dia_trabalho(d, celulas=cels)
        )

        if trabalha:
            te = getattr(ec, "tipo_escala", None)
            _, fonte, pausas, _ = cadastro_intervalo_do_dia(
                te, d, celula=cel, vinculo=ec,
                posicionar=True, exigir_tipo=False,
            )
            if fonte in (
                "sem cadastro", "tipo do DNA indisponivel"
            ):
                hit("cadastro_indisponivel", d)

            if pausas:
                if cel is not None:
                    marcos = (cel.dna or {}).get("marcos") or {}
                    hi = _time(marcos.get("hi"))
                    hf = _time(marcos.get("hf"))
                else:
                    hi, hf, *_ = te.marcos_do_dia(d)

                marco = marco_de_saida(
                    mc.localizar(pausas[-1][1]),
                    hi, hf, mc.localizar(pausas[0][0]), d,
                )
                if marco is None:
                    hit("cadastro_indisponivel", d)
                elif any(
                    mc.localizar(z) > marco for _, z in pausas
                ):
                    hit("cadastro_pausa_alem_escala", d)
        d += timedelta(days=1)


def scan(cid, ini, fim, mes):
    hits = defaultdict(set)
    aceitas = defaultdict(dict)
    deslocadas = {}
    parciais = {}
    candidatas = []
    eventos = set()
    motores = set()

    def hit(k, d):
        if d is not None and ini <= d <= fim:
            hits[k].add((cid, d))

    def trace(f, ev, arg):
        x = f.f_locals
        n = f.f_lineno
        nome = f.f_code.co_name

        if ev == "exception":
            eventos.add((
                Path(f.f_code.co_filename).name,
                n, arg[0].__name__,
            ))

        if ev != "line":
            return trace

        if not f.f_code.co_filename.endswith(
            "/motor_calculo_v2.py"
        ):
            return trace

        # Aceite integral, depois de todas as guardas.
        # motor_calculo_v2.py:693-755
        if n == 737 and nome == "_periodos_pelo_marco":
            m, d, e, s = (
                x["motor"], x["dia"], x["ent"], x["sai"]
            )
            mapa = getattr(m, "_dia_juiz_para_marco", None)
            if mapa is None:
                return trace

            b = x["por_minuto"][
                e.replace(second=0, microsecond=0)
            ]
            nao_e = (
                (getattr(b, "tipo", "") or "").upper()[:1] != "E"
            )
            anteriores = aceitas[m]

            for (a, z), (dia_anterior, _) in anteriores.items():
                if (
                    nao_e and a == e
                    and dia_anterior != d
                    and mapa.get(e) == dia_anterior
                    and (a, z) in x["periodos"]
                ):
                    hit("d9_2", d)

            anteriores[(e, s)] = (d, nao_e)

        # Dia final depois da herança.
        # motor_calculo_v2.py:2804-2855
        elif n == 2848 and nome == "calcular_mes":
            m, par = x["self"], x["_par"]
            atual = aceitas[m].get(par)

            if (
                atual and atual[1]
                and atual[0] != x["data_jornada"]
                and x["_prev_fim"] is not None
            ):
                gap = (
                    par[0] - x["_prev_fim"]
                ).total_seconds() / 3600

                if (
                    0 <= gap <= 6
                    and x["data_jornada"] == x["_prev_dj"]
                ):
                    hit("d9_1_amplo", atual[0])
                    anterior = aceitas[m].get(x["_prev_par"])
                    if anterior and anterior[0] != atual[0]:
                        hit("d9_1", atual[0])

        # L-084 pelas próprias pontas, com saída ativa.
        # motor_calculo_v2.py:1734-1747
        elif n == 1743 and nome == "_janela_do_dia":
            if x["_emp"].janela_he_saida_ativa:
                deslocadas[
                    (x["self"], x["entrada"], x["saida"])
                ] = x["dia"]

        # Medida de pausa efetivamente decidida pela c64.
        # motor_calculo_v2.py:2138-2196
        elif n == 2192 and nome == "_intervalos_da_jornada":
            if (
                x["fonte"] == "janela declarada"
                and not x["tem_batida"]
                and not x["indenizavel"]
            ):
                janelas = [
                    (mc.localizar(a), mc.localizar(z))
                    for a, z in x["janelas"]
                ]

                for (a, z, j, _), med in zip(
                    x["pares"], x["medidas"]
                ):
                    key = (
                        x["self"], mc.localizar(a),
                        mc.localizar(z),
                    )
                    if (
                        key in deslocadas
                    

[truncado em 20000 de 33851 caracteres]

## 18/12 10:48 · sessao 6a479edc503f · MOTOR-LE-O-TURNO · construtor · origem=Code

**t12 entregue.**

- Corrigidas as três simulações para reproduzir as 13 chaves do retorno real, incluindo `l084=False` e `dia_pago` igual ao dia. (`app/ponto/tests/test_ramo2b_c2h_saida.py:83,241`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:448`)
- AST conferida. Todas as asserções, valores esperados e casos foram preservados. (`app/r.md:32-34`)
- Mutantes previstos: retirar `l084` provoca `KeyError` na linha 1880 do motor. Retirar `dia_pago` provoca `KeyError` na linha 1939. Os testes existentes cobrem ambos os caminhos. (`app/r.md:25-28`)

Relato completo em [r.md](/home/ronald/wt-codex-motor-le-o-turno-104529/app/r.md:1).

Suite, RED e morte dos mutantes [nao verificado]. Certificação a cargo do Code e opus. [nao verificado]

## 18/12 10:44 · sessao a4a626113d41 · - · - · origem=Ronald (tmux)

Sonda entregue ao agente principal, com a porta de cálculo em leitura, transação com rollback, rastreamento das duas aceitações D9 e da herança efetiva, classificação da família col1023 e censo cadastral independente. `app/ponto/services/fechamento.py:627-655`, `app/ponto/motor_calculo_v2.py:737-755,2804-2855,1734-1747,2138-2196,3773-3786`, `app/ponto/juiz_batida.py:176-241`.

Execução, incidência na frota e identificação do conjunto original dos 45 colaboradores [nao verificado].

## 18/12 10:44 · sessao 733e305198d2 · - · - · origem=Ronald (tmux)

**Item 3 — bloqueia, pela composição da c64 com a t11.**

- A t11 desloca o marco da L-084 pela duração bruta e publica a sobra antes da apuração da pausa. O resultado descrito no x_2 continua possível. `x_3_delta_t11.patch`, hunk `+1934,53`, especialmente linhas t11 1943–1969.
- A c65 deve concluir a classificação depois de recortar a pausa já apurada pela c64, restrita à pausa fixa parcialmente alcançada, sem batida e com flag falsa. `app/ponto/motor_calculo_v2.py:2138–2197`; x_4, item 2.
- Mantidas as guardas da t11, o excedente líquido é `minutos_fora_da_extra(trabalhado_liquido − limite_liquido, extra_depois)`, sujeito ao piso existente. O marco correspondente percorre os intervalos já apurados. `app/ponto/janela_he.py:70–105`; `x_3_delta_t11.patch`, hunk `+3725,42`.
- Para col1023, a dedução é base 440, trabalhado 479,8769/479,9003, HE50 zero e pendência 40/40. A incidência depende da configuração efetiva [nao verificado]. `x_2_pendencia_c64.md`, seção 2.
- Publicar a medida líquida no relato existente e fazer a testemunha substituir a ponta geométrica correspondente, inclusive quando já marcada. A parcela do segundo turno continua sendo adicional. `app/ponto/motor_calculo_v2.py:1828–1846`; `app/ponto/janela_he.py:286–310`; `app/ponto/services/espelho.py:746–762`; x_3, hunk `+379,33`.
- A consequência estrita da pausa parcial cabe no item 2 do aval, sem novo `!`. Alterar indiscriminadamente o classificador L-084 exige ampliação de escopo. `app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:689`; `CLAUDE.md:189–192`.

**Casos que mudam por tabela, dedução estática.**

- O RED t11 `test_D2_saldo_inclui_suprimido_do_limite_unico` passa a esperar 870 trabalhados, 480 de base, HE zero, indenização zero e 390 pendentes. A segunda base passa de 150 a 90 minutos, pois a pausa batida de 60 abate o devido diário único. `app/ponto/motor_calculo_v2.py:2149–2186`; x_3, teste D2 e hunk `+3725,42`.
- O RED t11 D4 monta duas partes sem carimbo de reconhecimento do vão. A c64 desconta os 30 minutos alcançados da janela declarada, dando 480 trabalhados e HE zero. Se a intenção da fixture for pausa batida de 30 minutos, o carimbo deve ser explícito, produzindo 510 trabalhados e I30, com HE zero. `app/ponto/turnos.py:485–530,781–825`; `app/ponto/motor_calculo_v2.py:2149–2186`; `app/docs/LEIS.md:80`.

**Item 4 — conflitos.**

- Os dois hunks textuais coincidentes são `x_5` −3050/+3249 e −3506/+3615, que substituem os trechos tocados por `x_3` −3051/+3069 e −3507/+3525. Prevalece a apuração diária da pausa da c64, preservando o argumento `dia_jornada` introduzido na t11 através de `_janela_para_intervalo`, inclusive no crédito R3. `app/docs/LEIS.md:79–82,117`; x_4, itens 1–2.
- O saldo do segundo turno da t11 permanece e lê a base líquida da c64. Sua caminhada precisa respeitar também a pausa por duração já apurada. `x_3_delta_t11.patch`, hunk `+3725,42`; `app/ponto/motor_calculo_v2.py:2174–2180,2211`.
- A identidade do turno em t11 somente pelas batidas gravadas E precisa acolher a entrada reconhecida pela ata, inclusive S. `x_3_delta_t11.patch`, hunk `+3639,15`; `app/ponto/motor_calculo_v2.py:583–590,748–755`; `app/docs/LEIS.md:121`.

A árvore t11 está representada exclusivamente pelo diff fornecido. Os endereços t11 foram derivados dos hunks, sem execução. [nao verificado]

## 18/12 10:44 · sessao 35fbe84e37c0 · - · - · origem=Ronald (tmux)

**D9 — dois bloqueios mantidos.** Há caminho de produção dedutivamente alcançável nos dois casos. A reprodução executada e a incidência na frota permanecem [nao verificado]. A régua bloqueia também a dúvida. `CLAUDE.md:163-170`.

- O primeiro caso pode ser produzido pela grade padrão com dois dias de trabalho e intervalo por duração, usando 19E–01:10S e 02S–07S. A grade processa D antes de D−1 e consome marcas dentro do envelope integral do turno. O intervalo de 50 minutos entre os pares aciona posteriormente a herança. `app/escala/utils.py:1534-1540,1788-1851,666-705`, `app/ponto/motor_calculo_v2.py:2816-2847`.
- O segundo caso é dedutivamente alcançável pela grade legacy com dois vínculos contíguos, marcos 23–10 e 00–12, e duas batidas 04S/08S. Cada segmento reinicia o consumo. As atas interpretam as mesmas marcas em D, mas somente a primeira passa pela L-084. `app/escala/utils.py:1096-1119,707-723,808-830,2245-2252`, `app/ponto/juiz_batida.py:89-105`, `app/ponto/turnos.py:1710-1715`. A configuração efetiva dessa flag em produção está [nao verificado].

A cura mínima consiste em unificar o aceite integral e a exclusividade da reivindicação na autoridade existente, antes da emissão condicionada pela L-084. Transportar o dia aceito pelo mapa existente e limitar a herança aos pares cuja ata não resolveu a atribuição. Preservar o aceite legítimo mesmo quando nenhum papel foi emitido. `app/docs/LEIS.md:60,65,71,119,121`, `app/ponto/turnos.py:1812-1820`, `app/ponto/juiz_batida.py:398-400`, `app/ponto/motor_calculo_v2.py:693-755,2816-2847`.

Retirar D9 deixa abertos os controles de 300 minutos trabalhados em D, uma única vez, e de 480 minutos com 60 descontados quando o mapa estava vazio. Ambos utilizam geração e cartório reais. `app/ponto/tests/test_intervalo_pre_assinalado.py:879-916,943-1008`. Isso mantém descumprido o contrato da intervenção sem dia civil substituindo a resposta do juiz. `app/docs/PROMPTS.md:3700`, `app/docs/LEIS.md:159`.

## 18/12 10:39 · sessao d9fbaa212491 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: fechar a precedencia do dia aceito pela ata ate a lavra | onde: app/ponto/motor_calculo_v2.py:2816

## BLOQUEIO

### 1. D9 — a herança pode desfazer o dia publicado pela ata [nao verificado]

A c64 corrige a duplicação na montagem, mas o laço mensal pode atribuir novamente o par à véspera quando encontra um fechamento anterior a até seis horas. `app/ponto/motor_calculo_v2.py:750-755,2816-2847`

Contraexemplo estático, considerando duas atas aceitas:

- D−1 cadastrado 19h–07h, com par fechado 19h–01h.
- D cadastrado 03h–08h, com par reconhecido 02h S–07h S.

A geometria pode atribuir ambos à véspera, pois o primeiro termina depois da meia-noite. `app/ponto/turnos.py:308-315,1283-1290`

| Leitor do segundo par | c63 | c64 |
|---|---|---|
| Dia publicado no mapa | D−1 | D | [nao verificado]
| Dia da jornada após herança | D−1 | D−1 |
| Cadastro da pausa | D−1 | D−1 |
| Janela de HE | D−1 | D |

Dedução por `app/ponto/motor_calculo_v2.py:590,750,1708-1726,2804-2847`.

Com a janela ativa, sem autorização e com piso inferior a 60 minutos, a c64 pode cortar a entrada às 03h de D e contabilizar o trabalho em D−1. É uma divergência nova entre os consumidores do mesmo par. `app/ponto/motor_calculo_v2.py:1874-1887,2976-2980`, `app/ponto/janela_he.py:125-136`.

Geração automática dessas duas atas e execução do contraexemplo [nao verificado].

### 2. D9 — uma ata posterior pode tomar a entrada já aceita

Quando ambas as atas publicam papéis, vence a primeira reivindicação cronológica. A segunda recebe recusa, propagada ao leitor do período. `app/ponto/turnos.py:1746,1813-1820`, `app/ponto/juiz_batida.py:398-400`.

Existe outra possibilidade. A autoridade dos papéis pode rejeitar a emissão pela L-084, enquanto `_periodos_pelo_marco` ainda aceita o período pelas suas próprias guardas. `app/ponto/turnos.py:1710-1715`, `app/ponto/motor_calculo_v2.py:693-737`.

Se a primeira ata publicou a entrada S para D−1 e a segunda aceita diretamente a mesma entrada para D, a c64 sobrescreve a chave, apaga o período anteriormente aceito e insere o segundo. **Vence a última ata processada.** A c63 conservava o primeiro período nesse cenário, embora pudesse duplicá-lo. A perda da primeira atribuição é nova. `app/ponto/motor_calculo_v2.py:672,745-755`, `x_1_delta_c63_c64.patch:4-18`.

Alcance pela grade automática e incidência na frota [nao verificado].

## FILA

1. **Entrada gravada E com geometria divergente.** Permanece a condição da base. Pode haver duplicação ou remoção posterior dos dois exemplares pelo filtro do dia geométrico. A c64 deliberadamente conserva a publicação das E. `app/ponto/motor_calculo_v2.py:748-755,976-987`.
2. **Geometria anterior à ata.** L-084, R3 e confirmação da virada continuam consultando os turnos anteriores à publicação. A divergência estrutural já existia na c63. `app/ponto/motor_calculo_v2.py:1758-1779,2775-2778,2832-2847,2922-2955`.
3. **Quantidade da pausa parcialmente alcançada.** Permanece a pergunta de lei. O recorte quantitativo continua vigente. `x_8_lei_aberta.txt:1`, `app/ponto/motor_calculo_v2.py:2171-2181,2274-2280`.

## Demais conferências

**D9 — guardas.** A nova publicação ocorre depois das guardas de desalinhamento, abertura, correspondência das batidas reais e órfãs. O mapa vazio recebe a chave no próprio dicionário. Para uma entrada não-E e uma única ata aceita, o filtro remove o par geométrico e acrescenta uma única cópia. `app/ponto/motor_calculo_v2.py:654-670,693-755`.

**Leitores após a publicação**

| Leitor | Conferência |
|---|---|
| L-097 | Lê o mapa atualizado. `app/ponto/motor_calculo_v2.py:1708-1726` |
| L-084 | Lê o mapa e os turnos anteriores à ata. `app/ponto/motor_calculo_v2.py:1758-1779` |
| Folga e feriado | Leem o dia após a herança. `app/ponto/motor_calculo_v2.py:2890-2900,3270-3284` |
| Cauda R3 | Usa o dia atribuído e os turnos anteriores. `app/ponto/motor_calculo_v2.py:2920-2962` |
| DSR | Lê o dia resultante do período. `app/ponto/motor_calculo_v2.py:3068-3070,3127-3135` |
| Partido | A substituição pela ata é excluída. `app/ponto/motor_calculo_v2.py:620-631` |
| Comercial | Agrupa pelo dia publicado no resultado. `app/ponto/motor_calculo_v2.py:3691-3718` |
| Lavra | Recebe esse mesmo dia. `app/ponto/services/dia_pago.py:126-132,197-210` |

**D10 — aprovado estaticamente.** D3/D4 permanecem com o devido zero para janela positiva inteiramente fora de até quatro horas efetivas sem pausa batida. Na fonte mista, a pausa positiva mantém a classificação `janela declarada`. A degenerada contribui zero, e qualquer interseção positiva impede a exceção. `app/ponto/juiz_batida.py:149-150`, `app/ponto/motor_calculo_v2.py:2150-2159,2274-2280`.

**D11 — aprovado para os mesmos pares e cadastro.** Conserva 375 brutos, 30 descontados, 345 trabalhados e indenização zero. A operação de recorte permanece idêntica à c63. `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742,1073-1080`, `app/ponto/motor_calculo_v2.py:2171-2181`.

**Sem mapa.** A montagem conserva o resultado anterior. A recuperação de `entrada_real` é garantida pela resolução do instante antes da aceitação. D10 também alcança o cálculo avulso quando este recebe explicitamente um dia com cadastro degenerado. `app/ponto/motor_calculo_v2.py:663-670,700-706,745-755,2199-2206`.

## RED

O anexo registra 625 testes verdes na candidata e três falhas na c63, nos três testes esperados. `x_9_red.txt:1-5`. [nao verificado]

| RED | Primeira asserção esperada pela leitura estática |
|---|---|
| D9, duplicação | Quantidade de períodos igual a 1. `app/ponto/tests/test_intervalo_pre_assinalado.py:962` |
| D9, mapa vazio | Medidas iguais a `(480, 60, 0)`. `app/ponto/tests/test_intervalo_pre_assinalado.py:1001` |
| D10, janela zero | Devido, suprimido e indenizado iguais a 60. `app/ponto/tests/test_intervalo_pre_assinalado.py:1033-1036` |

As expectativas decorrem das regras cadastradas e do piso existente. `app/docs/LEIS.md:71,79-82,121`, `app/escala/models.py:6-20`.

A confirmação das asserções efetivamente atingidas e a morte dos mutantes [nao verificado].

D11 monta manualmente as colunas, produz a ata pelo cartório e exercita o motor real. Prova o comportamento **dada a entrada reconhecida**. Deixa sem prova que a grade automática reconheceria aquela batida como entrada externa. `app/ponto/tests/test_intervalo_pre_assinalado.py:1052-1071`.

## Escopo e sombra

- O delta fornecido contém dois arquivos. A cura funcional altera o mapa em memória e o predicado da pausa. `x_1_delta_c63_c64.patch:1-24`.
- A escrita existente pode receber os valores alterados. A `GUARDA_COMPETENCIA` continua sendo consultada antes da persistência. `app/ponto/services/fechamento.py:39-53,1079-1087,1425-1442`, `app/ponto/services/dia_pago.py:393-395`.
- Os 55 registros fornecidos correspondem à sombra da c63. O impacto numérico da c64, inclusive em competências exportadas, permanece [nao verificado].
- Identidade Git independente do hash, inventário integral das alterações, DIFF da c64 e opus final [nao verificado].



## 18/12 10:37 · sessao 248ceec6d176 · MOTOR-LE-O-TURNO · construtor · origem=Code

**Construção t11 entregue.** O diff da t10 foi reaplicado e os casos da t11 foram escritos antes da cura.

- Comercial limita a base do segundo turno ao saldo da jornada diária. [Motor, linha 3728](ponto/motor_calculo_v2.py:3728)
- Publicação distingue parcelas de turnos diferentes e deduplica repetições. [Janela HE, linha 380](ponto/janela_he.py:380)
- B retorna ao contrato da BASE e C2 publica os 100 minutos pendentes. [Testes, linha 138](ponto/tests/test_he_jornada_longa_pendente.py:138)

Os REDs esperados na BASE e na t10 estão discriminados no [r.md](r.md:13), acompanhado de **23 mutantes independentes**, com diffs e motivos esperados de falha. [Mutantes](r.md:52)

Sintaxe Python e aplicabilidade dos patches conferidas. Execução Django, morte dos mutantes, impacto em produção e certificação pelo Code e opus [nao verificado].



## 18/12 10:27 · sessao b41d273ebd15 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: achado | proximo: conciliar as 128 linhas e confirmar motor, CCT e rubrica antes do lançamento | onde: x_1_sonda.csv:2-129

## 1. Rubrica e unidade

**Rubrica 25 — adicional noturno (`0025` no TXT).** O campo exportado é `FechamentoMensal.horas_noturnas`, em horas legais decimais, com precisão de centésimos de hora. `app/folha/export.py:34-44,447-461`.

O caminho do cálculo é:

| Etapa | Campo ou operação | Onde |
|---|---|---|
| Motor | Desconta pausas julgadas e calcula `minutos_noturnos_legais` | `app/ponto/motor_calculo_v2.py:1089-1125` |
| Resultado mensal | Soma minutos legais, inclusive de folgas, e divide por 60 | `app/ponto/motor_calculo_v2.py:324-342` |
| Fechamento | Arredonda `horas_noturnas` para duas casas | `app/ponto/services/fechamento.py:1188` |
| Exportação | Emite `adicional_noturno` | `app/folha/export.py:461` |
| TXT | Multiplica as horas decimais por 100 | `app/folha/export.py:42` |

A coluna `delta_min_legal` da sonda contém a mesma grandeza antes da conversão em horas e do arredondamento mensal. `x_2_roteiro.txt:176-181`.

**Conversão para minutos de relógio**

- Hora reduzida de 52min30s: `delta_min_legal × 7/8`.
- CCT que afasta a redução no 12x36: `delta_min_legal × 1`.

`app/ponto/motor_calculo_v2.py:1112`, `app/core/regua_cct.py:129-151,458-472`.

Por exemplo, 420 minutos legais correspondem a 7h00 legais e, com redução, a 6h07min30s de relógio. `app/ponto/motor_calculo_v2.py:1112`.

O código da rubrica admite configuração por empresa, prevalecendo sobre a global. A régua CCT pode variar conforme regime e praça do posto. Os cadastros efetivos de cada colaborador estão [nao verificado]. `app/folha/export.py:1154-1161`, `app/core/regua_cct.py:329-375`.

## 2. Folga trabalhada

O aval 1505 determina o pagamento do adicional noturno mesmo com HE recusada ou pendente. A lista desta obra deve conter exclusivamente a diferença da rubrica 25. `app/docs/PROMPTS.md:3969`, `x_3_avais.txt:1,9`.

- **HE:** a folga comum autorizada alimenta `horas_folga_trabalhada`, correspondente à rubrica 200 (100%). Continua sujeita à decisão de HE. `app/ponto/motor_calculo_v2.py:1624-1626`, `app/folha/export.py:458-460`.
- **DSR:** o Domínio calcula o reflexo sobre HE e adicional noturno a partir dessas rubricas. O TXT não emite evento próprio de DSR. `app/folha/export.py:467-474`.
- **Intrajornada:** existe previsão de indenização quando suprimida em folga trabalhada. A existência e o valor dessa diferença nas 22 jornadas estão [nao verificado]. `app/docs/PROMPTS.md:299`.

**Existe risco de duplicidade.** Uma autorização posterior pode liberar o par inteiro e recalcular seu adicional noturno. O DP deve conciliar a rubrica 25 recalculada com o complemento manual já lançado. A rubrica 200 remunera componente distinto. `app/ponto/motor_calculo_v2.py:324-342,1624-1626`, `app/ponto/portas/he.py:231-250`, `app/docs/LEIS.md:160-161`.

## 3. Exclusões D+1

| Colaborador | Jornada | Entrada excluída | Destino |
|---|---|---|---|
| col516 | 23/10 | 01h00 | Fora da lista desta obra |
| col727 | 11/11 | 01h00 | Fora da lista desta obra |

`x_1_sonda.csv:66,77`, `x_2_roteiro.txt:21-25,157-158`.

A medida anterior encontrou os pares atribuídos a D+1 pelo motor e a D pela sonda. O aval 1505 proíbe intervir nesses pares e atribui expressamente o caso à **MOTOR-LE-O-TURNO**, responsável pela atribuição do dia da jornada conforme L-085. `x_4_julga_dif.md:12`, `x_3_avais.txt:1`, `app/docs/LEIS.md:119`, `app/docs/BACKLOG.md:2538`.

O valor devido permanece [nao verificado]. Existe ainda col37 no mapa de exclusões, sem linha correspondente em x_1. O motivo dessa ausência está [nao verificado]. `x_2_roteiro.txt:24`, `x_1_sonda.csv:2-129`.

## 4. Pares abertos e repetidos

**Destino admin confirmado para os 13 casos**, conforme aval 1025 e L-099. O dono BATIDA aplica-se quando a causa está nas marcações reais. `x_3_avais.txt:10`, `app/docs/LEIS.md:124`.

| Caso | Correção pelo admin |
|---|---|
| 12 pares abertos | Conferir as marcações reais, recuperar a saída faltante com justificativa ou regularizar a marca órfã correspondente. |
| col200, 30/10, par repetido/sobreposto | Conferir ambos os pares e retratar a marca excedente se comprovadamente espúria. |

`app/ponto/services/regularizacao.py:19-34,50-96`, `app/ponto/services/retratar_humano.py:159-194`.

As 12 jornadas abertas são col81, col130, col137, col334, col502, col515, col789, col829 (duas datas), col903, col932 e col934. `x_1_sonda.csv:2,4,5,20,64,65,78-80,87,109-110`.

**Ressalva sobre col200:** a medida anterior encontrou duas cópias do mesmo período na mesma fatia. Se a duplicação tiver sido produzida pelo motor, o dono será ESTRUTURA pela L-099. A origem concreta da repetição está [nao verificado]. `x_4_julga_dif.md:15`, `app/ponto/calculador/periodo.py:720-746`, `app/docs/LEIS.md:124`.

## 5. Alcance do aval 1915

A contagem de x_5 confirma as 91 jornadas classificadas como cruzando a meia-noite, em nove colaboradores. O total calculado em x_1 é 862,625023 minutos legais, compatível com os 862,62 publicados em x_5. `x_1_sonda.csv:2-129`, `x_5_cruza.txt:3-7`. [nao verificado]

**O alcance por tipo de motor ainda precisa ser confirmado.** A sonda intercepta também `MotorTurnoPartido`. O anexo x_5 informa horários e quantidades, sem identificar a classe de motor utilizada. A fábrica distingue jornada partida pela geometria dos intervalos. `x_2_roteiro.txt:87`, `app/ponto/motor_calculo_v2.py:3959-3994`, `app/escala/servico_jornada.py:130-164`.

Assim, nenhuma linha positiva está comprovadamente fora do alcance por turno não cruzado ou Partido. A confirmação individual de 12x36 ou Comercial permanece [nao verificado]. `app/docs/PROMPTS.md:3980`, `x_5_cruza.txt:3-7`.

### Deltas inferiores a um minuto

| Colaborador | Data | Minutos legais | Horas decimais, arredondadas isoladamente |
|---|---|---:|---:|
| col382 | 11/11 | 0,043143 | 0,00 |
| col382 | 15/11 | 0,607410 | 0,01 |
| col923 | 04/11 | 0,101524 | 0,00 |

`x_1_sonda.csv:34-35,94`, `app/folha/export.py:42`.

O centésimo de hora equivale a **0,6 minuto legal**. Descartar automaticamente as três linhas abaixo de um minuto pode alterar o total mensal. Só as duas de col382 somam 0,650553 minuto legal. Devem permanecer na conferência do DP até verificar a diferença mensal efetiva. Caso não produzam diferença financeira, o destino é fora, conforme aval 1025. `app/ponto/services/fechamento.py:1188`, `x_1_sonda.csv:34-35`, `x_3_avais.txt:10`.

## Fechamento do contador

| Destino | Jornadas | Delta legal |
|---|---:|---:|
| DP a conferir — entrada | 91 | 862,625 min |
| DP a conferir — folga | 22 | 6.205,751 min |
| Admin — pares abertos | 12 | Indeterminado |
| Admin — par repetido | 1 | Indeterminado |
| Fora — D+1 | 2 | Indeterminado |
| **Total** | **128** | **7.068,376 min apurados** |

`x_1_sonda.csv:2-129`.

**Divergência de contador:** o raspado contém 128 linhas de dados, ou 129 incluindo o cabeçalho. O aval menciona 131 linhas e exige 129 de dados. O paradeiro de eventual registro faltante está [nao verificado]. `x_3_avais.txt:8-10`, `x_1_sonda.csv:1-129`.

O fechamento definitivo da lista depende dessa conciliação e da confirmação cadastral das candidatas. O Domínio fará a valoração em reais. `x_3_avais.txt:9-11`.

## 18/12 10:26 · sessao 8c062f994b8a · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: certificar m1 | onde: app/colaboradores/services/vinculo.py:425

## BLOQUEIO — 0

Nenhuma regressão bloqueante demonstrada nos caminhos examinados. A certificação executada da união m1 permanece [nao verificado].

### 1. Vínculo

- `julgar_vinculo` conserva a extração do piso feita pela main e usa `timezone.localdate()`. (`app/colaboradores/services/vinculo.py:64-102`)
- `_executar_aceite` conserva a transação, a releitura sob trava, a recusa de `None` e o push após commit introduzidos pela obra. (`app/colaboradores/services/vinculo.py:416-467`)
- O wizard entrega ao piso o mesmo colaborador e o mesmo dia civil usados na prévia. (`app/colaboradores/views_fase.py:58-106`)
- A equivalência integral dos corpos com os commits originais permanece [nao verificado]. As alterações descritas em x_1 e x_2 estão presentes. [nao verificado]

A identidade temporal entre julgamento e execução tem uma ressalva, registrada na FILA 1.

### 2. Chamadores e portas

| Caminho examinado | Resultado |
|---|---|
| O10-D | `permutar_plantoes` chama `_trocar_plantao`, que chama `editar_dia`. Os donos são relidos e consultados por `esta_desligado`. `app/ponto/portas/celula.py:1012-1024,1169,1224,892` |
| Efeitos da permuta | `_rabo_no_commit` chama `_o_chao_do_dia_mudou`, que chama o cartório. A emissão continua pela porta existente, cuja recusa vira `VETO_NA_PORTA`. `app/ponto/portas/celula.py:795-797,536; app/ponto/management/commands/detectar_ausencias.py:749` |
| Wizard de fase | `fase_12x36` calcula a prévia. O salvamento utiliza `julgar_vinculo` e `executar_vinculo`. `app/colaboradores/views_fase.py:100-132; app/colaboradores/views.py:466-478` |
| Export | `publicacao_do_bloqueio` publica endereços de atendimento. A classificação de HE exclui desligados desse motivo de retenção. `app/chamados/services/tarefa_do_dia.py:1230-1257; app/folha/export.py:1126-1134` |
| Resposta tardia | `receber` exige sucesso de `_renascer_por_premissa_viva` para anunciar reabertura. `app/chamados/services/resposta_tardia.py:45-49` |
| Triagem | A solicitação de anuência recusa o desligado e trata chamado `None`. A sinalização recusada permite prosseguir com o registro da batida. `app/ponto/services/triagem_batida.py:332-356,451-481,672-715` |
| API | `api_bater_ponto` determina `em_disputa` pelo retorno efetivo da emissão. `app/api/views.py:758-762,812-813` |

As portas centrais conservam as guardas de nascimento, reabertura e emissão de pergunta. (`app/chamados/models.py:1003,1165,1440-1441,3504; app/chamados/services/disputa_emissao.py:684-689`)

A identificação exaustiva de quais chamadas indiretas nasceram exclusivamente na main permanece [nao verificado].

### 3. Ordem das travas

- **O10-D:** colaboradores por PK, cartas por PK e células por colaborador/data. As edições reencontram as travas do ato composto. (`app/ponto/portas/celula.py:859-895,1147-1167`)
- **Recálculo:** Empresa antes de Colaborador. O escritor recusa aquisição fora da ordem e reconfere a empresa carregada. (`app/ponto/services/fechamento.py:1083-1112,2287-2291`)
- **Pauta de competência exportada:** Colaborador antes de FechamentoMensal. (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:202-205`)
- **Desligamento:** donos, disputas, chamados e perguntas, com reconferência do universo. (`app/colaboradores/services/desligamento.py:157-185`)

Esses caminhos respeitam a ordem declarada da porta de atendimento. (`app/chamados/models.py:3239-3339`) A aquisição tardia de trava no vínculo merece a FILA 1. A ausência global de deadlocks em PostgreSQL permanece [nao verificado].

### 4. Migrations

- **Chamados:** folha única `0061_via_desligamento`, dependente de `0060`. A operação é exclusivamente `AlterField` nas escolhas de `via_resolucao`, estruturalmente reversível. (`app/chamados/migrations/0061_via_desligamento.py:5-33`)
- **Ponto:** folha única `0081_cartapermuta`, dependente de `0080` e do modelo de usuário. Os campos e a restrição de unicidade correspondem ao modelo. (`app/ponto/migrations/0081_cartapermuta.py:8-39; app/ponto/models.py:925-952`)

Apply e rollback efetivos [nao verificado].

### 5. Catálogos e contratos

- **Escritor único:** `CartaPermuta` consta da família escala e tem sua porta cadastrada. (`app/core/portas.py:53,484`)
- **Crons:** `reparar_passivo_desligamento` consta uma vez em `FORA_DE_PIPELINE`. (`app/config/crons.py:827-830`)
- **Medida do turno do par:** as três entradas da união estão presentes, uma vez cada. (`app/core/tests/test_medida_turno_do_par.py:347,432,434`)
- **Testes sem relógio:** as oito retiradas indicadas pelos dois deltas estão aplicadas, com congelamento presente nos arquivos correspondentes. (`app/api/tests/test_dia_do_colab.py:41; app/api/tests/test_diagnostico_escala.py:28; app/colaboradores/tests/test_fase_12x36_tela.py:43; app/escala/tests/test_escala_roster.py:13; app/chamados/tests/test_reg_externa_disputa_beco.py:184; app/colaboradores/tests/test_desligar_guards.py:13; app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96; app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139`)
- **Lápide:** as duas remoções da main estão presentes e o selo de `legado_sem_lastro` continua definido. (`app/chamados/juizes.py:2851; app/chamados/services/validacao.py:211; app/chamados/tests/test_selo_lapide_legado.py:37-58`)

Execução integral dos selos na união [nao verificado].

### 6. Exportada, GUARDA_COMPETENCIA e batida de chão

- A permuta consulta a guarda de competência lavrada antes das edições. (`app/ponto/portas/celula.py:1027-1040,1217-1224`)
- A competência 09/2026 permanece na `GUARDA_COMPETENCIA`, com veto reconferido na escrita do mensal. (`app/ponto/services/fechamento.py:39-45,1083-1104`)
- Existe alcance indireto ao mensal pela retomada de regularização previamente confirmada após o desligamento. Esse comportamento já tem selo na k16. (`app/chamados/signals.py:145-156; app/chamados/tests/test_reg_externa_disputa_beco.py:172-200; app/ponto/registro_batida.py:254-263`)
- A batida de chão continua sendo registrada quando a sinalização é recusada. Há teste específico dessa situação. (`app/ponto/tests/test_desligado_recusa_sinalizacao.py:99-115`)

Alteração efetiva de competência exportada pela união [nao verificado].

## FILA — 2

**1. Piso e aquisição tardia da trava no vínculo.**

O piso é julgado sobre o colaborador carregado antes da execução. O veredito não conserva o dia civil utilizado. O executor lê outro `localdate()` e a releitura explícita do dono acontece somente no ramo de aceite, após as escritas anteriores. (`app/colaboradores/services/vinculo.py:99,173-177,224,412,425`)

Há também uma possibilidade de espera circular entre o vínculo, que atualiza a escala antes dessa releitura, e o desligamento, que trava o colaborador antes de fechar a escala. (`app/colaboradores/services/vinculo.py:244-251,425,670; app/colaboradores/services/desligamento.py:158,232`)

A posição tardia da trava já consta da obra anterior à união, conforme x_1 e x_2. Classifico a deficiência como FILA. Reprodução concorrente [nao verificado].

**2. Docstring do juiz de reabertura.**

Permanece o achado do laudo x_4. A enumeração documental omite `desligado`, embora seja o primeiro motivo de recusa possível. (`app/chamados/models.py:1422-1423,1440-1441`)

## Limites

Hash, igualdade integral com os commits, suite m1 e estado de produção [nao verificado]. O comando de passivo permanece em dry-run, com apply bloqueado até existir reversão. (`app/chamados/management/commands/reparar_passivo_desligamento.py:19-25`)

## 18/12 10:26 · sessao 92b180faeef7 · - · - · origem=Ronald (tmux)

**D+1, col516 23/10 e col727 11/11.** A exclusão foi expressamente programada na sonda, pelo colaborador e horário de entrada. A medida anterior mostrou o par atribuído a D+1 pela main e a D pela sonda. A L-085 atribui a jornada ao dia inicial. Destino **fora da lista desta obra**, encaminhado à MOTOR-LE-O-TURNO. O devido depende da atribuição correta. `x_1_sonda.csv:66,77`, `x_2_roteiro.txt:21–25,157–158,172–174`, `x_4_julga_dif.md:12`, `x_3_avais.txt:1`, `app/docs/LEIS.md:119`, `app/docs/BACKLOG.md:2538`.

**12 pares abertos.** Destino admin, BATIDA pela classificação do aval. Conferir horários reais, completar marca faltante mediante justificativa ou retratar marca excedente comprovadamente espúria. A causa individual dos furos fica [nao verificado]. `x_1_sonda.csv:2,4,5,20,64,65,78,79,80,87,109,110`, `x_3_avais.txt:10`, `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:100–107,201–213`, `app/ponto/services/regularizacao.py:19–34,50–96`, `app/ponto/services/retratar_humano.py:159–194`.

**Col200 30/10, par repetido/sobreposto.** Destino admin conforme aval. Conferir as marcações e retratar a duplicação se a origem estiver nas batidas reais. A medida anterior encontrou duas cópias do mesmo período na mesma fatia. Caso a repetição seja produzida pelo motor, o dono é ESTRUTURA pela L-099. A origem efetiva está [nao verificado]. `x_1_sonda.csv:8`, `x_4_julga_dif.md:15`, `x_3_avais.txt:10`, `app/docs/LEIS.md:124`, `app/ponto/calculador/periodo.py:720–746`.

**Contagem conferida:** 128 linhas de dados, sendo 91 entrada, 22 folga, 12 abertas, uma repetida e duas D+1. Há divergência com os totais 131 e 129 do aval. `x_1_sonda.csv:2–129`, `x_3_avais.txt:8–10`.

_4183 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
