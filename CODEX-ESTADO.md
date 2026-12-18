# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:12** · publicado em **18/12/2026 17:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:12 · sessao 463511d83ded · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: continuar com a guarda de excesso efetivo da jornada e fechar o DIFF de frota | onde: app/ponto/turnos.py:1457-1459

**DECIDIDO PELA LEI L-123, LEI-AKITA 9 e MOTOR-1N-ALCANCE-E-DOBRA: continuar | contestavel.** O laço pode ser resolvido dentro da fatia autorizada. `CLAUDE.md:204-220`, `app/docs/LEIS.md:146`, `app/docs/CORTES.md:730-733`.

## 1. Bloqueio 1 — regressão fora da classe autorizada

A cópia contém o fecho anterior à mudança. As referências ao fecho novo nesta resposta correspondem às linhas da candidata apresentadas em x_2 e no patch x_6. A identidade Git e a execução da candidata permanecem [nao verificado].

O aval autoriza converter em aviso o **excesso sobre o teto efetivo da jornada cuja escala cruza a meia-noite**. O contraexemplo de x_2 tem 390 min para um teto da jornada de 960 min. Está fora da exceção autorizada. `app/docs/CORTES.md:721,730-733`, `app/ponto/turnos.py:85-89`.

### Menor cura na origem

Em `app/ponto/turnos.py:1457-1459` da candidata, recuperar o valor descartado por `_teto_do_fecho` e exigir o excesso efetivo.

```python
_teto_jornada, _do_dia_jornada = _teto_do_fecho(
    _m_jornada, cur["entrada"], b
)
if (_do_dia_jornada
        and _vao_fecho > _teto_jornada
        and turno_cruza_meia_noite(*_m_jornada[:2])):
    _separa = False
```

O ramo externo já exige a separação pelo teto civil e o vão de até 1.560 min. A condição proposta completa a exceção usando as autoridades existentes. `app/ponto/turnos.py:73-89`, `app/escala/servico_jornada.py:104-111`, x_6, `app/ponto/turnos.py:1454-1459`.

### A cura elimina a família inteira

Seja `H` o início cadastrado da véspera e `T` seu teto efetivo. Para uma entrada em D atribuída à véspera pelo juiz:

- `E > H`.
- `S ≤ H + T`.
- Portanto, `S − E < T`.

Toda candidata que satisfaz essa geometria cabe no teto da véspera. A exigência de excesso impede que qualquer membro dessa família altere antecipadamente o fecho em fluxo. Marcos iguais já recebem `_do_dia_jornada=False`. `app/ponto/turnos.py:85-89,235-237,294-315`.

| Caso | Trajetória restaurada da main |
|---|---|
| V1 de x_1 | Primeiro par 480 min recuperado pelo O68b em D−1. Segundo par 60 min em D. |
| Contraexemplo de x_2 | Primeiro par 390 min recuperado pelo O68b em D−1. Segundo par 30 min em D. |
| Variante cruzando meia-noite | Primeiro par 390 min em D−1. Segundo par 270 min em D. |
| N7 | Separação pelo teto civil de 360, recuperação pelo O68b sob teto de 732, resultado final de 480 min em D−1, sem C9. |

Os resultados decorrem da guarda de ocupação e do julgamento posterior do O68b. `app/ponto/turnos.py:307-315,1070-1087,1282-1288`.

**N7 precisa ser corrigido.** Sua asserção sobre a lista entregue ao O68b exige um fecho antecipado de um par dentro do teto. Essa trajetória causa a regressão. A lei exige o par final, seu dia e seus minutos. `app/ponto/tests/test_teto_vira_aviso.py:131-143` (x_6), `app/docs/LEIS.md:119,138`.

### Conferência dos 14 casos

Os 11 pares de origem têm marcos 21:30–05:42, teto de 732 min e entrada antes da meia-noite, na própria jornada. Todos excedem seu teto efetivo e cabem nas 26 h. A guarda proposta conserva sua elegibilidade. `app/ponto/turnos.py:85-89,307-315`, `app/ponto/tests/test_teto_vira_aviso.py:22-34,57-75` (x_6).

Os três domingos adicionais também passam na geometria representativa de 780 min. Os horários individuais reais permanecem [nao verificado]. `app/docs/CORTES.md:731`, `app/ponto/tests/test_teto_vira_aviso.py:36-40` (x_6).

## 2. Bloqueio 2 — PRONTO financeiro pendente de medida

O PRONTO é **por colaborador, nas competências 10, 11 e 12**, com a exceção expressa da dobra devida pelo ciclo. O contraexemplo possível revela um caminho que o DIFF precisa exercitar. A ocorrência desse caminho na frota está [nao verificado]. `app/docs/PROMPTS.md:3995,4001`, `app/docs/CORTES.md:732-733`.

### Cadastro e decisão

Para a fixture de 780 min, previsto líquido de 432 e suprimido de 60:

| Configuração | Base HE | HE paga |
|---|---:|---:|
| Duas pontas ativas, piso e extra zero | 492 | 0 |
| Saída desligada | 540 | 48 |
| Janela desligada | 780 | 288 |
| Sem cadastro aplicável ou vigência | 780 | 288 |

`app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3147-3162`.

A distinção necessária é:

- Desligamento e piso são decisões cadastrais sobre a aplicação da janela. A extra fixa é HE expressamente autorizada pela escala. `app/colaboradores/models.py:58-80,101-105`, `app/escala/models.py:77-85`.
- Ausência de cadastro ou vigência deixa a janela inaplicável. Uma configuração de desligamento também deixa passar minutos sem `DecisaoHE` individual. `app/ponto/motor_calculo_v2.py:1562-1567,1822-1836`.
- A exclusão expressa do PRONTO é a dobra devida pelo ciclo. Desligamento da janela, sozinho, não demonstra autorização da HE nova do par longo. `app/docs/CORTES.md:730-733`.

O N9 documenta corretamente os 288 min potenciais. A ausência de pendência lavrada também não demonstra ausência de HE paga automaticamente. `app/ponto/tests/test_teto_vira_aviso.py:425-437` (x_6), `app/ponto/services/he_pendente_lavrado.py:98-116`.

### Medida que fecha o bloqueio

O x_5 fornecido termina no carimbo da sombra. O DIFF financeiro completo permanece [nao verificado]. O `diverge=0` pertence ao carimbo de conferência da sombra. `bin/sombra.sh:545-553`.

Usar o DIFF de frota na mesma sombra completa, sob trava comum, comparando main e candidata corrigida, pela porta `bin/sombra.sh:588-628` e pelas funções reais:

- `recalcular_fechamento_mes(..., somente_leitura=True)` para o dinheiro e o universo do escritor. `app/ponto/services/fechamento.py:648-670,746-754`.
- `espelho_do_colab` e a lavra de HE para pendências, decisões e seus minutos. `app/ponto/services/espelho.py:1258`, `app/ponto/services/he_pendente_lavrado.py:98-125`.
- `turnos_do_colab` e a lavra C9 para identidade, dia, classe, teto e dono. `app/ponto/services/teto_na_lista.py:61-83`.

O instrumento mensal existente `diff_frota.medir` restringe seu universo às linhas gravadas. A medida desta obra precisa conferir também os colaboradores sem linha anterior. `app/ponto/services/diff_frota.py:45-87`.

Publicar por competência, colaborador e dia as rubricas antes/depois, configuração e vigência das duas pontas, piso, extra declarada, decisões vigentes, HE pendente, HE paga e dobra efetivamente devida. Mostrar cada aumento residual de HE sem decisão, descontando a dobra uma única vez, sem compensação entre colaboradores. Incluir os dois pares de 29/11. `app/docs/CORTES.md:731-733`, `app/ponto/motor_calculo_v2.py:1994-2016`.

## 3. Contrato da próxima volta — continuar

**Sítios autorizados**

- Fecho E→S e selo N7, com a guarda adicional indicada. `app/ponto/turnos.py:1457-1459`, `app/ponto/tests/test_teto_vira_aviso.py:131-143` (x_6).
- REDs de pertença e integração pelas portas existentes. Preservar o carimbo e a lista C9 por par. `app/ponto/turnos.py:176-220` (x_6), `app/docs/LEIS.md:124`.
- Instrumentação do DIFF pela sombra e pelas autoridades existentes. `CLAUDE.md:28-30`, `bin/sombra.sh:612-628`.

**Casos RED pela regra**

| Caso | Resultado exigido |
|---|---|
| Véspera 23–11, civil 04–06 | 390 min em D−1 e 30 em D. |
| Véspera 23–22, segundo par cruzado | 390 min em D−1 e 270 em D. |
| N7 | 480 min em D−1, sem C9, passagem pelo O68b. |
| Onze pares de origem | Durações 778–783 min, excessos 46–51 min, fechados com aviso. |
| Três domingos representativos | 780 min, excesso 48, antecipação 240 pendente na fixture de janela integral. |
| Bordas | 732 sem aviso, 733 com aviso, 1.560 com aviso, 1.561 separado, para teto 732. |
| Feriado devido pelo ciclo | 432 min de dobra, HE50 de ponta zero na fixture. |

`app/ponto/turnos.py:85-89,1070-1087`, `app/ponto/tests/test_teto_vira_aviso.py:22-143,370-377` (x_6), `app/docs/LEIS.md:117-119`.

Os controles de janela devem conservar os números da seção 2, inclusive o caso de 828 min potenciais quando a L-084 do motor afasta a janela. A execução desse último caso está [nao verificado]. `app/ponto/motor_calculo_v2.py:1743-1758,3147-3162`.

**Destino do saldo**

- Comercial, L-084, DIA e NOTURNO D+1 ficam na fila k/N da MOTOR. Partido fica fora. INTERVALO segue sua obra própria. `app/docs/BACKLOG.md:2538,2903`, `app/docs/PROMPTS.md:3990,3995`.
- Par longo de dono CADASTRO ou BATIDA vai à lista do admin pelo juiz existente. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:53-110`.
- Filas 2 e 4 de x_2, herdadas da lavra C9, seguem ao ESMERIL. Fila 1 requer conferência de produtor real antes de decidir sua cura na obra. Comentários atingidos pelo próprio diff devem acompanhar a implementação. `CLAUDE.md:165-170`.
- Competência 09 permanece guardada. A diferença devida da 10 vai ao DP. `app/ponto/services/fechamento.py:39-53`, `app/docs/CORTES.md:725,731`.

**LEI-AKITA:** origem=`parear_turnos`, testemunha=`_teto_da_jornada` e `turno_cruza_meia_noite`, RED=casos acima, quem-mais-le=censo F de x_4, juizes novos=0, padrao=juiz unico. `CLAUDE.md:59-65`, `app/docs/GLOSSARIO.md:12`.

Pouso condicionado aos REDs, mutantes, inteira, DIFF completo e opus final. Evidência dessas etapas na próxima candidata [nao verificado]. `CLAUDE.md:165-173`, `app/docs/CORTES.md:733`.

## 4. Perguntas de lei

**0.** A classe e a exceção financeira estão decididas pelo corte de 13:20. A correção do predicado é técnica. O saldo financeiro depende da medida exigida pelo aval. `app/docs/CORTES.md:730-733`, `CLAUDE.md:199-220`.

## 18/12 17:10 · sessao eb90b86a5c58 · EV-NA-BRECHA-1611 · leitura · origem=Code

RESUMO: achado 1 | proximo: RED da trava na origem pela INTERVALO-FILA-DO-OPUS | onde: app/escala/services/cadastro_tipo.py:302

## 1. Já faz?

**A pergunta existe. A trava específica da contradição geométrica foi retirada deliberadamente.** `app/escala/services/cadastro_tipo.py:88-115,302-309`

| Porta | Comportamento atual | Onde |
|---|---|---|
| Criar | Aceita a base escolhida ou herdada, sem confrontá-la com o desenho. | `app/escala/services/cadastro_tipo.py:154-180,302-309` |
| Editar | Preserva a base canônica, mesmo quando os horários mudam. | `app/escala/services/cadastro_tipo.py:181-184,231-238,309` |
| Copiar | Replica a base e os horários. | `app/escala/services/cadastro_tipo.py:391-412` |
| Derivar | Clona o original, aplica ajustes e salva. | `app/escala/services/cadastro_tipo.py:425-449` |
| Admin Django | Deriva o modo do intervalo e delega a gravação. | `app/escala/admin.py:8-28` |

Todas passam pela validação do modelo, que já recusa base comercial cruzando meia-noite ou associada a ciclo 12x36/24x48. A comparação partido/contínuo está ausente. `app/escala/models.py:362-381,791-796,934-935`

O wizard exibe simultaneamente o desenho e a base gravada, sem aviso explícito de contradição. `app/templates/escala/wizard_tipo_escala.html:53-61`

`reclassificar_base` é uma operação explícita de escrita, exige motivo e valida a escolha, sem consultar a geometria. `app/escala/services/cadastro_tipo.py:118-139`

## 2. Quem lê `tipo_base`?

**Ainda tem efeito de negócio.**

| Leitor | Efeito |
|---|---|
| Motor | Seleciona a subrotina. O veto geométrico redireciona o falso partido para comercial ou 12x36 com escala. O caso inverso continua sujeito ao mapa de bases. `app/ponto/motor_calculo_v2.py:3895-3996` |
| Dinheiro | A subrotina interfere no tratamento das pausas e no acesso ao juiz da ata. O fechamento consome seu resultado. `app/ponto/motor_calculo_v2.py:607-617,3171-3187` · `app/ponto/services/fechamento.py:961-994,1216-1221` |
| Previsto e célula | Diretamente leem vínculo, marcos e pausas. Indiretamente, a base comercial influencia o padrão de trabalho em feriado de novos vínculos. `app/escala/utils.py:2417-2480` · `app/escala/models.py:1041-1064,1516-1550` |
| Cadastro | Participa da derivação de `minutos_jornada` na criação. `app/escala/services/cadastro_tipo.py:285-302` |
| Chamados | A base comercial dispensa determinado chamado de desvio. `app/chamados/detector_anomalias.py:167-177` |
| Tela | Base canônica no wizard e cor da pílula. `app/templates/escala/wizard_tipo_escala.html:56-61` · `app/templates/escala/_tipos_resultado.html:9-13` |

O juiz existente é `eh_turno_partido`, registrado em `core/juizes.py`. Vão circular superior a 120 minutos significa partido. `rotulo_do_desenho` compõe essa resposta com horário e jornada. `app/escala/servico_jornada.py:130-205` · `app/core/juizes.py:230`

O efeito financeiro efetivo nos 36 tipos está [nao verificado].

## 3. Menor trava pela MENOS-E-MAIS

Proponho **uma validação compartilhada na porta `cadastro_tipo.py`**, começando em `salvar_tipo`, imediatamente antes do `tipo.save()`, reutilizada na cópia, derivação e admin. Perguntar `eh_turno_partido_do_tipo(tipo)` sobre o candidato já preenchido. `app/escala/services/cadastro_tipo.py:302-309,376-449` · `CLAUDE.md:175-180`

A recusa deve atingir **contradições novas e evitáveis**. Para edição, cópia e derivação, considerar a classificação anterior do objeto de origem. A derivação também atende ajustes legítimos de horário e folga. `app/escala/services/escala_auto_executor.py:61-84`

Aviso proposto, usando a resposta existente do wizard. `app/escala/views_wizard.py:110-126`

> A base cadastrada diz turno partido, mas os horários descrevem jornada contínua. Confira a base e os horários.

**Cuidado:** uma trava absoluta impediria o cadastro legítimo de 6x1 noturno contínuo com base `turno_partido`. Existe teste que exige precisamente sua aceitação. `app/escala/tests/test_jm_derivado.py:77-85`

Também impediria edições legítimas de tipos antigos divergentes, pois o wizard mantém a base canônica travada. Preservar essas edições e apresentar o aviso. `app/templates/escala/wizard_tipo_escala.html:61`

A fatia terá zero reclassificação dos registros existentes. Alterar dados gravados de escala exige `!` do Ronald. `CLAUDE.md:189-192`

## 4. Dono

**INTERVALO-FILA-DO-OPUS**, aberta em 13/12. Já contém o problema de tipos antigos cuja edição é impedida por validação e um achado em `cadastro_tipo.py`. É o encaixe mais direto. `app/docs/BACKLOG.md:2950`

A MOTOR-LE-O-TURNO recebeu a divergência soma × desenho. A PAR-PELO-TURNO encerrou. `app/docs/BACKLOG.md:2538,3344`

## 5. RED primeiro e fatia

Casos de aceitação propostos:

- Vão de 120 minutos contínuo; 121 minutos partido; intervalo cruzando meia-noite de 60 minutos contínuo. `app/escala/servico_jornada.py:130-164`
- Recusa de nova contradição evitável nos dois sentidos.
- Preservação do noturno contínuo legítimo. `app/escala/tests/test_jm_derivado.py:77-85`
- Edição legítima de legado e preservação do canônico. `app/escala/tests/test_cadastro_tipo_service.py:63-79`
- Cópia, derivação e admin pela mesma validação, inclusive divergência herdada. `app/escala/services/cadastro_tipo.py:376-449`

**Arquivos previstos:** `cadastro_tipo.py`, `admin.py`, `views_wizard.py`, `wizard_tipo_escala.html` e testes existentes de cadastro. [nao verificado]

**Mão dupla** para esse recorte restrito à porta e apresentação. Se a implementação tocar `escala/models.py`, passa a mão única por hospedar juiz da família célula. `bin/mao_unica.py:31-34,199-237` · `app/core/juizes.py:192`

RED primeiro, sem alteração do motor, conforme `CLAUDE.md:171-180`. Nenhum teste executado; leitura exclusivamente. [nao verificado]

## 18/12 17:10 · sessao 72e53d85769b · APP-MENSAGENS-MSG-0 · construtor · origem=Code

Construção entregue. A seleção agora delega ao C8 quando existem duas ou mais cobranças. [justificativa.py:29](ponto/services/justificativa.py:29)

Os casos E1–E8 e os motivos esperados de RED estão documentados no [r.md](r.md:14), assim como os três mutantes:

- `e_recusa_sempre` — restaura a recusa.
- `e_menor_pk` — elege o menor pk.
- `e_transfere_vinculo` — permite transferir a justificativa pendente.

Os três diffs passaram em `git apply --check`. [r.md:43](r.md:43)

A execução dos REDs, da suíte e dos mutantes fica para certificação pelo Code e pelo opus. [nao verificado] [nao verificado]

Nenhum Django executado ou commit realizado. [nao verificado]

## 18/12 17:10 · sessao 0960c21365e7 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: isolar a falha da leitura de auditoria e selar o retorno falso com efeito persistido | onde: app/chamados/services/disputa_emissao.py:499

## 1. Contrato

O caminho normal da instrumentação está correto. As duas portas de nascimento convergem em `_sob_contrato`, que chama `_nascer`. O nascimento real grava a pergunta antes de escrever `pergunta_emitida`, enquanto o reuso retorna antes dessa escrita. O reate imediato passa pela porta existente do reconciliador. (`app/chamados/models.py:3438`, `:3450`, `:3468`, `:3666`, `:3685`, `app/chamados/services/disputa_emissao.py:490`)

| Desfecho | Destino no nascimento | Retorno | Falhou | Destino após reate | Materializada |
|---|---|---|---|---|---|
| Destino derivado | ID | — | — | — | — |
| Abertura direta órfã | null | — | — | — | — |
| C2 costura | null | true | false | ID | false |
| C1 carimba | null | true | false | null | true |
| Veto normal | null | false | false | null | false |
| Exceção do reate | null | null | true | null | false |

Fontes da matriz: `app/chamados/tests/test_emissao_reata_orfa.py:79`, `:123`, `:137`, `:151`, `:172` e `app/chamados/tests/test_porta_pergunta_identidade.py:178`.

### BLOQUEIA 1 — A leitura acrescentada pela auditoria pode desfazer um efeito legítimo do reate

A base somente relia a pergunta quando o reconciliador retornava verdadeiro. O diff torna a releitura incondicional, dentro do atomic do reate. (`app/chamados/services/disputa_emissao.py:497`, anexo `x_1_diff.patch`)

**Contraexemplo pelo produtor existente:**

1. O julgamento emite uma pergunta de dia trabalhado em competência entregue. Esse caminho continua permitido pela fábrica. (`app/chamados/services/fabrica_da_celula.py:214`, `:230`)
2. O reconciliador encontra um único chamado histórico. Tenta a costura sob a cerca, recebe o veto, registra a retenção e retorna `False`. (`app/chamados/reconciliador.py:1946`, `:2002`, `:2014`)
3. Na base, o retorno falso conserva a trilha da retenção. Na fatia, uma falha SQL no novo `refresh_from_db()` desfaz também essa retenção e produz um evento com `retorno=None`, embora a função tenha retornado `False`. (`app/chamados/reconciliador.py:509`, `app/chamados/services/disputa_emissao.py:498`, `:508`)

A observação introduziu uma condição adicional de rollback sobre um ato de negócio. A ocorrência desse erro em produção está [nao verificado].

O aval geral de estancar as órfãs continua pendente. O próprio teste da pré-adoção exige que a pergunta sobreviva órfã. O texto literal dos requisitos D1–D6 da fatia está [nao verificado]. (`app/chamados/tests/test_emissao_reata_orfa.py:137`, anexo `x_3_aval.txt:4`)

## 2. Quem escreve e quem lê

### Escritores e leitores das chaves

| Chave ou ação | Escritor | Leitor específico encontrado |
|---|---|---|
| `destino_no_nascimento` | `app/chamados/models.py:3696` | `app/chamados/tests/test_emissao_reata_orfa.py:62`, `test_porta_pergunta_identidade.py:191` |
| `retorno`, `falhou` | `app/chamados/services/disputa_emissao.py:504`, `:516` | `app/chamados/tests/test_emissao_reata_orfa.py:72` |
| `destino_apos_reate` | `app/chamados/services/disputa_emissao.py:505`, `:516` | `app/chamados/tests/test_emissao_reata_orfa.py:73` |
| `materializada_apos_reate` | `app/chamados/services/disputa_emissao.py:506`, `:517` | `app/chamados/tests/test_emissao_reata_orfa.py:74` |
| `pergunta_reate_na_emissao` | Dois ramos do mesmo emissor, `app/chamados/services/disputa_emissao.py:502`, `:514` | `app/chamados/tests/test_emissao_reata_orfa.py:55`, `test_porta_pergunta_identidade.py:188` |

A escrita física converge em `core.observ.evento`, inclusive pelo adaptador `registrar_log`. (`app/core/auditoria.py:17`, `app/core/observ.py:139`, `:152`)

### Consumidores abrangentes

| Consumidor | Efeito |
|---|---|
| Tela de auditoria | Acrescenta uma linha ao total e à janela de 500 registros. Mostra ação, descrição e ID. (`app/core/views.py:701`, `:722`, `app/templates/core/log_auditoria.html:54`) |
| `escritas_por_cron` | Conta mais uma linha por tentativa auditada, caso o ator esteja no conjunto consultado. A lista padrão de juízes por varredura está vazia na cópia. (`app/chamados/services/vigia_loop.py:79`, `:86`, `app/config/crons.py:2174`, `:2501`) |
| Foto E4B | Captura o JSON modificado e a linha complementar. Ambas entram na comparação de campos e alcance. (`app/chamados/services/foto_e4b.py:124`, `:258`, `:322`) |
| Raspagem da sombra | Trata recursivamente o JSON e conserva os IDs, booleanos e nulos. (`bin/sombra_regras_pessoais.py:36`, `:148`) |
| Censo das portas da tela | Conta ações extraídas de chamadas `registrar_log(request, ...)` nas views. (`app/core/portas_da_tela.py:150`, `:179`) |

**FILA 1 — Seletor da auditoria.** A ação nova aparece na listagem, mas está ausente das opções do seletor. Um operador consegue filtrá-la por GET explícito. (`app/core/models.py:285`, `app/core/views.py:705`, `:734`, `app/templates/core/log_auditoria.html:23`)

### Demais consumidores conferidos

Os filtros abaixo excluem a ação nova por modelo ou ação.

- Retratação, vitalidade e tranca: `app/chamados/juizes.py:308`, `:1491`, `:1513`, `:1532`, `app/chamados/services/carga_pergunta_viva.py:106`.
- Recusas, retenções e fechamento: `app/chamados/models.py:455`, `:1273`, `:1300`, `:3648`, `app/chamados/reconciliador.py:509`, `:529`, `app/chamados/services/materializacao.py:2573`.
- Histórico, canal, abertura do fio e transições: `app/chamados/services/historico.py:86`, `app/chamados/canal.py:35`, `app/chamados/views.py:619`, `app/chamados/services/verbos.py:304`, `vigia_loop.py:28`, `:114`, `trilha_reabertura.py:57`.
- Vínculos, regeneração, folgas e férias: `app/colaboradores/views.py:320`, `app/escala/services/vigencia_sem_trilha.py:57`, `regeneracao.py:58`, `app/escala/folgas.py:550`, `app/ferias/services.py:215`.
- Batidas, célula e competência: `app/ponto/services/retratar_humano.py:34`, `:59`, `:234`, `flip_batida.py:87`, `par_relampago_na_lista.py:30`, `:42`, `:55`, `veredito_celula.py:116`, `fechamento.py:73`, `app/ponto/portas/celula.py:1198`, `:1215`.
- Comandos e notificações: `app/chamados/management/commands/medir_ramo_slot_celula.py:172`, `:207`, `auditar_invariantes_chamados.py:125`, `app/ponto/management/commands/alertar_disputas_pendentes.py:94`, `batidas_retratadas_por_humano.py:40`, `rederivar_minutos_h06_comp11.py:159`, `app/api/views.py:1902`, `app/core/intake_conversa.py:116`.

O selo que conta `pergunta_emitida` continua contando uma linha por nascimento. Os selos de C7 que contam todas as linhas da pergunta usam inserção direta de estoque na fixture. (`app/chamados/tests/test_porta_pergunta_identidade.py:164`, `app/chamados/tests/test_c7_red_minimos.py:110`, `:231`, `:276`)

Falhas da suíte completa e consumidores externos à cópia [nao verificado]. [nao verificado]

## 3. Transação

| Situação | Resultado |
|---|---|
| Reate e releitura normais | Grava os efeitos do reate e a foto complementar. |
| INSERT da trilha de nascimento falha | Desfaz o INSERT de auditoria. A pergunta e o reate podem prosseguir. |
| INSERT da trilha do reate falha | Desfaz o INSERT de auditoria. Conserva os efeitos do reate. |
| Reconciliador levanta exceção | Desfaz os efeitos do reate. O nascimento sobrevive e a trilha de falha é tentada após o rollback. |
| Releitura após retorno falha | Desfaz o reate inteiro. É o bloqueio apontado acima. |
| Atomic externo posteriormente desfeito | Desfaz as gravações que ainda pertencem a ele, inclusive as trilhas. |

Fundamento: `app/chamados/models.py:3468`, `:3685`, `app/chamados/services/disputa_emissao.py:497`, `:514`, `app/core/observ.py:128`, `:139`, `:152`.

**FILA 2 — A proteção do escritor comum começa depois da resolução de autoria.**

A resolução de `request.user`, potencialmente preguiçosa e dependente do banco, ocorre antes do savepoint próprio da auditoria. Um erro SQL nessa preparação pode comprometer a transação envolvente mesmo sendo engolido. É uma fragilidade herdada do escritor comum. Os testes novos exercitam somente a falha do INSERT. (`app/core/observ.py:110`, `:117`, `:139`, `app/chamados/tests/test_emissao_reata_orfa.py:220`)

Uma ocorrência dessa falha especificamente na nova ação em produção está [nao verificado].

**FILA 3 — Foto de rollback fora de atomic externo.**

Sem atomic externo, `_sob_contrato` encerra sua transação antes do reate. Um segundo ato pode costurar a pergunta nesse intervalo. Se o reate original levantar posteriormente, o destino `None` fixado na trilha de falha pode divergir do banco. O rollback do primeiro reate não desfaz a escrita já confirmada pelo segundo ato. (`app/chamados/models.py:3468`, `app/chamados/services/disputa_emissao.py:490`, `:516`)

Os produtores principais passam pela emissão sob atomic e trava do colaborador. Um produtor efetivamente alcançando a janela concorrente em produção está [nao verificado]. (`app/chamados/services/disputa_emissao.py:702`, `:716`, `app/chamados/reconciliador.py:1604`)

## 4. Regra de negócio

O fluxo normal continua sendo:

`criar_ou_atualizar_disputa` → `gerar_perguntas_disputa` → `PerguntaDisputa.abrir` → `reatar_pergunta_orfa` → derivação, histórico, C1 ou C2.

Os juízes de costura, os vetos de emissão, o fechamento pelo C7 e as condições de push permanecem nas portas existentes. (`app/chamados/services/disputa_emissao.py:767`, `:778`, `app/chamados/reconciliador.py:1971`, `:2002`, `:1110`, `app/chamados/services/fio.py:1225`, `app/chamados/reconciliador.py:415`)

A alteração de comportamento comprovada está na borda de falha da releitura descrita no bloqueio 1. (`app/chamados/services/disputa_emissao.py:498`)

O contador I8 consulta perguntas vivas com destino nulo. A linha complementar de auditoria não reduz esse contador. (`app/chamados/management/commands/auditar_invariantes_chamados.py:864`)

## 5. Custo

Delta estático por pergunta, considerando o sucesso da escrita da trilha:

| Caminho | Operações adicionais de dados | Comandos SQL na transação |
|---|---:|---:|
| Nascimento com destino ou abertura direta | 0 | 0 |
| Reate verdadeiro | 1 INSERT | 3 |
| Reate falso | 1 SELECT + 1 INSERT | 4 |
| Reate com exceção | 1 INSERT | 3 |
| Reuso | 0 | 0 |

Os comandos adicionais incluem SAVEPOINT e RELEASE, ou BEGIN e COMMIT quando a auditoria é uma transação independente. (`app/chamados/services/disputa_emissao.py:498`, `:502`, `:514`, `app/core/observ.py:139`)

**Existe produção em lote.** `processar_cartorio` percorre colaboradores e células, chegando à fábrica de perguntas. O consumidor dos eventos de célula também percorre lotes por colaborador. (`app/ponto/management/commands/processar_cartorio.py:60`, `app/ponto/services/cartorio.py:1169`, `app/chamados/reconciliador.py:1608`)

A contagem efetiva de queries e o resultado do teto de chokepoint estão [nao verificado]. O selo existente mede esse teto por consultas capturadas. (`app/ponto/tests/test_selo_chokepoint_escrita.py:343`, `:384`)

## 6. Dinheiro e dado pessoal

O diff acrescenta operações de auditoria e leitura da pergunta. A validação que dispara a materialização continua pela porta existente. (`app/chamados/models.py:3696`, `app/chamados/services/disputa_emissao.py:498`, `app/chamados/services/validacao.py:705`)

- Minutos pagos, alterações de células e diferenças de TXT ou competência efetivamente exportada em produção [nao verificado].
- Os novos valores são IDs, booleanos e nulos. O ID do destino acrescenta uma relação identificável entre pergunta e chamado.
- A linha complementar também herda autoria e IP pelo mecanismo comum. A descrição é fixa e o JSON da falha contém somente os quatro campos declarados. (`app/chamados/services/disputa_emissao.py:502`, `:514`, `app/core/observ.py:112`, `:152`)

## 7. Selo

Os testes mordem principalmente pelo estado persistido, conteúdo estruturado, ordem e quantidade das linhas. A descrição literal também é conferida. (`app/chamados/tests/test_emissao_reata_orfa.py:57`, `:172`, `:213`)

O anexo x_4 informa controle verde com 25 testes, RED com nove falhas e os cinco mutantes mortos. (`x_4_red_mutantes.txt:1-7`, anexo fornecido) [nao verificado]

A fixture de C2 tem vínculo vigente, grade e protesto cobrante. C1 chama a porta real de lavratura e verifica o carimbo e a via efetivamente gravados. (`app/chamados/tests/test_emissao_reata_orfa.py:22`, `:37`, `:151`, `app/chamados/tests/_vinculo_do_dia.py:15`)

Há uma ressalva sobre C1. A fábrica ordinária recusa a emissão com célula concorde. A API pode carregar motivos calculados antes da batida e entregá-los à emissão depois dela. O encadeamento exato da fixture nesse produtor em produção está [nao verificado]. (`app/chamados/services/fabrica_da_celula.py:118`, `app/api/views.py:645`, `:661`, `:759`)

Os cinco mutantes fornecidos cobrem as alterações esperadas, mas deixam a nova releitura no retorno falso fora da mordida. (`app/chamados/tests/test_emissao_reata_orfa.py:137`, `:172`, `:213`)

## 8. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Nenhum introduzido. (`app/chamados/services/disputa_emissao.py:498`) |
| Segundo escritor | A auditoria converge no escritor existente. (`app/core/observ.py:152`) |
| Relógio fora da borda | O diff acrescenta o carimbo automático normal da auditoria. (`app/core/models.py:307`) |
| Derivação paralela | A foto normal lê o campo persistido. (`app/chamados/services/disputa_emissao.py:499`) |
| Selo sem mordida | Os mutantes fornecidos mordem. A falha específica da releitura permanece descoberta, conforme bloqueio 1. (`x_4_red_mutantes.txt:1-7`) |
| Ordem de trava | Nenhuma nova aquisição explícita. A janela sem atomic externo está na fila 3. (`app/chamados/services/disputa_emissao.py:497`) |
| Campo com dois significados | `retorno=None` pode significar também uma falha posterior ao retorno do reconciliador. Bloqueio 1. (`app/chamados/services/disputa_emissao.py:498`, `:516`) |
| Comentário falso | A garantia de isolamento da auditoria depende de onde ocorre a falha. Fila 2. (`app/chamados/services/disputa_emissao.py:500`, `app/core/observ.py:110`, `:139`) |

**Limite da certificação.** O diretório disponibilizado não contém metadados Git acessíveis. A identidade da base e a execução independente da suíte estão [nao verificado]. A conferência foi somente leitura, sem subagentes ou alterações de arquivo. Uma janela de leitura de testes excedeu a dieta solicitada (`app/chamados/tests/test_emissao_reata_orfa.py:111-250`).

## 18/12 17:09 · sessao 34628d8ae950 · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir x_2 e reconferir | onde: app/escala/tests/test_jm_derivado.py:77

**A. Conferência dos cinco itens**

1. **REMEDE/ACORDA:** REMEDE encerrada em 06/12. ACORDA pousada em `4f68724a8`, em 07/12 às 11:35. x_2 corrige o estado, mas atribui a prova ao BACKLOG, cuja linha ainda diz ABERTO. Cron documentado, funcionamento atual [nao verificado]. Isso não impede a retirada das RAIAS. `app/docs/RELATO.md:817`, `:1332`, `app/docs/BACKLOG.md:2394`, `app/docs/CRONS.md:33`.

2. **EV:** PAR encerrada. Os 36/242 tipos e 41 colaboradores constam no RELATO, com medida em produção [nao verificado]. Já existe o leitor `descreve_turno_partido`, mas a porta deliberadamente permite cadastrar noturno contínuo. A nova trava precisa preservar esse caso. x_2 ainda não demonstra como. `app/docs/BACKLOG.md:3340`, `app/docs/RELATO.md:4767`, `app/escala/services/cadastro_tipo.py:88`, `:303`, `app/escala/tests/test_jm_derivado.py:77`.

3. **CUSTO:** correto manter aberta. `_filho_vivo` existe e impede o disparo. As 0 ocorrências e os 885 agentes são [nao verificado]. A ausência de prova mantém o encerramento pendente. O efeito das 13:13 pertence à ACORDA-NA-PORTA-USO. `bin/disjuntor.py:589`, `:690`, `app/docs/RELATO.md:8926`, `:8986`.

4. **COMPETENCIA/PREVISTO:** a invalidação sem guarda existe. A guarda atual já pode ser consultada independentemente da INTERVALO. A O317 compartilha `fechamento.py`, exigindo verificar a interferência entre as alterações. A necessidade de esperar sua refatoração permanece [nao verificado]. O laudo citado em x_2 não foi fornecido. `app/ponto/services/fechamento.py:1932`, `:2019`, `:2210`, `app/docs/BACKLOG.md:1809`.

5. **LIMPEZA:** máquina anterior documentada. Os 886/490, o conteúdo de `seco4` e os scripts específicos são [nao verificado]. Isso impede certificar o lote, mas permite inventário seco. `app/docs/BACKLOG.md:2967`, `app/docs/RELATO.md:4567`, `:5171`.

**B. Escopo**

x_2 precisa explicitar os destinos dos saldos da ACORDA e do CUSTO na etapa 3 da ESMERIL. A promoção da LIMPEZA cabe para o inventário, preservando a ordem de construção e o `!` do ato. `app/docs/BACKLOG.md:2965`, `:2967`, `app/docs/PROMPTS.md:3883`, `[nao verificado]` quanto ao registro dos destinos.

**C. Leis**

MENOS-E-MAIS autoriza a validação na origem. A L-091 e o corte de 27/09 exigem preservar o cadastro noturno contínuo. A solução precisa respeitar ambos. Permanecem os PROIBIDOS da ordem viva e da PARADA 2. `CLAUDE.md:175`, `:191`, `app/docs/LEIS.md:126`, `app/docs/PROMPTS.md:166`, `app/docs/BACKLOG.md:2010`.

**D. PRONTO**

Verificável por RAIAS e BACKLOG coerentes, destino das fatias registrado, RED da nova validação com o noturno contínuo verde, conclusão fundamentada da PREVISTO e lista seca no RELATO. CUSTO só encerra com primeiro efeito real datado. `bin/tests/test_raias_viva.sh:68`, `app/escala/tests/test_jm_derivado.py:77`, `app/docs/BACKLOG.md:1533`, `.claude/skills/raias-e-pouso/SKILL.md:70`.

perguntas de lei: 0

## 18/12 17:09 · sessao ecc8a04430a0 · - · - · origem=Ronald (tmux)

**Dono proposto:** INTERVALO-FILA-DO-OPUS, aberta em 13/12, já trata validações em `TipoEscala.clean()`, edição de tipos antigos e `cadastro_tipo.py`. `app/docs/BACKLOG.md:2950`.

- MOTOR-LE-O-TURNO recebeu soma × desenho. O136 permanece viva para a decisão do motor pela geometria. `app/docs/BACKLOG.md:2538,1585`.
- TIPOESCALA-SEM-TRILHA e O74 estão fechadas. `app/docs/BACKLOG.md:873,1557`.

**Fatia:** `app/escala/models.py:356` e testes existentes. Mão única, pois `models.py` hospeda juiz da família célula/precedência. `app/core/juizes.py:190-200`, `bin/mao_unica.py:31-34,199-237`.

RED primeiro, conforme `CLAUDE.md:22-23,39-42`:

- Vão de 120 minutos contínuo, 121 minutos partido, intervalo 23:30–00:30 contínuo. `app/escala/servico_jornada.py:130-164`.
- Recusar contradição nova nos cadastros, preservando edição legítima de legado.
- Preservar o caso expressamente protegido de 6x1 noturno contínuo cuja base é `turno_partido`. A trava antiga já impedia esse cadastro. `app/escala/tests/test_jm_derivado.py:77-85`, `app/escala/services/cadastro_tipo.py:95-105`.
- Conferir cópia e derivação. A derivação atende ajustes A4/A7/FOLGA, portanto uma recusa indiscriminada de PK nova pode impedir operações legítimas. `app/escala/services/escala_auto_executor.py:61-84`.

MENOS-E-MAIS exige validação na origem e aviso simples. Alteração de dado gravado de escala exige `!`. `CLAUDE.md:175-180,189-192`.

## 18/12 17:09 · sessao 82c46ce00255 · O317 · leitura · origem=Code

RESUMO: achado | proximo: reduzir a fatia 2/2 a aviso, encerrar o redesenho sem pouso e registrar o limite da medida | onde: app/docs/CORTES.md:706

## 1. O que a sonda prova

| Competência | Pares fotografados | Colabs com alteração mensal ou diária | Minutos de diferença |
|---|---:|---:|---:|
| 10/2026 | 697 | 0 | 0 |
| 11/2026 | 653 | 0 | 0 |
| 12/2026 | 602 | 0 | 0 |
| **Total** | **1.952** | **0** | **0** |

Fonte: `x_1_medida.txt:4-7`.

A sonda comprova a estabilidade dos valores comparados em duas chamadas consecutivas ao escritor real, com relógio fixo, dentro do mesmo atomic por colaborador e rollback ao final. Foram 3.904 chamadas. `x_2_sonda.py:12,30-49`.

**Limites da prova:**

- Compara a primeira lavra com a segunda. A correção do gravado anterior à primeira permanece [nao verificado]. `x_2_sonda.py:30-35`.
- Compara 26 campos mensais e os campos numéricos da diária motor. Carimbos, trilha, pauta, oráculo e entrega de pedidos ficam fora da comparação. `app/ponto/portas/regen_exportada.py:77-84`, `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `x_2_sonda.py:13-17`.
- O contador `lavrados` verifica a existência das duas fotografias. A quantidade de escrituras efetivas retornada pelo escritor não é conferida. `x_2_sonda.py:33,38-40`.
- A incidência real de lavras redundantes, seu custo operacional e o impacto de alterações entre callbacks ou transações permanecem [nao verificado]. A sonda chama diretamente o escritor. `x_2_sonda.py:30-35`.

As fronteiras que a fatia 2/2 pretende compor existem efetivamente no código. A batida agenda o mensal, a lavra da célula também pode agendá-lo e o consumidor durável recalcula em seu próprio atomic. `app/ponto/registro_batida.py:269-277`, `app/ponto/portas/celula.py:1563-1577`, `app/chamados/reconciliador.py:1644-1656`.

### Existe produtor real capaz de tornar necessária a segunda lavra?

**Sim.** Há três testemunhas na cópia.

- **Feriado retroativo.** A tela grava o feriado. R10 exige que a segunda lavra incorpore HE100 de feriado, inicialmente zero. `app/core/views_config.py:60-86`, `app/chamados/tests/test_o317_b1_lavra_unica.py:509-529`.
- **Alteração do corte.** A tela da empresa chama `atualizar_empresa`. R11 muda o início de 21 para 20 e exige a retirada da diária pertencente à janela anterior. `app/colaboradores/views.py:574-579`, `app/colaboradores/services/estrutura.py:18-22`, `app/chamados/tests/test_o317_b1_lavra_unica.py:531-558`.
- **Alteração de CCT.** A tela real desliga a prorrogação noturna. R13 demonstra o gravado de 10,29 h permanecendo até que um novo pedido independente seja consumido, quando passa a 8 h. Suprimir essa nova lavra conservaria aproximadamente 137 minutos noturnos indevidos na fixture. `app/core/views_config.py:300-324`, `app/chamados/tests/test_o317_b1_lavra_unica.py:669-712`.

Há ainda um risco identificável na própria fatia 1/2 da cópia. A conferência da REGEN compara janela e feriados. Uma alteração interposta de CCT pode satisfazer essa conferência e provocar a supressão do callback da batida. A combinação é dedutível do código das portas reais. Sua ocorrência e extensão em produção estão [nao verificado]. `app/ponto/services/fechamento.py:636-645,2261-2264`, `app/core/views_config.py:300-324`.

**Nenhum caso de dinheiro final errado causado pela repetição das duas lavras foi demonstrado pelo dado fornecido.** Os casos acima mostram o perigo de eliminar lavras necessárias após fatos novos. `x_1_medida.txt:4-7`, `app/chamados/tests/test_o317_b1_lavra_unica.py:501-558,703-712`.

## 2. Decisão pela lei viva

**DECIDIDO PELA LEI LACO-MEDE-IMPACTO-1712-1530 e ENTRADA-DE-OBRA: REDUZIR a aviso e encerrar sem pouso o redesenho da fatia 2/2 | contestavel.** `app/docs/CORTES.md:706`, `CLAUDE.md:212-238`.

A medida disponível encontrou zero colaboradores com diferença financeira. A ENTRADA-DE-OBRA determina saída simples abaixo de dez colaboradores e sem dinheiro exportado errado. A ausência universal de erro em exportadas está [nao verificado]. O corte registra que nenhuma folha das competências 10 a 12 havia sido utilizada pelo DP em 17/12. `x_1_medida.txt:4-7`, `CLAUDE.md:233-238`, `app/docs/CORTES.md:714`.

A decisão encerra o redesenho pelo impacto demonstrado. Eventual ocorrência real de corrida financeira permanece como achado a medir pela sua causa, conforme a estratificação exigida para o LAÇO. `app/docs/CORTES.md:706,713`.

### Conferência dos avais

| Aval | Efeito |
|---|---|
| 19/10 — O323 | Autoriza o cadastro da prorrogação na tela e condiciona a relavra da 10. `x_4_avais.txt:1293` |
| 23/10 — O261-COL940-137166 | Vincula col549 ao passivo O317. `x_4_avais.txt:1394` |
| 23/10 — O261-COL549-O317 | Autoriza e registra aplicação pontual. `x_4_avais.txt:1395` |
| PAR-ENCERRA-1712-1430 | Entrega B1 à O317, antes da aplicação do passivo. `x_4_avais.txt:3966`, `app/docs/CORTES.md:701` |
| RETOMA-VAGA + COLHE-AUTO | Registra retomada da execução e dos trabalhos em curso. `x_4_avais.txt:3984` |
| O317-B11-1812-1020 | Escolhe o desenho A e condiciona a liberação do B3 à certificação. `x_4_avais.txt:3991` |
| O317-LAVRA-CELULA-1812-1100 | Separa a fatia 1/2, amplia a 2/2 à célula e exige censo de agendadores. Proíbe alteração financeira da exportada além da 1/2. `x_4_avais.txt:3993` |
| SOMBRA-O317-PASSA-1812-1630 | Prioriza a medida da O317 e aguarda seu número. `x_4_avais.txt:4015` |

Os avais posteriores definem desenho, escopo, ordem e autorização de pouso condicionada. A exigência da medida continua expressamente presente no último aval. Nenhum deles dispensa expressamente o limite de impacto. `x_4_avais.txt:3991,3993,4015`, `app/docs/CORTES.md:706`.

## 3. O que fica e o que se solta

- Fica a fatia 1/2, registrada como pousada em `797365f92`, árvore `ddc1df810`. `x_5_backlog.md:1`.
- Ficam as entregas financeiras devidas após fatos novos, inclusive os pedidos duráveis independentes. `app/chamados/reconciliador.py:1644-1656`, `app/chamados/tests/test_o317_b1_lavra_unica.py:703-712`.
- O contrato de redesenho fica como subsídio. A aplicação da ENTRADA-DE-OBRA determina registrar a saída simples no RELATO e BACKLOG e fechar a fatia. `CLAUDE.md:215-238`.

**Registro proposto:** O317 fatia 2/2 encerrada sem pouso pelo LAÇO. Medida de 1.952 pares, zero diferença mensal ou diária. Lista DP vazia para o fenômeno medido. Reentrada mediante impacto causal demonstrado. `x_1_medida.txt:4-7`, `app/docs/CORTES.md:706,713`.

**Destravamentos:**

- INTERVALO-PRE-ASSINALADO-CONTRATO pode recuperar a pista da sombra, conforme decisão do Codex prevista no último aval. `x_4_avais.txt:4015`.
- MOTOR-LE-O-TURNO e INTERVALO deixam de esperar a posição da O317 na ORDEM VIVA. `app/docs/BACKLOG.md:9,2010`.
- A trava do B1 sobre o passivo tem a fatia exportada registrada como pousada. A aplicação ainda exige seu aval próprio. `x_5_backlog.md:1`, `app/docs/BACKLOG.md:2010`.

## 4. Perguntas de lei

**Perguntas de lei: 0.** A decisão de reduzir está escrita. A fronteira de fatos novos permanece uma questão técnica do desenho, cuja resolução seria necessária na eventual reentrada da fatia. `app/docs/CORTES.md:706`, `CLAUDE.md:193-203`.

Conferência independente do hash e execução dos testes [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 18/12 17:08 · sessao 3ffe8a314c9a · - · - · origem=Ronald (tmux)

**`tipo_base` ainda participa de decisões de negócio.**

- **Motor e dinheiro:** `get_motor` consulta a base e corrige em execução o caso partido rotulado cujo vão é contínuo e cujas duas pontas estão declaradas. O caso inverso continua dependendo do mapa de bases. A classe escolhida determina o tratamento das pausas e o acesso ao juiz da ata. O fechamento consome esse cálculo. `app/ponto/motor_calculo_v2.py:3895–3996,3171–3187,607–617`; `app/ponto/services/fechamento.py:961–994,1216–1221`. Impacto financeiro nos 36 tipos [nao verificado].
- **Previsto e célula:** o cálculo direto lê vínculo, marcos e pausas. O DNA congela ciclo e marcos. Entretanto, a base comercial participa do padrão de feriado de novos vínculos, afetando indiretamente o previsto. `app/escala/utils.py:2417–2480`; `app/ponto/management/commands/gerar_celulas.py:73–112`; `app/escala/models.py:1041–1064,1516–1527`; `app/colaboradores/services/vinculo.py:317–328`.
- **Outros leitores:** a base comercial dispensa chamados de desvio; a base intermitente participa da seleção de rubrica. `app/chamados/detector_anomalias.py:167–177`; `app/ponto/calculador/regras.py:366–375,424–431`.
- **Apresentação:** wizard imprime base gravada e a pílula usa-a para cor. O texto da pílula já lê o desenho. `app/templates/escala/wizard_tipo_escala.html:19,56,61`; `app/templates/escala/_tipos_resultado.html:9–13`.
- **Juiz existente:** `eh_turno_partido_do_tipo` delega a `eh_turno_partido`, que responde verdadeiro para vão circular superior a 120 minutos. `rotulo_do_desenho` compõe essa resposta com cruzamento da meia-noite, faixa horária e jornada. `app/escala/servico_jornada.py:104–205`; `app/core/juizes.py:228–231`.

Uma recusa incondicional recriaria o impedimento cadastral de escalas noturnas contínuas 5x2/6x1, documentado na própria porta. A comparação deve observar o objeto final, pois `descreve_turno_partido` preenche campos ausentes pelo cadastro anterior ou pai. `app/escala/services/cadastro_tipo.py:95–115,303–309`; `app/escala/models.py:362–379`.

## 18/12 17:08 · sessao 1c3d805d6733 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: achado | proximo: reapontar a c12 no HEAD, liberar a INTERVALO da espera tecnica e manter serie com O317 por arquivos em comum | onde: app/docs/BACKLOG.md:1533

## Veredito

| Espera da PREVISTO | Classificação | Prova |
|---|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | **ORDEM** | A c12 protege a escrita do mensal. A INTERVALO altera o cálculo que alimenta esse escritor, cuja porta já existe. `app/ponto/services/fechamento.py:994` e `:1271`, anexo x4, §§ E–F. |
| O317 | **ARQUIVO-EM-COMUM** | Ambas alteram o fluxo do escritor mensal e as bordas da célula. As interfaces necessárias à guarda já existem. `app/ponto/services/fechamento.py:648` e `:1106`, `app/ponto/portas/celula.py:118` e `:617`. |

Identifiquei **zero dependências de código obrigatórias** nos dois contratos fornecidos. A compilação e a certificação das candidatas integradas permanecem [nao verificado].

## 1. Censo da c12 no HEAD

Superfícies utilizadas pelo desenho x1, §4, comuns à análise das duas esperas.

| Superfície | Funções e campos no HEAD |
|---|---|
| Identidade do mensal | `FechamentoMensal`, chave colaborador/mês/ano, `previsto_em`, `derivado_em`, `atualizado_em`, status e aprovação. `app/ponto/models.py:403`, `:458`, `:469`, `:476`, `:484`, `:490`. |
| Guarda e serialização | `GUARDA_COMPETENCIA`, `empresas_com_competencia_guardada`, `competencia_entregue`, `travar_entrega`, `exigir_entrega_travada`, `trava_na_ordem`. `app/ponto/services/fechamento.py:39`, `:1932`, `app/folha/export.py:599`, `:650`, `:668`, `app/chamados/models.py:3239`. |
| Competência e cadastro | `competencias_do_fato`, `competencia_do_fato`, `corte_da_empresa`, `janela_atual`, `Colaborador.empresa_id` e `Empresa.dia_inicio_competencia`. `app/ponto/services/fechamento.py:1962`, `:1991`, `app/ponto/janelas.py:48`, `:72`, `app/colaboradores/models.py:46`. |
| Escritores do mensal | `recalcular_fechamento_mes`, `invalidar_previsto`, `invalidar_fechamento`, `aprovar`, `aprovar_lote`, `reabrir`, `reabrir_lote`, `reabrir_periodo`, `restaurar_fechamento`, `_repor_previsto_da_regen`. `app/ponto/services/fechamento.py:648`, `:2019`, `:2028`, `:1645`, `:1633`, `:1681`, `:1676`, `:1803`, `:1710`, `:1698`. |
| Produtores do previsto | Sinal `_ec_invalida_previsto`, operações de vínculo, calendário de folga, encerramento, feriado, retroatividade e ajuste automático. `app/escala/signals.py:137`, `app/colaboradores/services/vinculo.py:191`, `:199`, `:478`, `:854`, `:897`, `:1002`, `:1012`, `:1140`, `:1157`. |
| Produtores do derivado | `_acordar_projecao`, aprovação e materialização de justificativa, lote e `invalidar_mensal_da_frota`. `app/ponto/services/ausencia.py:192`, `:233`, `app/ponto/services/justificativa.py:242`, `:573`, `app/ponto/views.py:1883`, `app/ponto/portas/celula.py:118`. |
| Frota | `salvar_tipo`, propagação corrente e futura, callback pós-commit. `app/escala/services/cadastro_tipo.py:143`, `:334`, `:353`, `:362`, `:370`, `app/ponto/portas/celula.py:617`, `:626`. |
| Autoridade da FK e corte | Edição, transferência, vinculação de posto, reativação, `atualizar_empresa` e `EmpresaAdmin`. `app/colaboradores/views.py:372`, `:1431`, `:1490`, `:1515`, `app/colaboradores/services/colaborador.py:152`, `:184`, `app/colaboradores/services/estrutura.py:18`, `app/colaboradores/admin.py:8`. |
| Entrega e provas | POST de TXT, `regerar_txt_dominio`, REGEN nominal, foto E4B, hash e leitura de prontidão. `app/folha/views.py:135`, `:221`, `app/folha/management/commands/regerar_txt_dominio.py:67`, `app/ponto/portas/regen_exportada.py:111`, `:173`, `app/chamados/services/foto_e4b.py:301`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `app/folha/export.py:1221`. |

O PRONTO continua sendo impedir qualquer escrita genérica em mensal guardado, preservando a exceção nominal pela REGEN e o hash da 09 após edição de vínculo. `app/docs/BACKLOG.md:1533`.

## 2. INTERVALO-PRE-ASSINALADO-CONTRATO

**Classificação: ORDEM.**

### Cruzamento e dependência

O contrato x4 propõe:

- Acrescentar `contexto` à assinatura de `periodos_do_dia`, publicar os valores financeiros por pausa e período e congelar a duração no DNA. As interfaces atuais estão em `app/ponto/juiz_batida.py:225`, `:430` e `app/ponto/management/commands/gerar_celulas.py:111`.
- Migrar as decisões do motor, geometria, realizado, emissão de perguntas e leitores financeiros. O resultado já chega ao mensal pelas rubricas e pela grade. `app/ponto/services/fechamento.py:994`, `:1271`, `:1286`.
- Preservar as portas de publicação do fechamento e da diária, conforme x4, §F. `app/ponto/services/fechamento.py:1417`, `app/ponto/services/dia_pago.py:160`.

A c12 precisa da identidade do mensal, K6, corte e travas, todos presentes no HEAD. Seu veto pode ser decidido independentemente do valor da intrajornada. `app/ponto/services/fechamento.py:1932`, `app/folha/export.py:599`, `:650`, `app/ponto/janelas.py:48`.

O cruzamento em `folha/export.py` também tem funções distintas. A INTERVALO consome `periodos_do_dia` em `_furo_so_da_pausa`, enquanto a c12 reutiliza a autoridade de entrega e sua trava. `app/folha/export.py:1292`, `:1330`, `:599`, `:668`.

O perímetro de edição declarado em x4, §§ E–F, não demonstra arquivo de escrita obrigatoriamente comum com a c12. Um eventual cruzamento do patch efetivo está [nao verificado].

### Se a c12 pousar antes

- A guarda pode impedir os invalidadores de alterarem a 09, independentemente da versão do cálculo da pausa. `app/ponto/services/fechamento.py:2019`, `:2067`.
- Permanece temporariamente a apuração antiga nas competências elegíveis, inclusive o defeito F7c documentado na bateria. `app/ponto/tests/test_o280_bateria_da_lei.py:2086`.
- A INTERVALO terá de certificar sua correção sobre a nova base, preservando os vetos do escritor mensal. Necessidade de refazer a interface do juiz por causa da c12 [nao verificado]. `app/ponto/services/fechamento.py:1106`.

### Se a c12 pousar depois

A INTERVALO pode corrigir o cálculo, enquanto os invalidadores continuam capazes de derrubar os carimbos de mensais guardados até o pouso da c12. `app/ponto/services/fechamento.py:2023`, `:2072`.

Uma nova janela de gravado errado causada especificamente pela inversão da ordem está [nao verificado].

## 3. O317

**Classificação: ARQUIVO-EM-COMUM.**

### Cruzamento e dependência

| Sítio comum | Cruzamento contratual |
|---|---|
| `fechamento.py` | C12 protege a autorização da escrita. O317 reúne pedidos antes de `recalcular_fechamento_mes`, modifica a conclusão da lavra e o despacho síncrono/diferido. `app/ponto/services/fechamento.py:648`, `:1106`, `:1563`, `:2210`. |
| `celula.py` | C12 estabiliza empresa e competência da frota. O317 reorganiza callbacks, pedidos duráveis e baixa financeira. `app/ponto/portas/celula.py:118`, `:617`, `:1517`. |
| REGEN | C12 preserva a escrita nominal autorizada. O317 reorganiza a composição da regeneração geral e a conclusão financeira. `app/ponto/portas/regen_exportada.py:111`, `:186`, `:284`. |
| E4B e Plano | C12 depende da ordem de travas e da preservação do gravado. O317 modifica quando a lavra termina relativamente à foto e à pauta. `app/chamados/services/foto_e4b.py:77`, `:301`, `app/escala/views_plano_folgas.py:117`, `app/escala/folgas.py:841`. |

A composição futura da O317 ainda está em desenho. O HEAD já possui `EfeitoMensalDeUmDia`, `lavras_completas`, `recalcular_por_evento` e `_colaborador_do_evento_travado`. `app/ponto/services/efeito_mensal.py:6`, `app/ponto/services/fechamento.py:653`, `:2210`, `:2314`.

O contrato x5, §§ 1–2, prevê reorganizar essas interfaces e retirar a fotografia de lavras anteriores. O escritor e as travas usados pela c12 já existem. `app/ponto/services/fechamento.py:627`, `:636`, `:1106`, `app/folha/export.py:599`.

Nenhum símbolo novo da composição da O317 aparece como requisito dos REDs da c12 no desenho x1. A dependência de resultado entre as obras permanece [nao verificado].

### Se a c12 pousar antes

A O317 terá de integrar seu novo agrupamento às bordas já protegidas, respeitando Empresa → Colaborador, a releitura da competência e o veto antes da escritura. Haverá trabalho de integração no escritor e nos callbacks compartilhados. `app/ponto/services/fechamento.py:1106`, `:2314`, `app/ponto/portas/celula.py:617`.

O defeito das lavras duplicadas continua sujeito à O317 durante esse intervalo. `app/docs/BACKLOG.md:1809`.

### Se a c12 pousar depois

Será necessário recensear as bordas criadas pelo agrupamento da O317 e adaptar o desenho D à nova aquisição de travas. Enquanto isso, continuam abertas as escritas diretas dos invalidadores atuais. `app/ponto/services/fechamento.py:2019`, `:2067`, `:2072`.

**Ressalva importante.** O contrato x5, §§ 1.6 e 6, ainda tem uma lacuna sobre fato novo silencioso depois da REGEN síncrona. Sua resolução pode ampliar o escopo para produtores que hoje apenas invalidam. O x3 registra essa pendência em `x_3_proximo_o317.md:2`. A materialização dessa dependência futura está [nao verificado].

## 4. Origem das duas esperas

| Registro | Evidência |
|---|---|
| 17/12 09:58 | Primeira justificativa encontrada para serializar a c12. Seis outras obras tinham arquivos em voo que seu desenho alteraria. `app/docs/RELATO.md:8729`. |
| 17/12 10:52 | A c12 esperava especificamente o escritor que a PAR deixaria. `app/docs/RELATO.md:8807`. |
| 17/12 14:35 | Retirada da espera pela PAR. O save inteiro de `aprovar` passa ao dono do B8. Permanecem DESLIGADO e FOLHA. `app/docs/CORTES.md:702`, `app/docs/BACKLOG.md:1533`. |
| 18/12 08:15 | **Primeiro registro explícito disponível de ambas as esperas**, INTERVALO e O317, na instrução de construir a c12 com as três obras no ar. `x_2_proximo_previsto.md:2`. |
| 18/12 12:50 | DESLIGADO registrado como pousado, mantendo as duas esperas. `x_2_proximo_previsto.md:1`. |

**Motivo da espera pela INTERVALO:** a instrução de sequência está no PROXIMO. Justificativa técnica específica [nao verificado]. A regra vigente permite construção paralela sem arquivo tocado em comum. `app/docs/PISTA.md:48`.

**Motivo da espera pela O317:** a justificativa específica da anotação de 18/12 está [nao verificado]. O cruzamento técnico sustenta a série pela mesma regra de arquivos comuns. `app/docs/PISTA.md:48`, `app/ponto/services/fechamento.py:648`, `app/ponto/portas/celula.py:617`.

A ORDEM VIVA coloca O317 antes de INTERVALO, sem estabelecer nominalmente a dependência da PREVISTO por ambas. `app/docs/BACKLOG.md:9`, `:2010`.

## 5. O desenho c12 ainda casa com o HEAD?

**A finalidade permanece válida. O desenho precisa de atualização.** `app/docs/BACKLOG.md:1533`.

| Referência antiga do x1 | Situação no HEAD |
|---|---|
| `fechamento.py:1960` — `invalidar_previsto` | Agora `app/ponto/services/fechamento.py:2019`. Continua sem guarda. |
| `fechamento.py:2006` — `invalidar_fechamento` | Agora `app/ponto/services/fechamento.py:2028`. Mantém savepoints por competência e escrita sem K6. |
| `fechamento.py:1602` — aprovação inteira | Agora `app/ponto/services/fechamento.py:1645`. Competência livre usa UPDATE restrito, entregue ainda usa save inteiro em `:1655`. |
| `fechamento.py:1084` — guarda do recálculo | Agora `app/ponto/services/fechamento.py:1106`. Já possui trava de Empresa, Colaborador e releitura da FK. |
| `fechamento.py:1165` — nascimento do mensal | Agora `app/ponto/services/fechamento.py:1192`, `:1198`. |
| `fechamento.py:1738` — reabertura do período | Agora `app/ponto/services/fechamento.py:1803`. Continua escrevendo o período e o mensal. |
| `desligamento.py:171` — save inteiro | O desligamento efetivo agora grava campos específicos em `app/colaboradores/services/desligamento.py:230`. A reativação ainda passa por save inteiro em `app/colaboradores/services/colaborador.py:200`. |

O arquivo `app/ponto/tests/test_previsto_zerado_sem_guarda.py`, citado pelo desenho, não foi encontrado na cópia. Sua reaplicação e execução estão [nao verificado].

## Limites da leitura

- O dano conhecido permanece o registro dos dois mensais da 09, col612 e col935. Ocorrência das demais corridas e dinheiro exportado errado [nao verificado]. `app/docs/BACKLOG.md:1533`.
- Identidade Git do hash informado [nao verificado]. A cópia não contém `.git`.
- Primeira anotação global anterior ao PROXIMO fornecido [nao verificado]. O histórico registra inclusive uma recuperação de PROXIMOs sobrescritos. `app/docs/RELATO.md:2778`.
- REDs, mutantes, grafo de travas executado, impacto em produção e patches futuros [nao verificado].

Leitura sem criação, edição ou exclusão de arquivos. Um explorer solicitou uma janela de 129 linhas com saída limitada às primeiras 120.

## 18/12 17:08 · sessao 40f632be18df · - · - · origem=Ronald (tmux)

**Achado** — as cinco portas aceitam a contradição geométrica. Há uma validação diferente, que recusa a base comercial em turno atravessando meia-noite ou ciclo 12x36/24x48. `app/escala/models.py:362-381`

- Criar e editar pelo wizard chamam `salvar_tipo`, que herda/define a base ao criar, preserva-a ao editar e salva sem confrontar o desenho. `app/escala/views_wizard.py:98-112`, `app/escala/services/cadastro_tipo.py:154-184,302-309`.
- Copiar replica horários e base. `app/escala/services/cadastro_tipo.py:391-412`.
- Derivar clona e sobrescreve os ajustes recebidos. `app/escala/services/cadastro_tipo.py:425-449`.
- Admin deriva `intervalo_modo` e delega a gravação. `app/escala/admin.py:8-28`, `app/escala/services/cadastro_tipo.py:376-384`.
- Todos convergem em `TipoEscala.save` → `full_clean` → `_validar_turno_padrao`. `app/escala/models.py:934-935,356-360,791-796`.

A origem comum para validação é `_validar_turno_padrao`, perguntando ao juiz existente `eh_turno_partido_do_tipo` sobre o objeto efetivamente preenchido. Um vão maior que 120 minutos caracteriza partido. `app/escala/servico_jornada.py:114,130-164`.

**A trava precisa preservar dois casos** — edição de legado cujo canônico está travado e criação noturna contínua cuja base atualmente exigida é `turno_partido`. A guarda absoluta anterior foi removida precisamente por impedir 5x2/6x1 noturno. `app/templates/escala/wizard_tipo_escala.html:61`, `app/escala/services/cadastro_tipo.py:95-102`, `app/escala/tests/test_jm_derivado.py:77-85`.

Proposta de aviso aproveitando `resposta_acao`, com `tipo='aviso'` quando a edição legítima deve prosseguir. `app/core/respostas.py:151-178`

> A base cadastrada diz turno partido, mas os horários descrevem uma jornada contínua.

Recusar contradição nova quando houver escolha compatível. Preservar o legado, o noturno legítimo e a base gravada. Alterar automaticamente a base teria efeito potencial no padrão de trabalho em feriado. `app/escala/models.py:1040-1064`

Casos RED propostos — contradição nos dois sentidos, 120/121 minutos, ausência e remoção de intervalo, noturno, edição antiga, pai herdado, cópia, derivação e admin. Aproveitar `app/escala/tests/test_jm_derivado.py:55-85`, `test_cadastro_tipo_service.py:63-79,101-115`, `test_wizard_sob_pai.py:32-45`, `test_intervalo_piso_art71_cadastro.py:294-351,576-659`.

## 18/12 17:07 · sessao aff87ab8ab0e · - · - · origem=Ronald (tmux)

**O317 — ARQUIVO-EM-COMUM.** A c12 pode implementar a guarda com as interfaces existentes. A O317 redesenha a composição dos pedidos anteriores ao escritor mensal, preservando os vetos, a ordem Empresa → Colaborador e as fronteiras síncronas. `app/folha/export.py:599,650`; `app/ponto/services/fechamento.py:648,1106,2314`; `x_5_contrato_o317.md`, §§1.2–1.5.

- A c12 altera invalidadores sem guarda existentes em `app/ponto/services/fechamento.py:2019,2028`, a frota em `app/ponto/portas/celula.py:118,617`, além das portas administrativas e de cadastro. A O317 modifica o despacho e a conclusão das lavras no mesmo arquivo de fechamento, em `app/ponto/services/fechamento.py:648,1563,2210,2291,2314`, e os callbacks compartilhados em `app/ponto/portas/celula.py:567,617,1400`.
- Pousando primeiro a c12, a O317 precisará integrar sua composição aos vetos e às travas atualizados. Pousando primeiro a O317, a c12 precisará recensear as novas bordas do agrupamento. Até a instalação da guarda dos invalidadores, permanece a janela existente de alteração indevida dos carimbos. `app/ponto/services/fechamento.py:2019–2025,2067–2072`. Quebra ou dano novo inevitável pela inversão da ordem [nao verificado].
- Primeira espera nominal encontrada em `x_2_proximo_previsto.md:2`, em 18/12 às 08:15, reiterada na linha 1. O antecedente de arquivos em voo aparece em `app/docs/RELATO.md:8729`, e a espera pelo escritor da PAR aparece na linha 8807. A transferência do B1 à O317 aparece em `app/docs/CORTES.md:701`. A regra de série por arquivo comum está em `app/docs/PISTA.md:48–52`. Motivo específico contemporâneo da espera nominal pela O317 [nao verificado].
- A c12 precisa ser atualizada para o conteúdo da cópia. `aprovar` já separa competência entregue, com `save()` inteiro, da livre, com `update()` restrito. `app/ponto/services/fechamento.py:1645–1673`. Os invalidadores migraram para as linhas 2019 e 2028. O arquivo de testes da c11 citado pelo desenho não foi localizado.
- A O317 também descreve uma candidata diferente da cópia. `EfeitoMensalDeUmDia` ainda é um `NamedTuple` simples em `app/ponto/services/efeito_mensal.py:6–12`. As estruturas mais amplas mencionadas no contrato e o teste R38 não foram localizados. O agrupamento futuro e a resolução do fato novo silencioso permanecem [nao verificado].

Identidade do hash Git, execução dos REDs, impacto em produção e integração das candidatas [nao verificado].

## 18/12 17:07 · sessao 9fe2a483694e · - · - · origem=Ronald (tmux)

**Histórico das esperas**

- O primeiro registro explícito disponível para ambas as esperas é `x_2_proximo_previsto.md:2`, de 18/12 às 08:15, com a instrução de construir a c12 sobre a main com as três obras no ar. A anotação das 12:50 mantém INTERVALO e O317 (`x_2_proximo_previsto.md:1`). A motivação específica da inclusão das duas está [nao verificado].
- A espera anterior da c12 por seis obras era explicitamente por arquivos em comum, segundo `app/docs/RELATO.md:8729`. O critério formal está em `.claude/skills/raias-e-pouso/SKILL.md:36`.
- `app/docs/BACKLOG.md:1533` ainda registra as travas de 17/12 por PAR, DESLIGADO e FOLHA. `app/docs/CORTES.md:702` elimina PAR, transfere o save inteiro de aprovar para B8 e mantém as demais travas. A O317 e INTERVALO estão ordenadas em `app/docs/BACKLOG.md:9` e `:2010`, sem dependência nominal da PREVISTO.
- A data da primeira anotação global está [nao verificado]. PROXIMO não está na cópia e `app/docs/RELATO.md:2778` documenta sobrescrita e recuperação de históricos anteriores. Git indisponível nesta cópia [nao verificado].

**Drift comprovado do desenho c12**

| Sítio | HEAD |
|---|---|
| Guarda do recálculo | `app/ponto/services/fechamento.py:1106–1137` |
| Nascimento do mensal | `app/ponto/services/fechamento.py:1192–1198` |
| Escrita dos carimbos e recálculo | `app/ponto/services/fechamento.py:1356–1372`, `:1390–1397`, `:1413–1447` |
| Aprovação | `app/ponto/services/fechamento.py:1645–1674` |
| Reabertura | `app/ponto/services/fechamento.py:1676–1687`, `:1803–1823` |
| REGEN e restauração | `app/ponto/services/fechamento.py:1698`, `:1710` |
| K6 e invalidadores | `app/ponto/services/fechamento.py:1932`, `:2019–2025`, `:2028–2082` |

A aprovação agora tem `UPDATE` restrito em competência livre e `save()` inteiro em entregue. A c12 ainda deve vetar a guardada, conforme seu PRONTO. `app/ponto/services/fechamento.py:1651–1674`, `app/docs/BACKLOG.md:1533`.

DESLIGADO adquiriu travas e releitura de donos (`app/colaboradores/services/desligamento.py:137–185`). O desligamento efetivo agora chama `gravar(... 'situacao' ...)`, eliminando aquela escrita inadvertida de FK (`:230`). A reativação continua usando save inteiro (`:315–328`, `app/colaboradores/services/colaborador.py:184–200`). Editar, transferir e vincular posto também continuam passando por `salvar_inteiro` (`app/colaboradores/views.py:1457–1460`, `:1507–1516`, `:372–377`).

O contrato O317 refere-se a uma candidata intermediária. HEAD contém `EfeitoMensalDeUmDia` (`app/ponto/services/efeito_mensal.py:6`), `_feriados_da_lavra` e `_insumos_da_lavra_conferem` (`app/ponto/services/fechamento.py:627`, `:636`), além de `lavras_completas` (`:653`, `:1563`). As linhas citadas pelos anexos precisam de reapontamento.

O teste c11 `test_previsto_zerado_sem_guarda.py` não foi encontrado na cópia. Execução dos testes, mutantes e identidade Git [nao verificado]. [nao verificado]

## 18/12 17:06 · sessao 12a6f2bfbe95 · - · - · origem=Ronald (tmux)

**INTERVALO-PRE-ASSINALADO-CONTRATO — ORDEM.**

- A c12 protege a autorização e a persistência do mensal. O INTERVALO altera o cálculo que fornece os resultados ao mensal, preservando as portas de publicação. O HEAD já recebe o resultado do motor, apura rubricas e grade e grava os carimbos. `app/ponto/services/fechamento.py:413,994,1271,1286,1359,1396,1446`; anexo x4, §§ E–F.
- A nova assinatura com `contexto`, os campos financeiros por pausa e a duração congelada no DNA pertencem ao INTERVALO. Nenhum deles é requerido pelo desenho c12. `app/ponto/juiz_batida.py:225,430`; `app/ponto/management/commands/gerar_celulas.py:105`; anexos x1 §4 e x4 §D.
- A c12 pode pousar antes, protegendo as guardadas enquanto permanece vigente a apuração legada, inclusive o defeito F7c. O INTERVALO deve preservar a guarda e certificar seus casos sobre a base resultante. Uma janela adicional de corrupção causada pela inversão dessa ordem está [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:2086`; `app/ponto/services/fechamento.py:1107,1138`; anexo x4 PRONTO.
- A regra de raia exige arquivo tocado em comum para impedir construção paralela. O contrato INTERVALO descreve fechamento e exportação como consumidores/portas preservadas, sem alteração explícita nesses sítios. Um cruzamento no patch real permanece [nao verificado]. `app/docs/PISTA.md:48`; anexo x4 §§ E–F.
- Primeira espera explícita disponível: anexo `x_2_proximo_previsto.md:2`, 18/12 08:15. O registro diz que a c12 será construída com as três obras no ar, sem justificar dependência técnica. O HEAD ainda registra outras esperas em `app/docs/BACKLOG.md:1533`. O motivo anterior documentado de arquivos em voo refere-se a seis outras obras. `app/docs/RELATO.md:8729`; `app/docs/CORTES.md:702`.
- O desenho necessita remapeamento. `invalidar_previsto` agora está em `app/ponto/services/fechamento.py:2019`, `invalidar_fechamento` em `:2028`, `aprovar` em `:1645`, `reabrir_periodo` em `:1803`. `aprovar` já possui UPDATE restrito para a competência livre e mantém save completo para a entregue, em `:1651–1666`. O arquivo de testes c11 citado pelo anexo está ausente na cópia.

Identidade Git, execução dos REDs, patch futuro do INTERVALO e impacto real em produção [nao verificado].

## 18/12 17:04 · sessao 27d85a8b73b0 · B3-SOLTA-INSTAVEL · leitura · origem=Code

RESUMO: achado | proximo: baratear o B3 no proprio selo, com bateria serial e teto de 300 s | onde: app/docs/PROMPTS.md:3983

## 1. Leis, cortes e avais vigentes

O aval decisivo é de **18/12 às 01:20**, CURAS-PELO-OPUS-1812-0120. Ele autoriza as curas do B3 e do censo antes da PETREA e responde expressamente sobre o teto. `app/docs/PROMPTS.md:3983`.

| Fonte | Texto e consequência |
|---|---|
| LEI-AKITA | “Custo de tempo nunca e' argumento.” Exige cura na origem, RED primeiro, medição pela função real e escopo literal do aval. `CLAUDE.md:11-33` |
| L-009 | Pré-aprovação cobre “ROTINA, nunca CONTORNO”. Pular prova exige autorização. `app/docs/LEIS.md:67` |
| L-070 | Selo com mock ou afirmação sobre saída precisa de caso que morda. `app/docs/LEIS.md:99` |
| L-074 | Um run por banco de teste e veredito pelo rc do processo. Trata do banco e do veredito, sem estabelecer duração da bateria de host. `app/docs/LEIS.md:103` |
| L-105 | Raia com suite verde pousa. Instrumento tem pouso próprio. `app/docs/LEIS.md:133` |
| TETO-HOST-1212-0715 | Permitia temporariamente três selos cortados exclusivamente por tempo, exigindo prova integral separada no SHA do pouso. Expirou, no máximo, em 15/12 às 07:15. `app/docs/CORTES.md:691` |
| TETO-HOST-ESCOPO-1212-0820 | Esclareceu que a proibição anterior incidia sobre o teto. Outras curas no executor podiam seguir seu rito. `app/docs/CORTES.md:694` |
| SELO-SO-QUANDO-MUDA-1212-0840 | Bateria completa na volta quando o diff toca `bin/`, `.claude/`, `CLAUDE.md` ou `app/docs/`. Proíbe mudar teto, apagar ou pular selo e mudar a bateria do pouso. `app/docs/CORTES.md:695` |
| SELOS-LENTOS-TETO-1312-1115 | Exceção de 420 s exclusiva do censo. Os demais ficam em 300 s. Proíbe amostrar ou pular casos e mutantes. `app/docs/BACKLOG.md:1527`, `app/docs/PROMPTS.md:3873` |
| CURAS-PELO-OPUS-1812-0120 | “Proibido: aumentar teto, tirar selo da bateria, afrouxar assercao dos mutantes.” O censo retorna a 300 s quando houver folga medida. `app/docs/PROMPTS.md:3983` |

### Paralelismo e duração da bateria

O FOCO-PRODUTO-V2 determina literalmente:

> “na VM, uma bateria de selos de host por vez”

Também exige medir selo lento sem outra bateria concorrente e usar pista disponível para a suite que puder ir para ela. `app/docs/PROMPTS.md:3870`, `app/docs/BACKLOG.md:3328`.

A moratória de ferramentas terminou com o comboio. O limite de concorrência é um item distinto, sem prazo declarado, e continuava sendo aplicado em 18/12. `app/docs/RELATO.md:4549`, `app/docs/RELATO.md:9745`.

O paralelo de 1 a 8 da suite refere-se ao Django. O teto de seis itens independentes depende de CPU, load e health medidos. Nenhum dos dois estabelece autorização para executar baterias de host simultâneas. `.claude/skills/suite-e-pistas/SKILL.md:19-27`, `CLAUDE.md:288-289`.

Não encontrei duração máxima total escrita para a bateria. O executor estabelece um teto individual dentro do laço serial; o orçamento total da bateria como obrigação de lei permanece [nao verificado]. `bin/suite_impacto_host.sh:16-65`.

O MUTANTE-SO-NO-FIM altera quando rodam os mutantes do recorte da obra. A lista de mutantes de cada selo e o portão continuam devidos. `app/docs/CORTES.md:709`, `app/docs/PROMPTS.md:3983`.

## 2. Quem depende do teto

| Consumidor | Efeito do corte |
|---|---|
| Bateria de host | Executa `test_*.sh` em série. Timeout comprovado pelo rc 124/137 e stderr próprio produz `VOLTA_INFRA`, rc 71. Interrompe a bateria imediatamente. `bin/suite_impacto_host.sh:16-60` |
| Volta intermediária | A bateria entra conforme os caminhos tocados. Rc 71 interrompe a seleção antes das labels Django e é propagado pela volta. `bin/suite_impacto.py:199-217,289-312`, `bin/suite.sh:256-277`, `bin/volta_intermediaria.sh:16-33,68-72` |
| Inteira pre-opus e pouso | Pela porta da volta, a bateria completa precede a suite. Corte impede a suite de começar e produz infra quando Ruff está verde. A chamada direta da suite Django tem caminho próprio. `bin/volta_intermediaria.sh:73-103`, `bin/suite.sh:256-277` |
| Pre-push | Executa selos específicos e sua própria suite. O teto de `selos_host` não é aplicado diretamente. `bin/pre-push.sh:14-38,159-200` |
| Régua | Executa a pasta de selos serialmente por chamadas diretas a Bash, sem aquele teto. Rc diferente de zero interrompe antes da suite e do novo carimbo. `bin/regua.sh:138-145,196-206` |
| Deploy | Executa seus próprios portões, incluindo o selo de reciclagem. A dependência do teto é indireta, pelo rito de certificação anterior ao pouso. `bin/deploy.sh:284-296,404`, `CLAUDE.md:171-174` |

**A a9 está coerente com o código.** O anexo apresenta `VOLTA_INFRA`, rc 71 e `labels=0`. As 67 mortes impressas são prova parcial da execução. O selo inteiro só conclui verde depois dos demais mutantes e autoprovas. `bin/suite_impacto_host.sh:49-60`, `bin/tests/test_b3_solta_sozinho.sh:2286-2288`.

Há ainda um problema de partida caso se tente mudar o teto no executor. A volta usa o executor da raiz chamadora e a pasta de selos da candidata. Alterar somente o executor na candidata pode deixar a própria volta submetida ao teto anterior. `bin/volta_intermediaria.sh:15-18`, `bin/suite.sh:272-277`, `bin/suite_impacto_host.sh:432-439`.

## 3. Anatomia do `test_b3_solta_sozinho.sh`

### Inventário

| Unidade | Quantidade |
|---|---:|
| Casos originais | 81 |
| Controles instrumentados, sem mutação | 81 |
| Mutantes principais | 101 |
| Autoprovas do executor | 26 |
| **Total nominal de execuções de caso** | **289** |

Contagem estática das listas, dos dois laços de casos, das chamadas `_mutante` e das autoprovas. As últimas incluem provas deliberadas de preparo quebrado, porta quebrada, sobrevivência e morte no passo errado. `bin/tests/test_b3_solta_sozinho.sh:1331-1339,1616-1626,1843-2123,2124-2285`.

### Onde está o custo

- Cada unidade reconstrói sua fixture de árvore e estado, prepara agentes e executa Git real. `bin/tests/test_b3_solta_sozinho.sh:55-95,115-138`.
- Cada controle ou mutante prepara uma cópia de `bin/`, instrumenta a execução e compara rastros. São 208 passagens por `_mutante`, incluindo as autoprovas. `bin/tests/test_b3_solta_sozinho.sh:1843-1894,2124-2285`.
- O próprio selo documenta aproximadamente sete chamadas por cópia. Já existe cache do código compilado, indexado por caminho e conteúdo. Ainda sobe um processo Python por chamada de porta. `bin/tests/test_b3_solta_sozinho.sh:1722-1732,1746-1772`.

O número de chamadas varia conforme o caso e o passo em que o mutante morre.

| Caso completo | Chamadas explícitas às portas |
|---|---:|
| `c_achado_solta` | 8 |
| `c_so_o_opus_final_solta` | 18 |
| `c_arvore_inteira` | 26 |

As portas compostas `_armada`, `_parada` e `_solta` incluem varredura e merge consecutivos. `bin/tests/test_b3_solta_sozinho.sh:104-151,285-295,326-346`.

A proporção real do tempo consumido por Git, Python, cópias e instrumentação permanece [nao verificado].

### Série e independência

Dentro de cada caso, os passos dependem do estado produzido pelo anterior. O mutante depende ainda do controle daquele mesmo caso, inclusive do rastro `ctl_portas_$5` e da identificação do passo que deve morrer. `bin/tests/test_b3_solta_sozinho.sh:136-151,1862-1894`.

Casos de famílias distintas são candidatos a execução independente, desde que tenham suas próprias árvores, estados, shims, arquivos temporários e rastros. Hoje esses recursos são compartilhados dentro da execução do selo. `bin/tests/test_b3_solta_sozinho.sh:29-35,63-67,1746-1772`.

### Comparação com os outros selos

| Selo | Desenho |
|---|---|
| `test_codex_n_vagas.sh` | 6 lotes, 57 casos e 88 mutantes. Pai confere inventário, identidade dos resultados, mortes e conclusão dos lotes. `bin/tests/test_codex_n_vagas.sh:108-112,1415-1447` |
| `test_censo_antes_da_vaga.sh` | 4 lotes, 8 famílias de origem, 8 controles e 168 mutantes. Pai exige as 184 unidades declaradas. `bin/tests/test_censo_antes_da_vaga.sh:28-41,136-165` |
| Forno do censo | Reutiliza código compilado e cria processo próprio por chamada, com argumentos, diretório, ambiente e descritores. As famílias de origem continuam usando Python diretamente. `bin/tests/test_censo_antes_da_vaga.sh:219-236,2208-2217` |

**Lotes cabem no B3.** Precisam agrupar controle e mutantes correspondentes, conservar as autoprovas e exigir resultado de cada unidade. Uma transposição direta da fila do censo perderia a dependência entre mutante e controle do B3. `bin/tests/test_b3_solta_sozinho.sh:1862-1894`.

O forno exige adaptação maior. O B3 prova injeções pelo PATH, falhas de Git, ordem das chamadas, exceções e escritas anteriores à falha. O protocolo atual do forno transporta um ambiente específico. Copiá-lo diretamente poderia perder essas testemunhas. `bin/tests/test_b3_solta_sozinho.sh:401-439,846-908,1708-1772`, `bin/tests/test_censo_antes_da_vaga.sh:445-505`.

Também seria insuficiente dividir a execução usando o argumento `$1` do B3, pois esse modo termina após os casos originais, antes dos controles e mutantes. `bin/tests/test_b3_solta_sozinho.sh:1618-1626`.

## 4. Desenhos possíveis

| Desenho | Custo e risco | Situação pela lei |
|---|---|---|
| Aumentar teto geral | Diff pequeno, espera maior diante de qualquer selo travado | Proibido |
| Aumentar somente o teto do B3 | Executor e teste contratual precisam mudar. Prolonga o custo do selo | Proibido | [nao verificado]
| Paralelizar a bateria completa | Muda a ordem, a interrupção no primeiro erro e a disputa por CPU | Contraria o desenho e os limites vigentes |
| Baratear o B3 mantendo execução serial | Preserva protocolo e reduz trabalho por unidade. Ganho ainda precisa ser medido | Compatível |
| Dois lotes internos do B3 | Pode reduzir tempo de parede com CPU disponível. Exige isolamento, inventário e guarda dos filhos | Compatível se conservar toda a prova |

Fundamento da comparação: `app/docs/PROMPTS.md:3870,3983`, `app/docs/CORTES.md:695`, `bin/tests/test_suite_impacto.py:957-987`, `bin/tests/test_codex_n_vagas.sh:30-107`.

**Recomendo baratear o próprio selo em série**, começando pela cura das fixtures e da normalização, aproveitando também a redução do custo de Git da CENSO-300. Medir o custo das cópias e dos processos auxiliares antes de acrescentar um executor de lotes. É o menor escopo que preserva o protocolo existente. `app/docs/RELATO.md:9703-9706,9726-9727`, `bin/tests/test_b3_solta_sozinho.sh:1722-1772,1843-1894`.

Se ainda faltar folga, o segundo desenho é dois lotes isolados, com guarda de descendentes e conferência integral das 289 unidades. O teto externo usa `--foreground`. Os outros selos documentam por que precisam recolher os filhos antes de apagar temporários. `bin/suite_impacto_host.sh:47-48`, `bin/tests/test_censo_antes_da_vaga.sh:35-41`.

### VM carregada

Os anexos informam B3 verde em 256 s e dois cortes de 300 s. Vagas e censo, executados juntos, chegaram respectivamente a 690 s e 878 s. A medição independente desses números permanece [nao verificado]. [nao verificado]

A cópia registra expressamente que duas baterias pesadas simultâneas foram erro de agenda. Registra também o B3 verde em 252 s, com 225 s de CPU. `app/docs/RELATO.md:8272,9776`.

Existem quatro vCPU destinadas aos testes, compartilhadas com os processos de desenvolvimento. Paralelismo interno adicional pode aumentar a disputa sob carga. O ganho efetivo permanece [nao verificado]. `.claude/skills/infra-operacional/SKILL.md:14`.

Há dois problemas distintos. O falso vermelho do B3 por normalização e o estouro de tempo. A cura registrada do primeiro passou em 378 s e 556 s sob load 11–15. Portanto, a estabilidade dentro dos 300 s ainda precisa ser demonstrada. `app/docs/RELATO.md:9726`.

O `test_disjuntor.sh` também tem dívida independente do B3, com 645 s na base e 661 s na j9. Seu encurtamento já tem dona na CUSTO-DE-COORDENACAO. `app/docs/RELATO.md:5651,8196-8199`.

## 5. Arquivos comuns e ordem de pouso [nao verificado]

| Obra | Arquivos e interseções comprovadas |
|---|---|
| B3-SOLTA-INSTAVEL | `bin/tests/test_b3_solta_sozinho.sh`. `app/docs/RELATO.md:9726,9745` |
| SELOS-LENTOS-CENSO-300 | `bin/disjuntor.py`, selo do censo, trecho do B3 em torno da linha 431 e selo novo `test_git_b3_direto.sh`. A redução do teto atingirá o executor quando houver folga. `app/docs/RELATO.md:24,9706,9727`, `app/docs/BACKLOG.md:1528` |
| PETREA-CODEX-1212-0945 | Wrapper, disjuntor, selo da lista fechada e ajuste do molde do censo. Interseção real com a CENSO-300. `app/docs/PROMPTS.md:3940`, `app/docs/RELATO.md:8445` |
| ESMERIL-DA-FABRICA | Selos `test_acorda.sh` e `test_rc_sem_colher.sh`, além da futura redação do rito. A queda no B3 é dependência da bateria. `app/docs/RELATO.md:9779,9798`, `app/docs/BACKLOG.md:2965` |

Não encontrei prova de que as três obras principais alterem diretamente `bin/suite_impacto_host.sh`. O inventário completo de suas candidatas externas à cópia permanece [nao verificado].

**Ordem proposta, já amparada pelos avais:**

1. B3-SOLTA-INSTAVEL, em pouso próprio. [nao verificado]
2. CENSO-300 sobre a árvore atualizada, preservando ambas as curas no selo B3.
3. SELOS-DE-HOST-VERMELHOS-NO-MAIN, n9.
4. ESMERIL, fatia 1.
5. PETREA, fatia do wrapper.
6. Demais fatias da ESMERIL.

O aval determina que as duas curas precedam a n9. A escolha de pousar B3 antes do censo é de encaixe técnico, pois os dois tocam regiões diferentes do mesmo arquivo e a cura B3 já tem entrega registrada. `app/docs/PROMPTS.md:3983`, `app/docs/RELATO.md:9706,9726`, `app/docs/BACKLOG.md:2965-2966`.

Essa sequência desfaz o ciclo registrado n9 → CENSO → PETREA → ESMERIL → n9. `app/docs/RELATO.md:9557`.

## 6. Quem constrói hoje

A cláusula foi alterada em 12/12, porém a habilitação do wrapper ainda espera seu próprio pouso. `CLAUDE.md:293-307`, `app/docs/BACKLOG.md:2966`.

| Arquivo | Construtor autorizado |
|---|---|
| `bin/suite_impacto_host.sh` e `bin/tests/test_suite_impacto.py` | Codex, pelo rito geral de `bin/`. A mudança nominal da CENSO-300 segue a autorização da cura pelo Opus. `CLAUDE.md:279-284`, `app/docs/RELATO.md:4426`, `app/docs/PROMPTS.md:3983` |
| B3, selo do censo e disjuntor nas duas curas | **Opus já**, pela exceção expressa de 18/12. `app/docs/PROMPTS.md:3983` |
| Wrapper, disjuntor e selo na PETREA | Opus na fatia pendente que habilita a regra nova. `app/docs/PROMPTS.md:3940` |
| Selos fechados da ESMERIL | Opus no rito atual registrado; partes comuns, Codex. `app/docs/RELATO.md:8159,9798` |

A lista fechada inclui os selos que nomeiam os itens protegidos. `bin/codex_pergunta.sh:293-302`.

Depois do pouso do wrapper, os caminhos entregues pela cláusula passam ao Codex, com mão única, inteira verde, Opus final independente e `APROVA-DIFF`. `bin/deploy.sh`, `bin/raspar_publico.py`, seus selos exclusivos e `.git*` continuam reservados ao Opus. `CLAUDE.md:297-307`.

## 7. Pergunta que só Ronald responde

**Nenhuma para o desenho recomendado.**

O teto, a preservação das provas, o construtor, a concorrência da bateria e a ordem dos pousos já têm resposta escrita. A escolha da otimização interna é decisão técnica. `app/docs/PROMPTS.md:3870,3983`, `.claude/skills/paradas-e-avais/SKILL.md:40-45`.

Elevar o teto ou dispensar prova exigiria novo corte. As candidatas existentes resolvem a questão pela preservação do teto e pela cura na origem. `CLAUDE.md:189-203`, `app/docs/LEIS.md:140`.

---

Leitura somente da cópia e dos anexos. Nenhum selo executado. A confirmação do hash por Git ficou [nao verificado], pois a cópia não contém o repositório Git. Uma janela inicial de leitura do B3 teve 140 linhas, acima do limite solicitado, sem justificativa prévia.

## 18/12 17:04 · sessao dc8ce9fbab42 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a regressao do dia da jornada e satisfazer o PRONTO financeiro | onde: app/ponto/turnos.py:1454

## 1. Conferência dos achados de x_5

| Achado anterior | Situação na árvore atual |
|---|---|
| BLOQUEIA 1 — Regressão fora da classe | **Parcialmente resolvido.** O V1 original foi corrigido, mas a mesma família de regressão continua alcançável com marcos noturnos distintos. `app/ponto/turnos.py:1454-1459,1293-1299` |
| BLOQUEIA 2 — HE paga sem decisão | **Permanece.** O N9 continua documentando 288 min de HE automática. `app/ponto/tests/test_teto_vira_aviso.py:425-437` |
| FILA 1 — Carimbo perdido ao reparear instâncias | **Permanece.** `app/ponto/turnos.py:1304-1305` |
| FILA 2 — Lavra parcial substitui retrato | **Permanece.** `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — Comentários falsos | **Parcialmente resolvido.** O comentário do fecho foi atualizado. Cron e comentários da lista continuam desatualizados. `app/ponto/turnos.py:1442-1444`, `app/config/crons.py:556-558`, `app/escala/services/cadastro_realidade.py:78,107` |

## 2. CLASSE

### BLOQUEIA 1 — A exceção ainda muda o dia de outro par fora do alcance autorizado

A volta restaurou o teto civil, mas basta a jornada da véspera ter teto diário efetivo e cruzar a meia-noite para desarmar a separação. O código descarta justamente o valor do teto daquela jornada, sem exigir que tenha sido excedido. `app/ponto/turnos.py:1445-1459`.

**Contraexemplo novo para os testes desta volta**, sem pausa nem intervenção da ata. [nao verificado]

- Véspera D−1 com marcos 23:00–11:00. Teto de 960 min.
- Dia civil D com marcos 04:00–06:00. Teto de 360 min.
- Batidas em D, 00:00 E, 06:30 S, 10:00 E, 10:30 S.

A primeira jornada tem 390 min. Excede o teto civil, cabe no teto da véspera e não satisfaz L-084 em nenhuma das duas leituras. O intervalo entre os pares é de 210 min, acima do teto de absorção. `app/ponto/turnos.py:85-89,307-315,388,1240-1249,1339-1342`.

| Resultado | Main | Árvore atual |
|---|---|---|
| Primeiro par | Separado em fluxo, recuperado pelo O68b | Fechado diretamente |
| Dia do primeiro par | D−1 | D−1 |
| Dia do segundo par | D | **D−1** |
| Realizado em D−1 | 390 min | 420 min |
| Realizado em D | 30 min | Sem turno |

Na main, o primeiro turno aberto ocupa D−1 enquanto o segundo é julgado. Na árvore atual, a saída do primeiro está em D, o que deixa a véspera disponível pela guarda de `_vespera`. O segundo par também satisfaz o envelope da véspera. `app/ponto/turnos.py:235-237,307-315,1293-1299,1464-1465,1503-1504,1070-1087,701-704`.

A mesma regressão alcança um segundo par que efetivamente atravessa a meia-noite. Basta usar véspera 23:00–22:00 e segundo par 20:00 de D → 00:30 de D+1, conservando o primeiro par e os marcos civis acima. Os 270 minutos do segundo par mudam de D para D−1. `app/ponto/turnos.py:85-89,235-237,307-315,1454-1459`.

O produtor está no caminho normal do pareador por segmentos e do motor mensal, que filtram ou atribuem os períodos pelo dia julgado. `app/ponto/turnos.py:1973-1976`, `app/ponto/motor_calculo_v2.py:2630-2666,2710-2713`.

Ocorrência desses contraexemplos na frota [nao verificado].

### V1, V2 e L-084 da volta anterior

Os quatro subcasos novos preservam a trajetória da main pela leitura estática.

| Caso | Motivo |
|---|---|
| V1, marcos iguais | `_do_dia_jornada=False`, conserva a separação civil e permite O68b. `app/ponto/turnos.py:89,1457-1459` |
| V2, folga | Ausência de véspera apta, classe civil diurna. `app/ponto/turnos.py:293-298,1297-1299` |
| V2, véspera diurna | O juiz da classe devolve falso. `app/escala/servico_jornada.py:111`, `app/ponto/turnos.py:297-298` |
| Véspera deslocada | L-084 devolve `do_dia=False`, preservando o caminho anterior. `app/ponto/turnos.py:1240-1249` |

O teste cobre essas quatro geometrias, deixando de fora a véspera cruzada com marcos distintos e L-084 inaplicável do contraexemplo acima. `app/ponto/tests/test_teto_vira_aviso.py:145-181`.

### V3 — A impossibilidade geométrica está confirmada

Para uma entrada em D atribuída à véspera, a saída precisa satisfazer:

- `S ≤ hi(D−1) + teto_da_jornada`.
- `E > hi(D−1)`.

Logo, `S − E < teto_da_jornada`. O excesso positivo sobre esse teto é impossível nessa geometria. Marcos iguais usam o envelope, sem teto diário efetivo. `app/ponto/turnos.py:85-89,235-237,305-315`.

O próprio N7 cobra que o par de 480 min já esteja fechado antes de O68b, embora o teto da jornada seja 732 min. Essa exigência conserva a trajetória responsável pelo BLOQUEIA 1. `app/ponto/tests/test_teto_vira_aviso.py:131-143`.

### Alcance restante

- Os onze pares de origem, os três representativos da comp. 10 e o col879 sintético satisfazem a exceção quando chegam ao fecho com os marcos fornecidos. `app/ponto/tests/test_teto_vira_aviso.py:22-40,57-75`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.
- Com dia civil igual ao dia da jornada, diurnos preservam o corte diário. Sem marcos, folga sem marcos, marcos iguais e plantão sem jornada declarada conservam o envelope. `app/ponto/turnos.py:85-89,1445-1459`.
- Para teto efetivo excedido e jornada cruzada, até 1.560 min, não identifiquei uma classe elegível omitida pelo fecho. As guardas anteriores de absorção continuam podendo retirar a candidata. `app/ponto/turnos.py:1368-1395,1454-1459`.

Cobertura integral dos pares de produção, inclusive os dois de 29/11 [nao verificado].

## 3. ORDEM E LIMITES

**Ordem conforme para uma mesma trajetória.** `_vespera` lê a entrada, os turnos anteriores e os marcos. Sua resposta independe de `cur["batidas"]`. Os ramos intermediários que consomem a candidata terminam em `continue`. O `append(b)` do fecho normal não altera os insumos dessa consulta. `app/ponto/turnos.py:1251-1261,1293-1300,1479-1503`.

A divergência de dia demonstrada resulta da mudança de trajetória, registrada no BLOQUEIA 1.

| Guarda | Conferência |
|---|---|
| L-084 | Predicado e leitura civil restaurados. Existe uma segunda consulta dos mesmos critérios sobre os marcos da jornada. `app/ponto/turnos.py:1240-1249,1445-1457` |
| 732/733 min | Fecha sem aviso em 732 e com aviso em 733, para previsto de 492 min. `app/ponto/turnos.py:1453-1459,1510-1513` |
| 1.560/1.561 min | Para teto de 732, fecha com aviso em 1.560 e separa em 1.561. `app/ponto/turnos.py:1454-1468` |
| O68b e O95 | Corpos preservados. A lista recebida pode mudar, conforme BLOQUEIA 1. `app/ponto/turnos.py:1070-1087,1162-1173,1522-1523` |
| Absorção | Guardas preservadas. A exceção pode alcançar a pausa deslocada que a main teria separado antes. `app/ponto/turnos.py:1368-1395,1479-1492` |
| Degenerado | Conserva a entrada aberta e declara a saída órfã. `app/ponto/turnos.py:1498-1501` |

**Previsto de 23 h e vão de 1.561 min:** fecha diretamente no E→S tanto na main quanto aqui. O teto diário é 1.620 min, a entrada está no marco e L-084 não se aplica. O68b é dispensável. O teste atual representa corretamente esse caminho. `app/ponto/turnos.py:85-89,1240-1249,1453-1454,1502-1513`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

## 4. CARIMBO

- Escritor único `_declara_excesso_do_teto`, chamado na separação e no fecho efetivamente aceito. `app/ponto/turnos.py:176-180,1462-1463,1512-1513`.
- A saída consumida como pausa deslocada passa pelo `continue` anterior ao escritor do aviso. `app/ponto/turnos.py:1488-1492`.
- O leitor exige entrada aberta e saída órfã para separado. Para fechado, exige as duas pontas correspondentes. Deduplica pela identidade das duas batidas. `app/ponto/turnos.py:191-219`.
- Os segmentos pareiam cópias e preservam PKs. A lavra lê os turnos finais. `app/ponto/turnos.py:1962-1976`, `app/ponto/services/teto_na_lista.py:61`.
- A busca na árvore não encontrou leitor remanescente de `_separada_pelo_teto`. O escritor e o leitor atuais usam `_excesso_do_teto`. `app/ponto/turnos.py:176-199`.

**FILA 1 — Resultado anterior perde seu aviso ao reparear as mesmas instâncias.** Conservar o turno fechado de 17:30 → 06:30 e reparear suas batidas com marcos corrigidos elimina também o carimbo que o resultado anterior lê. N8 verifica somente o resultado novo. `app/ponto/turnos.py:199,1304-1305`, `app/ponto/tests/test_teto_vira_aviso.py:183-202`.

Consumidor C9 de produção que retenha simultaneamente os dois resultados [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — Continua possível aumentar HE paga sem decisão

Para o dia comum da fixture, previsto líquido de 432 min, intrajornada suprimida de 60 min e batidas 17:30 → 06:30 contra marcos 21:30–05:42, a main separa pelo teto de 732 min. Na ausência de ata que substitua o pareamento, a saída órfã e a entrada aberta não produzem período pago completo. `app/ponto/turnos.py:1445-1453,1464-1468`, `app/ponto/adaptador_motor.py:60-86`, `app/ponto/motor_calculo_v2.py:667-682,3046-3050`.

| Cadastro da janela | Base efetiva da HE após a cura | HE sem decisão individual |
|---|---:|---:|
| Ativa, duas pontas, piso e extra declarada zero | 492 min | 0 |
| Ativa, saída desligada | 540 min | 48 HE50 |
| Desligada | 780 min | 120 HE50 + 168 HE100 |
| Sem cadastro de janela aplicável ou sem vigência | 780 min | 120 HE50 + 168 HE100 |

Contas derivadas de `app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3053-3105,3147-3162`.

O N9 usa corretamente `minutos_base_da_he=None`. Nesse estado, o leitor utiliza `minutos_trabalhados`, de 780 min. A diferença é `780 − 432 − 60 = 288 min`. `app/ponto/motor_calculo_v2.py:281-285,1987-1992`, `app/ponto/tests/test_teto_vira_aviso.py:425-437`.

Mesmo quando a janela está ativa nas duas pontas, um piso de 60 min permite os 48 min posteriores ao marco. Uma extra declarada de 60 min antes da entrada também permite 60 min de HE pelo cadastro, sem `DecisaoHE` individual. São configurações previstas nos modelos. `app/colaboradores/models.py:69-80`, `app/escala/models.py:77-85`, `app/ponto/janela_he.py:127-136,197-200`.

### Contraexemplo com janela integralmente ativa

Permanece o contraexemplo de x_5, com os mesmos marcos, dia comum, sem véspera apta e batidas 00:00 E → 22:00 S em D.

- Vão de 1.320 min.
- Pareador mede a entrada a 150 min da ocorrência mais próxima do marco. L-084 fica inaplicável e a exceção fecha o par. `app/ponto/turnos.py:332-346,1240-1249,1454-1459`.
- Motor mede 1.290 min de distância da entrada ao marco de D e 462 min da saída ao marco de D+1. L-084 desativa sua janela. `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202`.
- Com previsto de 432 e suprimido de 60, resultam **828 min de HE**, divididos em 120 HE50 e 708 HE100. `app/ponto/motor_calculo_v2.py:3147-3162`.

Execução dessa geometria e existência em produção [nao verificado].

### Caminho até o gravado

| Etapa | Sítio |
|---|---|
| Pareamento e períodos | `app/ponto/motor_calculo_v2.py:551-553,578-579` |
| Dia julgado e cálculo do período | `app/ponto/motor_calculo_v2.py:2657-2666,2740-2745` |
| Base da HE e rubricas | `app/ponto/motor_calculo_v2.py:3053-3105,3147-3162` |
| Publicação da pendência | `app/ponto/services/espelho.py:741-768,817,956-965` |
| Retrato de HE sem decisão | `app/ponto/services/he_pendente_lavrado.py:98-116` |
| Soma e escrita mensal | `app/ponto/motor_calculo_v2.py:345-353`, `app/ponto/services/fechamento.py:1216-1221,1417-1426` |
| Escrita diária pelo mesmo resultado | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:202-210,394-395` |

Com janela desligada, o espelho deixa de produzir a pendência. A retenção do exportador depende das pendências lavradas e, portanto, não intercepta esses minutos pelo motivo HE sem decisão. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`.

### Dobra autorizada

Na fixture N4, a base de 492 menos os 60 min suprimidos produz 432 min de dobra. O componente feriado integra HE100 e é contado uma vez. `app/ponto/tests/test_teto_vira_aviso.py:370-377`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`.

Os 1.728 min das quatro dobras informadas no anexo correspondem aritmeticamente a quatro vezes 432. A classificação efetiva de cada feriado e o DIFF integral das competências 10, 11 e 12 permanecem [nao verificado].

### Competências exportadas

A guarda específica protege a competência 09/2026 nas empresas que a entregaram. `app/ponto/services/fechamento.py:39-53,773-775,855-857`, `app/ponto/services/dia_pago.py:484-493`.

Fora da guarda, o gravado pode ser atualizado pelo recálculo genérico, inclusive por evento, conforme L-113. `app/ponto/services/fechamento.py:759-765,1417-1426,2266`, `app/docs/LEIS.md:160-161`.

O aval permite o recálculo da 10 e da 11 e determina o encaminhamento da diferença da 10 ao DP. `app/docs/CORTES.md:714`, `x_7_aval.txt:2`.

Alteração efetiva de competência exportada e satisfação do PRONTO financeiro da frota [nao verificado].

## 6. LISTA C9

- **Contador:** `total=len(itens)` e as ocorrências da lista são contadas individualmente. A igualdade é válida para o mesmo universo apresentado. O campo `universo` conta colaboradores examinados. A lista pode excluir colaboradores indisponíveis ou empresas fora do filtro. `app/ponto/services/teto_na_lista.py:52-54,86-93`, `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138`.
- **Dono:** insumos montados por competência do dia, vínculo do dia e juiz existente. A resolução de divergências entre assinaturas continua passando pelo mesmo juiz. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193`, `app/escala/services/cadastro_realidade.py:1199-1250`.
- **Snapshot antigo:** ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123`.
- **Idempotência sequencial:** preservada pela chave histórica e `update_or_create`. Concorrência com `escopo_id=None` [nao verificado]. `app/ponto/services/teto_na_lista.py:101-108`, `app/inteligencia/models.py:89,103-105`.
- **Texto:** as duas situações constam individualmente em português, acompanhadas pelos horários e duração. `app/escala/services/cadastro_realidade.py:432-440`.

**FILA 2 — Lavra parcial substitui o retrato anterior.** Se falhar a medição de um colaborador, seus itens são descartados. O comando grava o retrato parcial antes de sair com erro. Comportamento herdado da main. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`.

**FILA 4 — Dia do turno e marcos civis podem divergir no C9 separado.** Com véspera 23:00–01:30, dia civil 04:00–06:00 e batidas 00:00 → 08:00, o teto civil de 360 separa. A entrada aberta pertence à véspera, cujo teto de 390 também impede O68b. A lista publica a data e o vínculo da véspera, mas mostra os marcos civis 04:00–06:00 como cadastrados. Inconsistência herdada da main. `app/ponto/turnos.py:307-315,1445-1465,1070-1079,206-218`, `app/ponto/services/teto_na_lista.py:62-80`.

## 7. Classes de reprovação e selos

| Verificação | Resultado |
|---|---|
| Segundo juiz | Classe consultada pela autoridade existente. A exceção ainda desconsidera o valor do teto da jornada consultada, conforme BLOQUEIA 1. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:1457-1459` |
| Segundo escritor | Carimbo e lavra conservam seus escritores próprios. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A projeção civil restaurada recebe explicitamente o timestamp da entrada. `app/ponto/turnos.py:1445` |
| Derivação paralela | A classe e o dia usam funções existentes. Permanece a diferença entre distância circular do pareador e distância ancorada do motor, demonstrada no BLOQUEIA 2. `app/ponto/turnos.py:332-346`, `app/ponto/janela_he.py:20-70` |
| Campo com dois significados | BLOQUEIA 1 e FILA 4. `app/ponto/turnos.py:1445-1459,206-218` |
| Selo sem mordida | N7 cobra precisamente a antecipação do fecho que permite a regressão remanescente. `app/ponto/tests/test_teto_vira_aviso.py:131-143` |

### Registros alterados

- `test_contract_no_batida_date` registra a projeção civil realmente existente em `parear_turnos`. A expressão e a ocorrência correspondem ao sítio restaurado. `app/ponto/tests/test_contract_no_batida_date.py:401`, `app/ponto/turnos.py:1445`.
- `test_medida_turno_do_par` registra o escritor renomeado e a função interna `_teto_do_fecho`, que existem e são chamadas pela composição do juiz. `app/core/tests/test_medida_turno_do_par.py:159,188`, `app/ponto/turnos.py:176,1240,1447,1462`.
- Os registros correspondem à composição estática. Não identifiquei outra projeção civil introduzida e escondida pela volta. A composição, por desenho, exclui seus integrantes dos contadores externos e não certifica a correção da decisão interna. `app/core/medida_turno_do_par.py:380-398`.

**FILA 3 — Documentação restante:** o cron ainda descreve exclusivamente separados, comentários da lista ainda pressupõem cardinalidade por dia e `_cabe_na_jornada_da_vespera` afirma que o juiz da classe garante marcos distintos, embora aceite igualdade. `app/config/crons.py:556-558`, `app/escala/services/cadastro_realidade.py:78,107-112`, `app/ponto/turnos.py:229-230`, `app/escala/servico_jornada.py:104-111`.

## Fecho

O V1 anterior foi corrigido. A regressão de pertença persiste para uma véspera cruzada válida cujo teto sequer foi excedido. O bloqueio financeiro também permanece, inclusive com configurações válidas de janela ativa. `app/ponto/turnos.py:1454-1459`, `app/ponto/motor_calculo_v2.py:1720-1758,1928-1930,3147-3162`.

RED, mutantes, DIFF de frota e identidade Git da cópia [nao verificado].

Verificação somente por leitura. Nenhum arquivo alterado.

## 18/12 17:02 · sessao fd436bb8b12c · - · - · origem=Ronald (tmux)

**Menor diff técnico** — exceção nominal para o B3 no teto externo, mantendo o executor serial e todas as provas. Usar 420 s, como hipótese a medir, exige compatibilidade com as leis vigentes. A medida anterior de 256 s e os dois cortes a 300 s constam do anexo. Que 420 s bastem sob carga é [nao verificado].

- **Inventário:** 81 casos de origem, 81 controles instrumentados, 101 mutantes ordinários e 26 auto-provas do executor, totalizando 289 execuções previstas. As auto-provas incluem 19 chamadas `_auto`, uma chamada direta sob c18 e seis `_c18_aceita`. `bin/tests/test_b3_solta_sozinho.sh:1331-1339,1616-1626,1894-2123,2131-2285`.
- **CLI:** aproximadamente sete chamadas por cópia, segundo o comentário do cache de compilação. A contagem varia com o caso e a antecipação de seu retorno. O controle de `c_achado_solta` faz oito, `c_so_o_opus_final_solta` faz 18, `c_arvore_inteira` faz 26, e `c_inc_le_so_o_novo` usa três processos espiões sem CLI. A contagem executada em produção é [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:104-138,141-151,285-295,326-346,1570-1585,1722-1732`.
- **Custo:** montagem de árvores Git e transcritos, cópia de binário, processos Python novos, shims e coleta/comparação de rastros. Já há esqueleto Git reutilizado e cache de compilação por caminho e conteúdo. Otimizar novamente a compilação exige considerar esse cache existente. A participação real de cada componente no tempo é [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:55-95,115-132,1722-1772,1782-1894`.

**Alternativa estrutural.** Dois ou três trabalhadores com raízes temporárias independentes, agrupando origem, controle e mutantes do mesmo caso. Os rastros de controle precisam preceder os mutantes correspondentes, inclusive as auto-provas. O pai deve conferir inventário, recibos, saída dos trabalhadores e limpeza de descendentes. Um simples `&` sobre os laços existentes concorreria por `_tmp/arvore`, `portas.log`, `preparo.falhou` e shims. `bin/tests/test_b3_solta_sozinho.sh:29-35,63-67,846-908,1843-1894,2124-2285`.

Os modelos existentes ajudam a estruturar essa alternativa. `test_codex_n_vagas.sh` usa seis lotes para 57 casos e 88 mutantes. O censo usa quatro lotes para oito origens, oito controles e 168 mutantes. Ambos exigem recibos e inventário completo antes de o pai dar verde. `bin/tests/test_codex_n_vagas.sh:108-112,1263-1276,1415-1447`; `bin/tests/test_censo_antes_da_vaga.sh:28-34,136-165,206-219`.

**Forno.** O censo conserva processos distintos por chamada, cacheia código compilado e separa falha do executor de resposta do CLI. Transplantá-lo para B3 exige preservar PATH específico de cada chamada, as intercalações, os contratos das portas, `sys.monitoring`, `atexit`, `END`, pontos de exceção e publicações `#W`. O forno atual transmite somente duas variáveis de ambiente específicas além de argumentos, cwd e descritores. Um transplante direto invalidaria parte dessas provas. `bin/tests/test_censo_antes_da_vaga.sh:220-236,445-544`; `bin/tests/test_b3_solta_sozinho.sh:846-908,1632-1694,1708-1772,1782-1838`.

O lote aumenta a concorrência por CPU e memória enquanto outras obras executam, podendo agravar a disputa da VM. O teto nominal maior preserva a concorrência atual, porém demora mais para identificar um selo realmente travado. Ganhos de tempo e impacto efetivo da carga são [nao verificado].

## 18/12 17:01 · sessao d18812b4f513 · - · - · origem=Ronald (tmux)

- **Teto vigente:** 300 s por selo, 420 s somente para o censo. O corte de 13/12 proíbe amostrar, pular casos/mutantes, elevar outros tetos ou alterar outro aspecto do executor. `app/docs/BACKLOG.md:1527`. A exceção temporária do TETO-HOST expirou em 15/12. `app/docs/CORTES.md:691`.
- **Carga:** FOCO-PRODUTO-V2 determina uma bateria de host por vez na VM, medidas de selos lentos sem outra bateria e uso da pista disponível. O prazo da moratória pertence a outro item. A COMBOIO-POUSA-JA reordena a fila e PAR-ENCERRA fecha a PAR, preservando o limite de concorrência. `app/docs/PROMPTS.md:3870`, `app/docs/BACKLOG.md:3326-3328`, `app/docs/CORTES.md:701-702`. A regra continuava aplicada em 18/12. `app/docs/RELATO.md:9745`.
- **Ordem vigente:** CURAS-PELO-OPUS autoriza imediatamente B3 e CENSO-300 pelo Opus, ambos antes da n9. A n9 destrava a ESMERIL fatia 1, seguida da PETREA e das demais fatias da ESMERIL. Proíbe explicitamente aumentar teto, dispensar selo ou enfraquecer asserções. `app/docs/PROMPTS.md:3983`, `app/docs/BACKLOG.md:2965-2966`.
- **Conflito real:** B3 e CENSO-300 tocam `test_b3_solta_sozinho.sh`, em regiões 1698 e 431, respectivamente. O CENSO também toca o disjuntor, compartilhado com a PETREA. A ESMERIL depende dos selos verdes. `app/docs/RELATO.md:9703`, `app/docs/RELATO.md:9706`, `app/docs/RELATO.md:9779`, `app/docs/RELATO.md:24`. A relação completa de arquivos das candidatas externas à cópia permanece [nao verificado].
- **Autoria:** executor comum e teste dele pertencem ao Codex pelo rito geral. As duas curas nominadas pertencem ao Opus pelo corte atual. Após o pouso do wrapper, Codex assume a petrea entregue, com mão única, inteira, Opus final e APROVA-DIFF. `CLAUDE.md:279-305`, `app/docs/PROMPTS.md:3983`, `bin/codex_pergunta.sh:293-302`.
- **Pergunta de lei:** zero para uma cura interna que preserve provas e teto. Elevar o teto ou dispensar selo exige novo corte, em conflito com a autorização atual. `app/docs/PROMPTS.md:3983`, `CLAUDE.md:189-203`.

## 18/12 17:00 · sessao 7fb268be68e9 · - · - · origem=Ronald (tmux)

RESUMO: achado 1 | proximo: baratear o selo na candidata e preservar o executor | onde: bin/volta_intermediaria.sh:15-18

- **Volta intermediária:** executor da raiz, selos da candidata. O teto comprovado devolve 71 e interrompe imediatamente a bateria, antes das labels Django. `bin/suite_impacto_host.sh:18-60,432-439`, `bin/suite_impacto.py:289-312`, `bin/suite.sh:256-277`.
- **Inteira:** pre-opus e pouso só iniciam Django após bateria verde. O corte produz `VOLTA_INFRA`, rc 71, quando Ruff está verde. O vermelho real rc 1 tem precedência. `bin/volta_intermediaria.sh:73-103`.
- **Pre-push:** selos próprios de push, sem bateria completa. O arsenal Django pode aproveitar carimbo da régua. `bin/pre-push.sh:14-38,65-74,159-200`.
- **Régua:** bateria serial própria, chamada direta de cada selo, sem teto do executor de impacto. Qualquer falha aborta rc 1 antes da suite e do novo carimbo. `bin/regua.sh:138-145,196-206`.
- **Deploy:** portões próprios, incluindo selo de reciclagem antes da migração e depois do reload. A dependência do teto de impacto ocorre pelo rito anterior ao pouso. `bin/deploy.sh:284-296,404`, `CLAUDE.md:172`, `.claude/skills/raias-e-pouso/SKILL.md:18-19,62-65`.

Mudar o teto na candidata apresenta problema de partida, pois a volta chama o executor da raiz. Ocorrência anterior documentada em `app/docs/RELATO.md:2694-2695`. Alterar o teto B3 também exige atualizar a expectativa literal de `bin/tests/test_suite_impacto.py:957-973`. A otimização interna do selo candidato evita esta dependência.

O dado fornecido evidencia carga alta e cortes. O benefício de paralelizar unidades sob essa carga permanece [nao verificado]. Aumentar o teto prolonga também a espera por travamentos. A bateria serial para no primeiro erro, enquanto os selos com lotes documentam e tratam a necessidade de recolher descendentes do processo interrompido. `bin/suite_impacto_host.sh:46-60`, `bin/tests/test_codex_n_vagas.sh:30-31`, `bin/tests/test_censo_antes_da_vaga.sh:35-36`.

O topo de `app/docs/RELATO.md:12` dispõe que as curas B3 e CENSO-300 devem ser construídas pelo opus já e pousar antes da n9, resolvendo a circularidade anteriormente registrada em `app/docs/RELATO.md:24-26`.

## 18/12 16:58 · sessao b938bcd0e9eb · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 3 | proximo: Code certificar REDs, suite e mutantes, depois opus | onde: app/ponto/services/justificativa.py:42

## 1. Cura construída

- App e web delegam a gravação para `enviar_justificativa_colaborador`. (`app/api/views.py:1941`, `app/ponto/views.py:1639`)
- O serviço adquire as travas na ordem comum, verifica o vínculo, seleciona a cobrança pelo `dia_do_fato`, relê a pendente sob trava e grava os campos autorizados. (`app/ponto/services/justificativa.py:66`, `:84`, `:128`, `:158`)
- O envelope `justificativa_colab` inclui o dia no lookup. A falha de apontamento provoca rollback integral. (`app/ponto/services/justificativa.py:108`, `:170`)
- O formulário oferece os dias das cobranças vivas, eliminando a opção duplicada quando existe entrada disponível. (`app/ponto/views.py:1585`, `:1610`)
- Os dois ícones Justificar levam a `ponto:abrir_justificativa`. (`app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`)

**LEI-AKITA:** origem em `ponto/services/justificativa.py:42`, testemunhas em `:16` e `:29`, padrão Single Writer Principle, zero juízes novos.

## 2. RED-CERTO

Os casos iniciais foram escritos antes da cura. A cobertura do formulário vazio e da opção duplicada foi complementada posteriormente. A execução da BASE com banco e a morte dos mutantes permanecem [nao verificado].

| Caso | RED esperado na BASE, por inspeção | Selo |
|---|---|---|
| R1 | Falha. O `save()` integral sobrescreve a decisão intercalada. A leitura também carece da trava na J. | `test_envio_justificativa_unico.py:278`, `:304` |
| R2 | Falha. O envelope de A absorve a tentativa de B, pois a data está somente nos defaults. | `test_envio_justificativa_unico.py:107` |
| R3 | Falha na complementação pela web, que recusa a ausência de cobrança. | `test_envio_justificativa_unico.py:117` |
| R4 | Falha. O app confirma o envio mesmo quando o apontamento falha. | `test_envio_justificativa_unico.py:128`, `:136` |
| R5 | Falha. A web exclui a cobrança única sem célula, embora seu dia seja identificável. | `test_envio_justificativa_unico.py:143` |
| R6 | Falha. A web recusa por dia ou grava sem chamado quando há entrada selecionada. | `test_envio_justificativa_unico.py:158`, `:168` |
| R7 | Falha na mensagem da web, que carece da guarda explícita do vínculo encerrado. | `test_envio_justificativa_unico.py:177` |
| R8 | Controle esperado verde na BASE. Preserva a recusa da ambiguidade. | `test_envio_justificativa_unico.py:185` | [nao verificado]
| R9 | Controle esperado verde na BASE. Preserva o dia inicial do noturno. | `test_envio_justificativa_unico.py:196` | [nao verificado]
| R10 | Falha. A cobrança antiga sem pendente leva à abertura genérica de chamado. | `test_envio_justificativa_unico.py:210`, `:219` |
| R11 | Falha. Ambos os destinos antigos são `chamados:abrir`. | `test_envio_justificativa_unico.py:236` |
| R12 | Falha. As duas views contêm escritores diretos. | `test_envio_justificativa_unico.py:246` |
| R13 | Controles existentes das guardas de entrada, saída e origem. | `test_justificativa_entrada_c13.py:223`, `test_justificativa_celula_c14.py:72`, `test_justificativa_sem_pk_c15.py:85` |

R1 utiliza outra conexão ao banco para gravar a rejeição entre as leituras. A prova da trava exige que `SELECT FOR UPDATE NOWAIT` da segunda conexão receba SQLSTATE `55P03` antes do `save`. (`app/ponto/tests/test_envio_justificativa_unico.py:266`, `:289`, `:310`)

## 3. Respostas alteradas

| Situação | Antes | Depois |
|---|---|---|
| Web sem cobrança | “Não há uma cobrança de turno com célula vinculada para esse dia.” | Envelope do dia e aviso de envio bem-sucedido. |
| Web com entrada, sem cobrança | Sucesso com J sem chamado | Sucesso com envelope e dois ponteiros. |
| Falha no apontamento pelo app | HTTP 200, `status=ok` | HTTP 400, “Não foi possível vincular a cobrança a esta justificativa.” |
| Decisão intercalada | Possível confirmação indevida de envio | App HTTP 409 e web com aviso de erro, “Esta justificativa já foi decidida.” |
| Vínculo encerrado pela web | Comportamento dependente da presença de cobrança | “Não foi possível abrir o atendimento. O vínculo foi encerrado.” |
| Origem divergente pelo app ou pela web com entrada selecionada | Possível sucesso com ponteiros divergentes | “A justificativa pendente já pertence a outra cobrança.” App HTTP 400. |
| Recusa do nascimento do envelope pela web | Recusa anterior por ausência de cobrança ou envio sem chamado | “Não foi possível abrir o atendimento para esta justificativa.” |
| `IntegrityError` pelo app | Exceção sem tradução local | HTTP 400, “Não foi possível vincular a entrada à justificativa. Verifique as solicitações do turno.” |
| Web com duas cobranças, sendo uma sem célula | Possível seleção da cobrança com célula | Recusa de ambiguidade com o texto existente. |
| Formulário sem dias | “Nenhum turno em aberto encontrado.” | “Nenhum turno em aberto ou dia com cobrança encontrado.” e link Abrir chamado. |

Fontes da BASE: `app/api/views.py:1944-1994`, `app/ponto/views.py:1657-1736`. Fontes da cura: `app/ponto/services/justificativa.py:67-177`, `app/api/views.py:1945`, `app/ponto/views.py:1643`, `app/templates/ponto/justificativa_form.html:17-21`.

O GET de quem possui cobrança viva e nenhuma pendente passa a renderizar o formulário, anteriormente redirecionado para `chamados:abrir`. (`app/ponto/views.py:1585-1588`)

**D10:** acrescentado ao formulário por dia o valor `esqueci`, já utilizado como padrão pela view. A seleção das autorizações especiais conserva as condições existentes para exigir saída. (`app/templates/ponto/justificativa_form.html:44-54`, `:89-92`, `app/ponto/views.py:1622`)

## 4. Consultas adicionais

Contagem estrutural por leitura do código, com totais efetivos em banco [nao verificado].

| Caminho | Acréscimo estrutural |
|---|---|
| Envio pelo app | Dois SELECTs de trava, para disputas e chamados vivos. |
| Envio pela web | Os mesmos dois SELECTs e a releitura do cadastro sob a trava. |
| Resposta a J pendente | Um SELECT FOR UPDATE adicional. |
| Apontamento recusado | Uma releitura do ponteiro antes de decidir o rollback. |
| Envelope pelo app | O filtro de data entra no SELECT existente. |
| Envelope pela web | Passa pelo gate existente. Na recuperação, consulta do envelope e trava reentrante do colaborador. No nascimento, também busca agrupamento, célula e `get_or_create`. |
| GET com cobrança viva | Uma consulta das cobranças, dispensando o `exists()` de pendente. |
| GET sem cobrança viva | Uma consulta adicional das cobranças. |

Referências: `app/chamados/models.py:3299-3335`, `:1005-1070`, `:1325-1343`, `app/chamados/services/trava_do_colaborador.py:115-140`, `app/ponto/services/justificativa.py:23`, `:66`, `:128`, `:172`, `app/ponto/views.py:1585-1588`.

Os degraus adicionais de `dia_do_fato`, os signals e o custo integral do nascimento dependem dos dados encontrados. (`app/chamados/juizes.py:90-174`, `app/ponto/signals.py:197-205`)

## 5. Selos AST ajustados

- C10 passa a executar o serviço extraído ao verificar a entrada vinculada. (`app/ponto/tests/test_dia_batida_leitores_c10.py:317`)
- C13 fornece os dublês do gate de nascimento e executa o escritor real extraído por AST. (`app/ponto/tests/test_justificativa_entrada_c13.py:67`, `:142`)
- C14 reescreve o antigo `test_RED_celula_ligada_aceita_dia_sem_pk_e_recusa_chave_crua_ou_pk_forjada`. O dia sem cobrança passa a receber seu envelope, preservando a cobrança do dia soberano da célula. (`app/ponto/tests/test_justificativa_celula_c14.py:45`)
- O teste do app extrai `enviar_justificativa_colaborador` e verifica a seleção pelo juiz existente. (`app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:141`)

**Verificação realizada:** 28 testes AST/sem banco passaram nos quatro módulos citados. A análise sintática dos oito arquivos Python entregues também passou. [nao verificado]

Certificação da BASE, do banco, dos mutantes e da suite Django: [nao verificado]. [nao verificado]

## 6. Mutantes solicitados

Patches independentes, com três linhas de contexto e caminhos relativos à raiz da cópia. Aplicabilidade efetivamente testada e morte dos mutantes [nao verificado].

### m_save_integral

Retira a releitura travada e restaura a gravação integral. Espera-se RED em R1. (`app/ponto/tests/test_envio_justificativa_unico.py:278`, `:304`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -125,12 +125,6 @@
                 colaborador=colaborador, data_turno=data_turno, status='pendente',
             ).order_by('id').first()
             if j is not None:
-                j = Justificativa.objects.select_for_update().filter(
-                    pk=j.pk, colaborador=colaborador, data_turno=data_turno, status='pendente',
-                ).first()
-                if j is None:
-                    transaction.set_rollback(True)
-                    return None, 'decidida', 'Esta justificativa já foi decidida.'
                 if j.chamado_origem_id not in (None, chamado_turno.pk):
                     transaction.set_rollback(True)
                     return None, 'origem_divergente', 'A justificativa pendente já pertence a outra cobrança.'
@@ -155,7 +149,7 @@
                 if j.chamado_origem_id is None:
                     j.chamado_origem = chamado_turno
                     campos.append('chamado_origem')
-                j.save(update_fields=campos)
+                j.save()
             else:
                 j = Justificativa.objects.create(
                     colaborador=colaborador,
```

### m_envelope_sem_dia

Retira a identidade do dia no lookup. Espera-se RED em R2. (`app/ponto/tests/test_envio_justificativa_unico.py:107`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -105,7 +105,6 @@
                     categoria='justificativa',
                     modulo_origem='justificativa_colab',
                     status_local__in=VIVOS,
-                    contexto_json__data_turno=data_turno.isoformat(),
                     defaults={
                         'assunto': f'Justificativa — {colaborador.nome}',
                         'titulo': f'Justificativa — {colaborador.nome}',
```

### m_apontamento_calado

Ignora a recusa da porta de apontamento. Espera-se RED em R4. (`app/ponto/tests/test_envio_justificativa_unico.py:128`, `:136`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -168,11 +168,7 @@
                     chamado_origem=chamado_turno,
                 )
             if chamado_turno.justificativa_relacionada_id != j.pk:
-                if not _vinc.apontar_justificativa(chamado_turno, j):
-                    chamado_turno.refresh_from_db(fields=['justificativa_relacionada'])
-                    if chamado_turno.justificativa_relacionada_id != j.pk:
-                        transaction.set_rollback(True)
-                        return None, 'vinculo_incompleto', 'Não foi possível vincular a cobrança a esta justificativa.'
+                _vinc.apontar_justificativa(chamado_turno, j)
     except IntegrityError:
         return None, 'integridade', 'Não foi possível vincular a entrada à justificativa. Verifique as solicitações do turno.'
     return j, None, None
```

### m_web_sem_envelope

Restaura a recusa da web sem cobrança. Espera-se RED em R3, R6 e no C14 reescrito. (`app/ponto/tests/test_envio_justificativa_unico.py:117`, `:158`, `:168`, `app/ponto/tests/test_justificativa_celula_c14.py:45`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -100,6 +100,8 @@
                 batida_entrada, = entradas
 
             if chamado_turno is None:
+                if porta == 'justificativa_web':
+                    return None, 'envelope_recusado', 'Não há uma cobrança de turno com célula vinculada para esse dia.'
                 chamado_turno, _ = ChamadoColaborador.abrir(
                     colaborador=colaborador,
                     categoria='justificativa',
```

### m_form_so_48h

Retira os dias das cobranças do percurso GET. Espera-se RED em R10. (`app/ponto/tests/test_envio_justificativa_unico.py:210`)

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1582,7 +1582,7 @@
         from .models import Justificativa as _J_pu
         from ponto.services.justificativa import dias_de_cobranca_da_justificativa
 
-        dias_cobranca = dias_de_cobranca_da_justificativa(colaborador)
+        dias_cobranca = []
         if not dias_cobranca and not _J_pu.objects.filter(colaborador=colaborador, status='pendente').exists():
             return redirect('chamados:abrir')
         return _abrir_justificativa_fluxo(request, dias_cobranca=dias_cobranca)
@@ -1606,7 +1606,7 @@
             if turno.aberto and turno.entrada is not None and turno.entrada.timestamp >= limite
         ]
         if dias_cobranca is None:
-            dias_cobranca = dias_de_cobranca_da_justificativa(colaborador)
+            dias_cobranca = []
         dias_com_entrada = {dia for dia, _, _ in turnos_abertos}
         return render(request, 'ponto/justificativa_form.html', {
             'turnos_abertos': turnos_abertos,
```

### m_icone_antigo

Restaura o destino antigo em um dashboard. Espera-se RED em R11. (`app/ponto/tests/test_envio_justificativa_unico.py:236`)

```diff
--- a/app/templates/core/dashboard_colaborador.html
+++ b/app/templates/core/dashboard_colaborador.html
@@ -94,7 +94,7 @@
       {% endif %}
     </a>
 
-    <a href="{% url 'ponto:abrir_justificativa' %}"
+    <a href="{% url 'chamados:abrir' %}"
        style="display:flex;align-items:center;gap:10px;padding:7px 10px;border-radius:10px;background:#f8fbff;border:1px solid #dce8f5;text-decoration:none;margin-bottom:5px;">
       <div style="width:36px;height:36px;border-radius:10px;background:#faeeda;display:flex;align-items:center;justify-content:center;flex-shrink:0;">
         <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#854F0B" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="9" y1="13" x2="15" y2="13"/></svg>
```

## 7. Mutantes complementares dos controles

### m_sem_celula — R5

Exclui cobranças sem célula do universo comum. (`app/ponto/tests/test_envio_justificativa_unico.py:143`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -23,7 +23,8 @@
         colaborador=colaborador, modulo_origem__in=COBRANCAS_DO_TURNO, status_local__in=VIVOS,
     ).select_related('celula').order_by('pk')
     for chamado in chamados:
-        yield dia_do_fato(chamado), chamado
+        if chamado.celula_id:
+            yield dia_do_fato(chamado), chamado
 
 
 def cobranca_da_justificativa(colaborador, dia, *, entrada_selecionada=False):
```

### m_sem_recusa_desligado — R7

Retira a guarda inicial de desligamento. (`app/ponto/tests/test_envio_justificativa_unico.py:177`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -64,8 +64,6 @@
     try:
         with transaction.atomic(), leitura_de_donos_do_ato(), contexto_cartorio:
             PerguntaDisputa.trava_na_ordem(colaborador.pk, abertas_do_colaborador=True)
-            if recusa_nascimento(colaborador.pk, porta, 'justificativa_colab'):
-                return None, 'vinculo_encerrado', MENSAGEM_VINCULO_ENCERRADO
 
             batida_entrada = None
             if entrada_pk is not None:
```

### m_aceita_ambiguidade — R8

Retira a recusa da multiplicidade. (`app/ponto/tests/test_envio_justificativa_unico.py:185`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -30,8 +30,6 @@
     """Encontra a cobrança viva pelo dia do fato e aponta eventual ambiguidade."""
     cobrancas = (chamado for dia_cobranca, chamado in _cobrancas_com_dia(colaborador) if dia_cobranca == dia)
     chamado = next(cobrancas, None)
-    if not entrada_selecionada and chamado is not None and next(cobrancas, None) is not None:
-        return None, 'Há mais de uma cobrança para esse dia.'
     return chamado, None
 
 
```

### m_dia_da_saida — R9

Troca o dia canônico pelo dia civil da saída informada. (`app/ponto/tests/test_envio_justificativa_unico.py:196`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -79,6 +79,8 @@
                     return None, 'entrada_invalida', 'A entrada selecionada não pertence a um turno aberto disponível. Escolha novamente.'
                 turno = abertos[entrada_pk]
                 data_turno, batida_entrada = turno.data_turno, turno.entrada
+                if saida_informada is not None:
+                    data_turno = saida_informada.date()
 
             chamado_turno, erro_cobranca = cobranca_da_justificativa(
                 colaborador, data_turno, entrada_selecionada=entrada_pk is not None,
```

### m_dia_duplicado — R10

Reintroduz a opção por dia quando a entrada já está disponível. (`app/ponto/tests/test_envio_justificativa_unico.py:219`)

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1610,7 +1610,7 @@
         dias_com_entrada = {dia for dia, _, _ in turnos_abertos}
         return render(request, 'ponto/justificativa_form.html', {
             'turnos_abertos': turnos_abertos,
-            'dias_cobranca': [dia for dia in dias_cobranca if dia not in dias_com_entrada],
+            'dias_cobranca': dias_cobranca,
             'titulo_pagina': 'Justificar Ausência',
         })
 
```

### m_escritor_na_view — R12

Reintroduz um `save()` direto na view da API. (`app/ponto/tests/test_envio_justificativa_unico.py:246`)

```diff
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1944,6 +1944,7 @@
         if erro:
             status = 409 if codigo in ('vinculo_encerrado', 'envelope_recusado', 'decidida') else 400
             return Response({'erro': erro}, status=status)
+        j.save()
         return Response({'status': 'ok', 'id': j.pk})
 
     # A janela móvel lê os mesmos espelhos mensais dos cards diários.
```

## 8. Pendência de certificação

Construção entregue na cópia, nos arquivos autorizados. Confirmação independente do hash da BASE, execução dos REDs com banco e resultado dos mutantes [nao verificado].

Registro de desvio da leitura enxuta: as janelas iniciais de `test_justificativa_sem_pk_c15.py:1-140` e `test_justificativa_entrada_c13.py:1-155` excederam a meta aproximada de 120 linhas.

A certificação permanece com Code e opus verificador.

## 18/12 16:47 · sessao 0af04f9fd5d9 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o vinculo da justificativa pendente quando sua origem perde no C8 | onde: app/ponto/views.py:1690-1692

**A lei existente já determina qual cobrança do dia deve sobreviver, inclusive quando os módulos são diferentes.** A lacuna está no destino da justificativa previamente vinculada à cobrança que perderia essa eleição. (`app/docs/CORTES.md:517`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:85-130`, `app/ponto/views.py:1690-1692`)

## 1. Emissores e coexistência

### Medida fornecida

| Classe | Colab-dias |
|---|---:|
| Pares examinados | 431 |
| Ambíguos | 126 |
| Um `batida_ausente` e um `turno_aberto` | 126 |
| Ambos na mesma célula | 126 |
| Dia identificado somente por degrau fraco | 0 |

Fonte integral da tabela: `x_2_medida.txt:3-6`.

A sonda identificou 65 colaboradores atingidos. A identidade dos marcos efetivamente cobrados, a ordem de nascimento dos chamados e os vínculos das justificativas nesses pares são [nao verificado].

### Quem emite

| Módulo | Emissor | Fato cobrado |
|---|---|---|
| `batida_ausente` | `detectar_ausencias` e cartório, pela porta do detector. | Entrada ausente ou marcos faltantes do dia, incluindo saída e intervalo. (`app/ponto/management/commands/detectar_ausencias.py:315-347,428-478,681-725`, `app/ponto/services/cartorio.py:2122-2156`) |
| `turno_aberto` | `processar_alertas_turno`, no marco crítico `pos_20`. | Turno materializado com entrada registrada que permanece sem fechamento. Grava `data_turno` e `entrada_timestamp`. (`app/ponto/management/commands/processar_alertas_turno.py:76-145,304-354`) |

O catálogo distingue as premissas `falta_descoberta` e `turno_aberto`. Elas podem cobrar concretamente a mesma saída faltante. (`app/chamados/catalogo/premissa.py:44-59`, `app/ponto/management/commands/detectar_ausencias.py:681-725`)

### Como os dois ficam vivos

1. O cartório emite `batida_ausente` diante de marco faltante, na ausência de chamado vivo que cubra o dia. (`app/ponto/services/cartorio.py:2150-2168`)
2. Posteriormente, o alertador encontra um turno aberto no marco crítico e procura chamado do seu próprio módulo e dia. (`app/ponto/management/commands/processar_alertas_turno.py:304-354`)
3. A deduplicação de nascimento consulta a chave fornecida pelo emissor, incluindo o módulo. A porta admite o nascimento de `turno_aberto` mesmo existindo `batida_ausente` vivo, desde que as demais guardas permitam. (`app/chamados/models.py:998-1070`)
4. A célula é localizada pelo colaborador e dia do fato. Ambos podem receber a mesma célula. (`app/chamados/models.py:1325-1341`)

Há ainda um detalhe decisivo para MSG-0. O alertador recupera ou cria a justificativa por colaborador e dia, mas somente quando a cria aponta os dois sentidos do vínculo. Uma justificativa preexistente pode permanecer ligada exclusivamente à primeira cobrança. (`app/ponto/management/commands/processar_alertas_turno.py:392-426`)

A sequência efetivamente ocorrida nos 126 pares [nao verificado].

## 2. O que decide a lei escrita

### A lei que responde à eleição da cobrança

**SELO-FECHAR3-QUEM-SOBREVIVE**, aval de 28/10:

> fica vivo o MAIS NOVO, porque o juiz ja responde isso -- chamados/juizes.py::cobranca_viva_do_dia (C8) diz que a cobranca viva do dia e a mais nova

> os outros fecham como dedup com trilha

(`app/docs/CORTES.md:517`)

O alcance dessa lei atravessa os módulos:

- C8 aceita uma coleção de módulos e escolhe pela ordem `-criado_em, -pk`, considerando o dia forte. (`app/chamados/juizes.py:2505-2521`)
- O gate de fechamento consulta C8 com `CALADOS_POR_ISENCAO`, que contém `batida_ausente` e `turno_aberto`. (`app/chamados/models.py:810-863`, `app/chamados/catalogo/modulos.py:235-241`)
- O selo abre exatamente esses dois módulos nas duas ordens de nascimento e exige que sobreviva o mais novo. Também exige trilha de deduplicação e testa o desempate por PK. (`app/chamados/tests/test_fechar3_retorno_do_gate.py:85-139`)

**Portanto, a lei de sobrevivência alcança o par encontrado pela sonda.** A diferença de módulo não impede a deduplicação da cobrança do dia. (`app/docs/CORTES.md:517`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:85-130`)

### Demais candidatas

| Lei ou corte | Texto relevante | Responde ao destino da justificativa? |
|---|---|---|
| REABRIR-PREMISSA-DO-MARCO | “a cobranca e uma por dia e renasce pelo marco novo”. (`app/docs/BACKLOG.md:1887`) | **Parcialmente.** Confirma a unidade da cobrança, no contexto de reabertura. |
| FECHAR-PERGUNTA-A-PREMISSA | “Fechar e reabrir com juizes diferentes = vai-e-volta por construcao”. (`app/docs/BACKLOG.md:1896`) | **Parcialmente.** Determina a autoridade do fechamento. |
| JUSTIFICATIVA-ENCERRA-ORIGEM | “a aprovacao e o FATO que encerra o chamado de origem, pela porta do chamado (premissa regularizada)”. (`app/docs/BACKLOG.md:1232`) | **Sim, para a aprovação.** A origem já deve estar determinada. |
| AGRUPADO-EM / FIO-LE-O-JUIZ-OS-19 | “agrupamento nao e dono”. (`app/docs/CORTES.md:502`) | **Não.** Agrupamento sob pai vivo possui finalidade própria. (`app/chamados/models.py:904-924`) |
| L-020 e L-085 | “CELULA SOBERANA”; “A JORNADA PERTENCE AO DIA DE INICIO”. (`app/docs/LEIS.md:71,119`) | **Não.** Determinam a célula e a data. |
| L-129 | “dia em que o colab deve resposta a uma pergunta e do colab, mesmo que o admin ja possa validar”. (`app/docs/LEIS.md:151`) | **Não.** Determina o dono da tarefa do dia. |
| L-002, L-007 e L-099 | “TESTEMUNHA LE, NAO RECALCULA”; “UM ESCRITOR POR ESTADO”; “coerente, deterministico e idempotente”. (`app/docs/LEIS.md:60,65,124`) | **Não.** Determinam propriedades da implementação. |
| JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO | “a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto”. (`app/docs/CORTES.md:591`) | **Não.** Determina o efeito financeiro. |
| Dossiê de portas | “uma porta por dono de regra”; “2x a mesma entrada = mesmo estado, 1 trilha, 0 duplicata”. (`app/docs/DOSSIES.md:42,49`) | **Não.** Determina organização e idempotência da escrita. |
| MSG-0 | “funcao unica grava justificativa + liga cobranca pelo dia_do_fato (envelope justificativa_colab sem cobranca)”. (`app/docs/BACKLOG.md:2693`) | **Parcialmente.** Especifica o vínculo pelo dia e a ausência de cobrança. |

A conduta escrita exige procurar a lei existente antes de solicitar novo corte. Neste caso, C8 responde à eleição da cobrança do dia. A transferência de vínculo de uma justificativa pendente cuja origem perde essa eleição permanece sem cláusula localizada. (`CLAUDE.md:19-21`, `app/docs/LEIS.md:140`, `app/ponto/views.py:1690-1692`)

Importa distinguir a unidade da cobrança da identidade do fato. O próprio juiz de irmãos do turno afirma que “dois turnos do mesmo dia sao dois fatos”, utilizando a entrada como identidade. (`app/chamados/juizes.py:2530-2544`)

## 3. Destino atual da segunda cobrança

Considere J vinculada à primeira cobrança e a segunda sem vínculo com J.

| Ato | Consequência para a segunda cobrança |
|---|---|
| Aprovação avulsa | Tenta encerrar explicitamente a origem e trata chamado de bloqueio de entrada. A segunda cobrança do turno depende dos demais caminhos de reconciliação. (`app/ponto/services/justificativa.py:232-245`) |
| Aprovação em lote | Encerra explicitamente a origem. A segunda depende do rejulgamento e das próprias premissas. (`app/ponto/views.py:1870-1915`) |
| Rejeição avulsa | Grava a rejeição e abre chamado de comunicação da decisão. A origem continua viva conforme o teste de caracterização. (`app/ponto/services/justificativa.py:327-360,451-484`, `app/ponto/tests/test_justificativa_encerra_origem.py:131-139`) |
| Rejeição em lote | Grava a rejeição e agenda notificações. Sem ordem direta de fechamento da segunda cobrança. (`app/ponto/views.py:1953-1994`) |
| Materialização | Percorre uma cascata que inclui ambos os módulos, condicionada ao filtro de data e às guardas de retenção. (`app/ponto/services/justificativa.py:71-83,576-592`, `app/chamados/reconciliador.py:536-551`) |

O `post_save` da justificativa também provoca rejulgamento da célula. Esse caminho pode alcançar o fechamento das duas cobranças conforme os marcos e guardas existentes. (`app/ponto/signals.py:197-205`, `app/ponto/services/cartorio.py:848-881,1792-1866`)

### Há caminho que deixa a segunda viva após resolver o fato?

**Sim. Há três situações distintas.**

- **Aprovação sem materializar saída.** O dia pode receber dispensa pela justificativa enquanto o turno permanece fisicamente aberto. A segunda cobrança conserva uma premissa física pendente. (`app/ponto/services/efeito_ausencia.py:43-49`, `app/ponto/services/cartorio.py:848-881`, `app/chamados/reconciliador.py:246-301`)
- **Saída materializada com retenção de atendimento.** Uma pergunta irmã respondida e ainda não consumida, ou outra justificativa pendente, pode segurar o chamado vivo mesmo depois da saída registrada. Existem testes que caracterizam essas retenções. (`app/chamados/reconciliador.py:442-469,536-551`, `app/ponto/tests/test_justificativa_encerra_origem.py:419-453,533-564`)
- **Divergência de data da cascata.** O seletor reconhece o dia pela célula. A cascata da materialização consulta `contexto_json.data_turno` ou o dia de criação. Assim, um chamado elegível ao envio pode ficar fora da cascata, mesmo com a célula correta. (`app/chamados/juizes.py:90-104`, `app/ponto/services/justificativa.py:16-34,71-83`)

O último caso prova uma diferença de cobertura entre os dois leitores. A permanência definitiva do chamado depende ainda do cartório e do reconciliador. A incidência dessas situações nos 126 pares [nao verificado].

## 4. O que os dois testes pinam [nao verificado]

| Teste | Composição efetiva | [nao verificado]
|---|---|
| `test_justificativa_sem_pk_c15.py:80-95` | **Mesmo módulo.** O helper cria exclusivamente `batida_ausente`, inclusive quando a justificativa já possui origem na segunda cobrança. (`:35-42`) |
| `test_espelho_app_aberto_publicado_sem_banco.py:167-172` | **Módulos não especificados.** Os dois objetos simulados possuem PK, célula e contexto de data, mas nenhum `modulo_origem`. O mock entrega diretamente as candidatas. (`:120-123,158-161`) |

O contraste com o selo de fechamento é importante. Este testa expressamente `batida_ausente` contra `turno_aberto` nas duas ordens. (`app/chamados/tests/test_fechar3_retorno_do_gate.py:85-130`)

Assim, os testes de envio citados não demonstram uma decisão específica de lei para a recusa do par medido. (`app/ponto/tests/test_justificativa_sem_pk_c15.py:35-42,80-95`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:120-123,158-172`)

## 5. Menor mudança e lacuna residual

### A parte respondida pela lei

Para a eleição da cobrança representativa do dia, o menor encaixe é consultar `cobranca_viva_do_dia()` diante do par intermodular com mesma célula e dia forte, usando o universo de `COBRANCAS_DO_TURNO`. A ordenação e o desempate já pertencem ao C8. (`app/ponto/services/justificativa.py:16-34`, `app/chamados/juizes.py:2505-2521`, `app/docs/CORTES.md:517`)

Os leitores de produção diretamente afetados seriam:

- **API:** passaria da recusa HTTP 400 para uma cobrança selecionada, chegando ao escritor da justificativa. (`app/api/views.py:1948-1994`)
- **Web sem entrada selecionada:** passaria da recusa por multiplicidade à conferência da origem e dos demais vínculos. (`app/ponto/views.py:1657-1692`)

A web com entrada selecionada atualmente desempata pelo menor PK. Alterar sua precedência também exige considerar a identidade da entrada escolhida. (`app/ponto/services/justificativa.py:25-34`, `app/ponto/views.py:1645-1659`)

### O que impede considerar essa mudança suficiente

A medida inteira parte de justificativas pendentes. (`x_3_sonda.txt:11-19`)

Se J já pertence à cobrança mais antiga:

- A web recusa por conflito de origem. (`app/ponto/views.py:1690-1692`)
- A API preserva a origem anterior e tenta apontar a cobrança recém-selecionada, ignorando o retorno do apontamento. (`app/api/views.py:1973-1994`)
- A porta de vínculo estabelece que o primeiro ponteiro vale. (`app/chamados/services/vinculos.py:81-90`)

Logo, trocar somente a recusa por uma chamada ao C8 não prova a cura dos 126 casos. Quantos possuem origem diferente do sobrevivente ou ponteiro ocupado [nao verificado].

### Pergunta de lei residual

**Quando J pendente já pertence à cobrança que perderia no C8, qual vínculo deve prevalecer no envio de complemento?** (`app/docs/CORTES.md:517`, `app/docs/BACKLOG.md:1232`, `app/ponto/views.py:1690-1692`)

| Opção | Custo |
|---|---|
| **A. Transferir J para a cobrança sobrevivente do C8.** | Exige autorizar a transferência da origem e dos apontamentos pela porta, atomicamente e com trilha. A guarda de fechamento e as auto-rejeições dependem desses vínculos. (`app/chamados/services/vinculos.py:81-90`, `app/ponto/services/justificativa.py:289-319`, `app/chamados/models.py:1367-1373`) |
| **B. Preservar a origem válida da J pendente até sua decisão e utilizar C8 quando ainda não existe vínculo.** | Reaproveita a identidade existente. Exige definir como a deduplicação tratará a cobrança antiga durante a pendência e após a decisão. (`app/ponto/views.py:1690-1729`, `app/ponto/services/justificativa.py:37-69`, `app/chamados/models.py:810-863`) |

O alcance dessa lacuna dentro dos 126 colab-dias [nao verificado].

## Registro da leitura

Nenhum arquivo criado, editado ou apagado. Resultado entregue como conteúdo de `r.md`. Confirmação independente do hash Git, execução dos testes e consulta ao banco ou aos logs de produção [nao verificado]. [nao verificado]

Registro de desvios da dieta: foram lidas janelas de 131 e 142 linhas em `app/ponto/tests/test_justificativa_sem_pk_c15.py:1-131` e `app/chamados/models.py:1204-1345`, respectivamente, sem aviso prévio. Houve também releitura parcial de `app/ponto/tests/test_justificativa_encerra_origem.py:419-431`.

_4367 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
