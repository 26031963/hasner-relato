# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 14:37** · publicado em **20/12/2026 14:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 14:37 · sessao 73cbf7ab3e61 · DIA-FILA-ABANDONO-COMPETENCIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: proteger o intervalo efetivo da falta sem fim | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:120

## 1. Ainda existe caminho que mexe em competência entregue?

**Sim. A falta com duração indeterminada escapa da guarda.** A proteção das faltas com intervalo fechado foi corrigida. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-25,120-139`

### BLOQUEIO 1 — Falta sem fim que alcança competência entregue

O catálogo congelado declara `falta` com duração definida. Entretanto, o catálogo vigente lê o campo `fim` do cadastro, que pode receber `indeterminado` pela porta de edição de tipos de ausência. `app/ponto/catalogo/ausencias.py:88,240-251,430-435`, `app/ponto/views_tipos_ausencia.py:67-86`

**Reprodução estática pela porta real:**

1. Gravar `fim='indeterminado'` no tipo `falta`, utilizando o endpoint de cadastro existente. Esse valor é aceito e persistido. `app/ponto/urls.py:86`, `app/ponto/views_tipos_ausencia.py:76-86`, `app/ponto/services/ausencia.py:1989-2001`
2. Empresa com corte 21, competência 10 aberta e competência 11 entregue. Colaborador com turno aberto desde 19/10. Executar o comando em 24/10. O primeiro dia candidato será 20/10. `app/ponto/janelas.py:36-45`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,116-119`
3. Sem rejeitada anterior, `fim = dia`. K6 responde pela competência 10 e permite chamar `_garantir_ausencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`
4. A porta deriva `data_fim=None`, pois o tipo está no conjunto vigente de tipos em aberto. O modelo conserva esse fim nulo. `app/ponto/services/ausencia.py:245-257,428,626-630`, `app/ponto/models.py:917-923`
5. O juiz de cobertura reconhece essa ausência como vigente também em 21/10 e nos dias posteriores. A competência 11 entregue foi alcançada pela criação autorizada exclusivamente pela competência 10. `app/ponto/turnos.py:2599-2623,2922-2938`

**O mesmo escape acontece pela reabertura.** Havendo uma rejeitada sem fim em 20/10, o ajudante transforma o retorno `None` de `derivar_data_fim` em `data`. A porta reabre a linha, cujo intervalo continua indeterminado. `app/ponto/management/commands/marcar_abandono_provisorio.py:23-25`, `app/ponto/services/ausencia.py:576-577,1542-1557`

O sinal de salvamento também alcança os dias cobertos pela ausência e solicita seu julgamento. O efeito imediato comprovável pelo código é a alteração da cobertura da cobrança em competência entregue. Alteração monetária efetiva e presença dessa configuração na produção [nao verificado]. `app/ponto/signals.py:151-164,179-183`, `app/ponto/turnos.py:2599-2607`

O bloqueio é único, com duas manifestações, criação e reabertura. Ele resulta da redução de um intervalo indeterminado a um dia na guarda do comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120`

### Demais fronteiras

| Situação | Resultado |
|---|---|
| Corte personalizado da empresa | Respeitado pela autoridade da janela, inclusive na virada dezembro/janeiro. `app/ponto/janelas.py:22-75` |
| Virada durante a execução | O limite das datas candidatas usa o `hoje` capturado inicialmente. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-43,116-119` |
| Período administrativamente reaberto, TXT vigente | K6 continua verdadeiro. `app/ponto/services/fechamento.py:1803-1823`, `app/folha/export.py:700-706` |
| TXT invalidado sem substituta | K6 responde falso. `app/folha/export.py:700-706` |
| TXT substituído por outro vigente | K6 responde pela versão mais recente. `app/folha/models.py:203-226` |
| Ausência viva sobreposta | A porta devolve a existente sem salvá-la nesse caminho. `app/ponto/services/ausencia.py:589-599` |
| Rejeitada com fim definido atravessando competências | Protegida quando qualquer competência do intervalo estiver entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:24-25,120-128` |
| Rejeitada sem fim, duração definida superior a um dia | Protegida pela derivação do fim. `app/ponto/services/ausencia.py:245-257`, `app/ponto/models.py:917-922` |
| Ausência indeterminada | Bloqueio 1. `app/ponto/turnos.py:2929-2930` |

## 2. O cache `entregues` pode envelhecer?

**A resposta de K6 está protegida contra os escritores regulares de TXT encontrados.**

- A geração pela tela trava a empresa antes de registrar a exportação. `app/folha/views.py:125-127,156-157,300-303`
- A regeneração trava a empresa antes de registrar a substituta e invalidar a anterior. `app/folha/management/commands/regerar_txt_dominio.py:64-75,123-129`
- A trava permanece durante a transação integral do comando. `app/folha/export.py:599-618`, `app/ponto/management/commands/marcar_abandono_provisorio.py:36-37`
- A edição do corte cadastral escreve a mesma linha de Empresa travada pelo comando. `app/colaboradores/views.py:575-578`, `app/colaboradores/services/estrutura.py:18-22`

A releitura do colaborador resolve o segundo bloqueio de x_8.

| Mudança entre seleção e trava | Resposta |
|---|---|
| Empresa nova fora do conjunto | Adia o colaborador e informa a mudança. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |
| Empresa nova já travada | Usa a empresa relida e seu corte. `app/ponto/management/commands/marcar_abandono_provisorio.py:93-97,121-125` |
| Colaborador deixa de ser elegível | Excluído pela reutilização de `ativos`. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93-99` |
| Transferência após a trava do colaborador | A transferência disputa a mesma linha, pela porta `salvar_inteiro`. `app/colaboradores/views.py:1514-1517`, `app/colaboradores/services/colaborador.py:84-91,152-161` |

Há um insumo diferente que pode envelhecer dentro do comando, o catálogo de tipos de ausência. Seu cache tem TTL de 60 segundos, e a alteração de `TipoAusencia` usa uma porta independente das travas de empresa e colaborador. Isso reforça o bloqueio 1 quando muda o significado do fim nulo. `app/ponto/catalogo/ausencias.py:257-281`, `app/ponto/services/ausencia.py:1989-2002`

Escritores externos às portas encontradas [nao verificado].

## 3. Quem escreve e quem lê

Censo dos campos alterados ou consumidos pelo caminho da obra e pelas autoridades diretamente envolvidas.

| Campo ou valor | Escritor ou derivador | Leitor |
|---|---|---|
| `Batida.timestamp`, `tipo` | `app/ponto/registro_batida.py:223-225` | Juiz do turno e corte de 72h. `app/ponto/turnos.py:292-331`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-72` |
| `Turno.data_turno`, `aberto`, `entrada` | `app/ponto/turnos.py:319-331` | Seleção e intervalo candidato. `app/ponto/management/commands/marcar_abandono_provisorio.py:65-82` |
| `Colaborador.empresa_id` | Cadastro e transferência. `app/colaboradores/views.py:1432,1516-1517` | Travas, K6, folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-105,121`, `app/folha/export.py:904` |
| `situacao` | Porta do desligamento. `app/colaboradores/services/desligamento.py:230` | Seleção e releitura. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93` |
| `usuario`, `onboarding_completo` | Cadastro, conclusão e reset de onboarding. `app/colaboradores/models.py:351,420-426`, `app/core/credenciais.py:150-166` | Elegibilidade. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93` |
| `nome`, `matricula_hasner` | Cadastro e numeração pelo modelo. `app/colaboradores/views.py:1430`, `app/colaboradores/models.py:427-439` | Identificação nas mensagens. `app/ponto/management/commands/marcar_abandono_provisorio.py:102,144` |
| `Empresa.dia_inicio_competencia` | `app/colaboradores/services/estrutura.py:18-22` | Autoridade de janela. `app/ponto/janelas.py:48-75` |
| `TipoAusencia.fim` | `app/ponto/views_tipos_ausencia.py:76-86`, `app/ponto/services/ausencia.py:1989-2002` | Catálogo vigente, derivação, modelo e cobertura. `app/ponto/catalogo/ausencias.py:249-251,430-435`, `app/ponto/services/ausencia.py:249`, `app/ponto/models.py:917`, `app/ponto/turnos.py:2929` |
| `Ausencia.colaborador`, `tipo`, `data`, `data_fim`, `dias_corridos` | Porta de criação, edição e modelo. `app/ponto/services/ausencia.py:627-629,783-811`, `app/ponto/models.py:909-923` | Ajudante novo, seleção da rejeitada, cobertura e sobreposição. `app/ponto/management/commands/marcar_abandono_provisorio.py:20-25`, `app/ponto/services/ausencia.py:516-547`, `app/ponto/turnos.py:2611-2623,2963-2972` |
| `Ausencia.status` | Estado inicial e `mudar_estado`. `app/ponto/services/ausencia.py:618-630,1087-1105,1160-1175` | Seleção das rejeitadas, cobertura da cobrança e folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:21`, `app/ponto/turnos.py:2599-2607` |
| `minutos` | Comando fornece zero, modelo deriva minutos previstos na aprovação. `app/ponto/management/commands/marcar_abandono_provisorio.py:135`, `app/ponto/models.py:892-902` | Insumo da folha. `app/ponto/services/ausencia.py:166-186` |
| `descricao` e marcador `[ABANDONO_PROVISORIO]` | Comando fornece, porta grava ou acrescenta. `app/ponto/management/commands/marcar_abandono_provisorio.py:136`, `app/ponto/services/ausencia.py:629,1547-1549` | Auditoria e identificação das faltas nos testes. `app/ponto/services/ausencia.py:732-740`, `app/ponto/tests/test_abandono_nucleo.py:80-83` |
| `chamado_origem` | Emissores de turno aberto e seleção do comando. `app/ponto/management/commands/processar_alertas_avancados.py:131-136`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152-155`, `app/ponto/management/commands/marcar_abandono_provisorio.py:109-113` | Porta de ausência e trilha. `app/ponto/services/ausencia.py:637-638,738` |
| `registrado_por`, bot | Comando obtém o usuário, porta grava sua autoria. `app/ponto/management/commands/marcar_abandono_provisorio.py:45-50,138`, `app/ponto/services/ausencia.py:630,732-740` | Trilha da criação e reabertura. `app/ponto/services/ausencia.py:1182-1185,1550-1552` |
| `(mes, ano)` | `competencias_do_fato` delega à janela canônica. `app/ponto/services/fechamento.py:1983-1988`, `app/ponto/services/dia_pago.py:748-765` | K6, pela competência do fim da janela. `app/ponto/management/commands/marcar_abandono_provisorio.py:121-125` |
| `ExportacaoDominio.empresa`, `mes`, `ano`, `gerado_em`, `pk` | `app/folha/models.py:174-188` | Vigência e K6. `app/folha/models.py:203-226`, `app/folha/export.py:693-706` |
| `invalidada_em`, `invalidada_motivo`, `substituida_por` | `app/folha/models.py:143-170` | K6 e histórico de exportação. `app/folha/export.py:703-706` |
| Registro de trava de empresa | `app/folha/export.py:599-618` | Porta da ausência e verificação de precedência. `app/ponto/services/ausencia.py:89-94`, `app/folha/export.py:621-642` |
| Registro de trava de colaborador | `app/chamados/models.py:3301-3306` | Portas reentrantes e testes. `app/chamados/services/trava_do_colaborador.py:55-84`, `app/ponto/services/ausencia.py:89-94` |
| `fins_rejeitadas`, `entregues`, `relidos` | Comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-26,93-107,120-125` | Guarda imediatamente anterior à porta. `app/ponto/management/commands/marcar_abandono_provisorio.py:126-131` |

### Contratos dos contadores

| Texto | Significado efetivo |
|---|---|
| `Candidatos` | Colaboradores encontrados com entrada suficientemente antiga, inclusive os posteriormente excluídos. `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,97-105` |
| `Ausencias criadas` / `Ausencias seriam criadas` | Linhas novas. Reabertura devolve `_criada=False`. `app/ponto/services/ausencia.py:745,754-763,1556`, `app/ponto/management/commands/marcar_abandono_provisorio.py:140-159` |
| `Dias em competencia entregue ignorados` | Pedidos por colaborador-dia recusados porque alguma competência do intervalo estimado está entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-128,148` |
| `cadastro mudou; fica para a proxima execucao` | Candidato adiado por falta da trava da empresa relida. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |

Os leitores textuais anteriores de C5 e C7 conservam suas expectativas de criação e candidatura. O contador renomeado é lido pelos testes de abandono. `app/ponto/tests/test_lost_update_ausencia_c5.py:392-406`, `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`, `app/ponto/tests/test_abandono_nucleo.py:127-128,158-159`

**Campo com dois significados confirmado:** `data_fim=None` pode representar dia único ou intervalo indeterminado. O juiz de cobertura distingue os casos pelo catálogo vigente. O ajudante novo colapsa ambos em um dia, produzindo o bloqueio 1. `app/ponto/turnos.py:2922-2938`, `app/ponto/management/commands/marcar_abandono_provisorio.py:24`

Censo exaustivo de todos os consumidores indiretos desses modelos [nao verificado].

## 4. Retirar `alcancado_antes` muda datas abertas?

Com fotografia estável e todas as competências envolvidas abertas, as datas candidatas e os argumentos da porta permanecem iguais. O diff remove a exceção que dispensava a consulta de entrega. `x_1_diff.patch`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,116-139`

| Caso | Resposta |
|---|---|
| Entrada diurna 19/10 às 07h, execução em 23/10 | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:240-247` |
| Entrada 20/10 às 00h50, pertencente ao turno noturno de 19/10 | Usa 19/10 como dia do turno. `app/ponto/turnos.py:292-331`, `app/ponto/tests/test_abandono_nucleo.py:89-91` |
| Após 71h59 | Nenhuma falta. `app/ponto/tests/test_abandono_nucleo.py:85-93` |
| Exatamente 72h, caso noturno | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:94-97` |
| Exatamente 72h, com diferença civil de apenas três dias | Ainda aguarda o requisito de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-80` |
| Saída para intervalo | O turno pode continuar aberto. `app/ponto/tests/test_abandono_nucleo.py:31-41` |
| Saída definitiva | O comando não cria falta. `app/ponto/tests/test_abandono_nucleo.py:43-53` |

Em intervalos mistos, preservar uma rejeitada que alcança competência entregue pode permitir criações isoladas nos dias abertos seguintes, pois o juiz de sobreposição exclui rejeitadas. Essa consequência decorre da proteção solicitada. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`, `app/ponto/turnos.py:2963-2972`

**Fila 1 — Fotografia temporal do candidato.** O comando lê `agora` e `hoje` separadamente, seleciona o turno antes das travas e conserva `data_e` e `dias_ausente` da seleção original. Uma saída registrada nesse intervalo pode tornar o abandono obsoleto. Trata-se de caminho preexistente, com ocorrência em produção [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-43,65-82,96-97`, `app/ponto/turnos.py:1864-1879`

## 5. Dry-run e `--apply`

**Sim, quanto à decisão e aos contadores dentro da transação, para a mesma fotografia inicial.** Ambos percorrem a mesma guarda e a mesma porta. O dry-run executa rollback ao final. `app/ponto/management/commands/marcar_abandono_provisorio.py:36,120-159`

Os consumidores registrados em `on_commit` executam após a confirmação do apply. O teste C5 verifica preservação do acervo, do bot e das trilhas no dry-run e no apply interrompido. `app/ponto/signals.py:289-318`, `app/ponto/tests/test_lost_update_ausencia_c5.py:379-411`

O bloqueio 1 existe nos dois modos. O apply consolida a alteração proibida. `app/ponto/management/commands/marcar_abandono_provisorio.py:131-159`

## 6. Os testes mordem? [nao verificado]

### Asserções modificadas

| Asserção | Veredicto |
|---|---|
| `_entregar`: competência verdadeira | Preservada, generalizada para empresa e ano. `app/ponto/tests/test_abandono_nucleo.py:99-108` |
| `_rodar_abandono`: igualdade das datas | Preservada. `app/ponto/tests/test_abandono_nucleo.py:110-115` |
| R5, competência 10 entregue em 23/10 | Preservados 21 e 22, um ignorado. Comparação textual mais estrita. `app/ponto/tests/test_abandono_nucleo.py:125-127` |
| Mesmo R5 em 24/10 | Preservados 21, 22 e 23, um ignorado. Comparação textual mais estrita. `app/ponto/tests/test_abandono_nucleo.py:126-128` |
| R5, competências 10 e 11 entregues em 23/10 | Preservados zero faltas e três ignorados. `app/ponto/tests/test_abandono_nucleo.py:149-158` |
| Mesmo R5 em 24/10 | Endureceu para zero faltas e quatro ignorados. `app/ponto/tests/test_abandono_nucleo.py:156-159` |
| Consultas sob trava | Preservadas e acrescidas de cardinalidade exata por competência. `app/ponto/tests/test_abandono_nucleo.py:153-157` |
| Duas empresas | Preservadas as datas, a ordem e a precedência. Acrescentada exigência da chamada coletiva de colaboradores. `app/ponto/tests/test_abandono_nucleo.py:226-237` |

Nenhuma dessas asserções afrouxou. A troca para `splitlines()` impede que a expectativa de `1` aceite `10`. `app/ponto/tests/test_abandono_nucleo.py:127-128,158-159`

### Selos novos

- T1 e T1b exigem igualdade completa das ausências e trilhas, zero chamadas à porta, cardinalidade de consulta e contador exato. Mordem a reabertura proibida de intervalo fechado e de fim derivado. `app/ponto/tests/test_abandono_nucleo.py:264-310`
- T1c exige proteção pelo maior fim entre rejeitadas. `app/ponto/tests/test_abandono_nucleo.py:313-318`
- T2 exige reabertura na linha original e somente duas novas faltas. `app/ponto/tests/test_abandono_nucleo.py:321-333`
- T3, T4 e T5 exigem a resposta correta após mudança cadastral pela porta real. A interposição acontece no mesmo processo e transação de teste, portanto a espera concorrente de duas conexões permanece [nao verificado]. `app/ponto/tests/test_abandono_nucleo.py:342-427`
- T6 protege corte personalizado e ano da competência. `app/ponto/tests/test_abandono_nucleo.py:430-442`

### Mutantes

O placar fornecido informa morte de M1–M8, M10, M12, M13 e M14, totalizando 12 mutantes. Informa também 38 testes verdes no controle e sete falhas no RED2. `x_4_placar.txt:1-15` [nao verificado]

Pela leitura, os três mutantes propostos que ficaram sem resultado no placar encontrariam estas asserções:

| Mutante | Asserção esperada |
|---|---|
| M9, consultar rejeitadas por dia | Uma única consulta. `app/ponto/tests/test_abandono_nucleo.py:293` |
| M11, multiplicar contador por dez | Comparação da linha inteira. `app/ponto/tests/test_abandono_nucleo.py:127-128` |
| M15, fixar corte 21 | Datas da virada com corte 3. `app/ponto/tests/test_abandono_nucleo.py:430-442` |

Execução desses três mutantes [nao verificado].

**Fila 2 — Lacunas do selo.**

- Sobrevive por inspeção o mutante que conserva `situacao='ativo'` na releitura, porém omite somente `usuario__isnull=False` ou `onboarding_completo=True`. A simulação de perda de elegibilidade cobre exclusivamente o desligamento. Execução do mutante [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93`, `app/ponto/tests/test_abandono_nucleo.py:418-427`
- TXT invalidado e competência reaberta continuam sem teste específico no comando. A autoridade K6 tem selos próprios de vigência, revogação e substituição. `app/ponto/tests/test_abandono_nucleo.py:99-442`, `app/folha/tests/test_k6_competencia_entregue.py:65-78`
- O caso de falta indeterminada permanece descoberto, já contabilizado no bloqueio 1. `app/ponto/tests/test_abandono_nucleo.py:249-333`

O anexo x_5 registra 21.003 testes verdes e ruff zero para o hash informado. Confirmação independente e execução própria [nao verificado]. `x_5_volta.txt:1` [nao verificado]

## 7. Leis e cortes

| Lei | Veredicto |
|---|---|
| L-007 | Cumpre a manutenção da porta de escrita e da autoria da ausência. `app/docs/LEIS.md:65`, `app/ponto/management/commands/marcar_abandono_provisorio.py:131-139`, `app/ponto/services/ausencia.py:732-740,1182-1185` |
| L-026 | Cumpre a janela pelo corte da empresa relida. `app/docs/LEIS.md:77`, `app/ponto/services/fechamento.py:1983-1988` |
| L-090 | Cumpre a competênc

[truncado em 20000 de 28931 caracteres]

## 20/12 14:37 · sessao bc0dda6c4706 · - · - · origem=Ronald (tmux)

- **Base:** a cópia não contém metadados Git acessíveis. A comparação direta com a main e com o hash informado em x_3 está [nao verificado]. O laudo dz2 comprova que a contagem por ação já existia naquela volta, sem demonstrar o comportamento do par na main. Quanto a B2, a dz2 omitia os avisos no sucesso e a dz4 pode repeti-los. (x_2, §6; `app/chamados/views_cobrar.py:230–244`).
- **Bloqueio:** ambos impedem o pouso pela prova de defeito no caminho da fatia e pelo descumprimento da entrega de motivo e contagem correta. (`CLAUDE.md:162–167`, `app/docs/BACKLOG.md:1499`).
- **Impacto:** medir colaboradores e competências distintos, pares conjuntamente validados cuja contagem diverge das PKs relidas e irmãs recusadas repetidamente no mesmo clique. A elegibilidade vem dos juízes existentes. (`app/chamados/views_cobrar.py:177–179`, `:230–244`, `app/chamados/models.py:3026`, `app/docs/CORTES.md:736`, `:743`). Sem dados de cliques e estados históricos, frequência, minutos e quantidade afetada [nao verificado]. As 105 perguntas censadas no BACKLOG não medem B1 ou B2. (`app/docs/BACKLOG.md:1499`).
- O corte `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado na cópia. Seu conteúdo está [nao verificado].

## 20/12 14:37 · sessao 4cedd1d8b5ae · - · - · origem=Ronald (tmux)

**CONTINUAR**, precedido da medida de impacto por classe causal. A contagem 3→2 não dispara o critério original do laço, embora a repetição das classes justifique esta leitura. `CLAUDE.md:212–218`

- B1 e B2 bloqueiam enquanto defeitos provados no caminho e na entrega obrigatória da O38, independentemente de preexistirem na main. A O38 exige motivo verdadeiro e toast único com contagem. `CLAUDE.md:162–167`, `app/docs/BACKLOG.md:1499`.
- Reduzir retirando a correção do inline compromete essa entrega. A solução localizada na origem atende MENOS-E-MAIS. `CLAUDE.md:175–180`.
- A medida exige colabs e minutos por competência, com estratificação pelo atributo causal e validação no universo da competência e na anterior. Os 105 registros históricos da O38 não medem os dois defeitos atuais. `app/docs/CORTES.md:736`, `app/docs/CORTES.md:743`, `app/docs/BACKLOG.md:1499`.
- O corte ENTRADA-E-LACO-POR-CLASSE-1912-1600 indicado no pedido não foi encontrado na cópia [nao verificado].
- N2 e N4 são limitações das provas descritas. N1 e N3 exigem determinar se existe bug alcançável pela porta pertinente que compromete a entrega da O38. A ocorrência natural e as condições efetivas de deploy permanecem [nao verificado]. A regra julga individualmente, exige prova pela porta ou dado real e bloqueia na dúvida. `CLAUDE.md:162–170`. [nao verificado]
- A entrega ainda compreende o RED do caso 25092 em sombra, competência trancada e aberta, com conferência da Batida e do carimbo, e smoke nas duas cascas. `app/docs/BACKLOG.md:1499`. Execução [nao verificado].

## 20/12 14:37 · sessao b0ea3ac7e0ac · - · - · origem=Ronald (tmux)

- **B1 também afeta o lote.** A validação indireta da segunda metade pode fazê-la aparecer como recusada por “Ja validada”, enquanto somente a primeira incrementa a contagem. A classificação admite perguntas de intervalo na classe A. A execução com ambas as referências permanece [nao verificado]. `app/chamados/services/validacao.py:1230–1283`, `app/chamados/tests/test_fila_validar_lote.py:90–91`.
- **B2 também afeta o lote.** Os avisos das irmãs desaparecem quando a principal grava. O teste comprova a recusa da irmã e um resultado de lote sem informações sobre essa recusa. `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`, `app/chamados/services/validacao.py:1274–1283`.
- **Detalhe e fio:** o aviso traduz a causa da primeira irmã para todos os IDs, podendo atribuir a mesma causa a recusas diferentes. Os retornos `nao_gravou` e `ok=False` omitem o campo `irmas`. `app/chamados/services/validacao.py:973–988`, `app/chamados/services/acoes_disputa.py:47–54`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.

**Correção mínima proposta:** expor o mapa de desfechos por PK já recolhido pelo serviço, separar mensagem própria e avisos por dono do erro, acumular recibos por PK e realizar uma releitura final coerente pela composta e pelos juízes existentes. Aplicar a mesma unidade ao lote, preservando as guardas e o contrato das respostas HTTP. `app/chamados/services/validacao.py:130–140,882–969,1230–1283`, `app/chamados/views_cobrar.py:211–244`.

**Leitores:** inline, lote JSON, preview, Copiloto, resposta e trilha da IA, detalhe e fio. `app/templates/chamados/partials/_lista_chamados.html:149–177`, `app/chamados/views_cobrar.py:291–297,417–421`, `app/templates/chamados/partials/_lote_preview.html:6–9`, `app/templates/core/_copiloto.html:256`, `app/core/views_ia.py:181–203`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.

**REDs:** estender a prova do par para POST inline e lote, com duas validações, duas batidas e nenhuma recusa indevida. Estender a prova de apresentação para duas principais e uma irmã recusada, exigindo uma ocorrência do aviso por PK no JSON e no toast real. Acrescentar ao teste do lote a apresentação da recusa da irmã. `app/chamados/tests/test_bug_par_projetado.py:138–153`, `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213,331–381`. Execução dos REDs [nao verificado].

## 20/12 14:37 · sessao 1ea2920edfe8 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a medicao do aval e reconferir | onde: CLAUDE.md:29

## 1. Conferência das seis divergências da V1

| Nº | Divergência de x_4 | Resolvida pela V2? | Prova em x_1 |
|---|---|---|---|
| 1 | Ordem das travas atribuída à E1 | **Sim** | “Colaborador antes de Disputa, Chamado e Pergunta, por transacao, com os donos em ordem de PK” |
| 2 | Aval E4B substituído | **Sim** | “PACOTE-0612-1205 item 3 e LIBERA-E4B-0612-1550” |
| 3 | Proibição generalizada de `on_commit` | **Sim** | “nos fluxos sujeitos ao contrato do outbox” e “respeitar os usos de on_commit previstos nos desenhos aprovados” |
| 4 | Modelo de brief sem localização provada | **Sim** | “bloco CODEX item 5(a) da skill cura-e-selos, pelo rito da petrea” |
| 5 | Contagem de verificadores | **Não — DIVERGÊNCIA** | Permanece “48 verificadores, 30 com bloqueio”. |
| 6 | Definição da medida do PRONTO | **Não — NOTA** | Permanece a redação da V1. A fórmula e a janela permitem o cumprimento, com os detalhes técnicos definidos pela sessão. |

## 2. Conferência das fontes

| Referência | Vigência e fidelidade da V2 | Fonte conferida |
|---|---|---|
| E1-ORDEM-POR-TRANSACAO | **Viva. Correta.** Colaborador primeiro, ordem por transação e PK crescente. | `app/chamados/tests/test_e1_v13_ordem.py:3-7`, `app/chamados/models.py:3241-3249,3277-3306`. |
| LEIS-MADRUGADA-2711-0825, item 4 | **Viva. Correta.** O chamador adquire a trava da Empresa antes do dono, e a porta confere. | `app/docs/PROMPTS.md:3122`, `app/folha/export.py:599-618,650-665`, `app/chamados/tests/test_e4c_f5_c4_red.py:1128-1149`. |
| PACOTE-0612-1205, item 3 | **Vigente no escopo citado.** Objetivo de evitar veto silencioso e proibição de travar toda Empresa em toda regen. A escolha do mecanismo foi delegada ao Code. | x_2 `PROMPTS.md:3574`. |
| LIBERA-E4B-0612-1550 | **Correta.** Aprovou a solução técnica do outbox. O consumidor executa o recálculo em transação própria, com tratamento do veto. | `app/docs/PROMPTS.md:3591`, x_2 `RELATO.md:529`, `app/chamados/reconciliador.py:1744-1770`. |
| O-OUTBOX-CONTRATO-DE-ENTRADA | **Vivo. Correto.** Evento durável no mesmo atomic da lavra, processamento posterior pelo consumidor. | `app/docs/CORTES.md:565`, x_2 `CORTES.md:567`, `app/ponto/portas/celula.py:1557-1566`, `app/chamados/reconciliador.py:1655-1666`. |
| ATOMICIDADE-DA-PORTA | **Viva. Correta.** Transação, selo AST e prova por `TransactionTestCase`. | `app/docs/PROMPTS.md:1327`, `bin/tests/test_atomicidade_da_porta.sh:2-14,90-106`. |
| PORTA-CONFERE-TRAVA | **Viva como conduta implementada.** Obra fechada como feita. A guarda confirma a trava do dono. | x_2 `BACKLOG.md:2140`, `app/docs/CORTES.md:710`, `app/chamados/services/trava_do_colaborador.py:92-112`. |

A ressalva sobre `on_commit` é necessária e correta. Há usos expressamente previstos no FECHAMENTO-ONLINE, no E2 e no próprio registro das travas. (`app/ponto/services/fechamento.py:2184-2200,2282-2284`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:1-9`, `app/chamados/services/trava_do_colaborador.py:78-84`.)

**Nota de precisão:** O-OUTBOX-CONTRATO-DE-ENTRADA consta formalmente entre os cortes classificados como atos em `app/docs/LEIS.md:212,391`. Sua utilização como referência de desenho aprovado está correta.

## 3. Recontagem de x_3

Critério adotado: uma colheita direta de `verif_*/r.rc` por resultado, entre 19/12 às 19h e 20/12 às 14h. Referências a lançamentos, verificadores futuros e repetições narrativas foram excluídas.

| Resultado | Quantidade | Linhas do x_3 |
|---|---:|---|
| Com bloqueio | 24 | 649, 668, 673, 702, 714, 739, 900, 992, 1021, 1025, 1040, 1067, 1109, 1131, 1219, 1225, 1233, 1306, 1333, 1339, 1341, 1376, 1384, 1401 |
| Sem bloqueio | 19 | 631, 632, 675, 781, 786, 855, 859, 877, 919, 922, 923, 972, 987, 1058, 1080, 1108, 1182, 1362, 1444 |
| RC 0 sem veredito informado | 1 | 1164 |
| Não abertos | 7 | 621, 704, 910, 1013, 1135, 1291, 1313 |
| Superado, RC 9 | 1 | 1300 |
| **Total** | **52** | |

O registro adicional da pr3 confirma uma colheita às 08:14 com sete bloqueios (x_3 `RELATO:21`). Incluindo-o, temos:

- **53** retornos registrados.
- **44** laudos com veredito conhecido.
- **25 com bloqueio e 19 sem bloqueio**, respectivamente 56,8% e 43,2%.

A origem dos 48/30 no RELATO integral permanece [nao verificado].

A recorrência da escrita concorrente está demonstrada por exemplos de savepoint, releitura sob trava, inversão da ordem e efeito anterior ao commit (x_3 `RELATO:649,702,1131,1225,1306,1376`). A proporção “perto de metade” permanece [nao verificado]. [nao verificado]

**Classificação — DIVERGÊNCIA.** A cifra é apresentada como medida factual que fundamenta a conduta. Embora nenhuma condição do PRONTO dependa de atingir determinado percentual, a LEI-AKITA 8 exige correspondência entre o rótulo, a conta e o universo medido (`CLAUDE.md:29-30`, `app/docs/LEIS.md:61`). A cifra precisa ser corrigida ou retirada antes do registro.

## 4. Viabilidade do PRONTO

**Cumprível com os mecanismos de registro existentes.** A existência integral dos registros necessários para a janela histórica permanece [nao verificado].

A V2 fixa em x_1:

- Unidade de rendimento — verificadores sem bloqueio sobre o total.
- Janela — 24 horas anteriores e 24 posteriores à entrada em vigor da conduta.
- Unidade complementar — bloqueios que citam cada lei.

A sessão pode definir, pela PARADA 5, o instante de referência, as fronteiras das janelas, a identificação de chamadas distintas, o tratamento de retornos sem laudo e a contagem de citações por achado. (`.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

Existem fontes apropriadas para essa decisão técnica:

- `chamadas.log`, com identificação das chamadas e seus resultados (`bin/codex_limite_estado.py:49-79`).
- Laudos com contagem explícita de bloqueios (`.claude/skills/codex-e-agentes/SKILL.md:61-69`).
- Registro de triagem por chamada (`bin/disjuntor.py:1678-1682,1701-1728`).

**NOTA:** Recomendo contar os laudos concluídos de todas as voltas, preservando a mesma unidade nos dois períodos. O contador existente de chamadas inclui qualquer RC (`bin/codex_limite_estado.py:71-79`). As exclusões precisam constar da medida, conforme o contrato de entrada de métricas da skill (`.claude/skills/cura-e-selos/SKILL.md:16`).

## 5. Local, rito e selos

**O local existe.** O CODEX 5(a) já exige leis dos sítios tocados e conferência da ordem das travas (`.claude/skills/cura-e-selos/SKILL.md:38-45`).

**Aplica-se o rito da pétrea.** Para esta conduta, posterior ao corte de 12/12, o Codex constrói na cópia e o opus realiza a conferência final completa, com `APROVA-DIFF` antes do merge. (`CLAUDE.md:293-306`.)

**Há um detalhe de referência a observar.** O selo das regras preservadas:

- Congela as linhas existentes de CLAUDE.md e das skills em `claude_md_linhas.ref` (`bin/tests/test_claude_md_regras_preservadas.sh:116-121`).
- Mecanicamente, acusa linhas antigas que desapareceram. Uma inserção aditiva preserva essa condição (`bin/tests/test_claude_md_regras_preservadas.sh:125-128`).
- Prescreve regravar a referência no mesmo commit quando houver mudança legítima do texto por aval (`bin/tests/test_claude_md_regras_preservadas.sh:120-121`).

A atualização estritamente aditiva da referência, pelo rito existente, é compatível com a proibição de alterar selo ou teto. Preserva os critérios do próprio selo. (`bin/tests/test_claude_md_regras_preservadas.sh:116-128`.)

## 6. Confronto com os cortes vivos

- **Moratória de ferramenta.** A condição de encerramento foi satisfeita pelos pousos do comboio. O BACKLOG registra expressamente a queda da trava. (`app/docs/BACKLOG.md:1198,1530,2561,3376`.)
- **CONSTRUTOR-COM-RECORTE-1912-1620.** A independência do verificador continua exigida. A inclusão da conferência explícita das leis é compatível com esse corte e com a conferência já prevista no CODEX 5(a). (`app/docs/CORTES.md:860`, `.claude/skills/cura-e-selos/SKILL.md:38-45`.)
- **Lei nova.** A conduta aplica referências preexistentes, conforme a LEI-AKITA 4 e o objetivo de x_1. (`CLAUDE.md:21-23`.)

## DIVERGÊNCIA

**D1 — Medição afirmada sem correspondência demonstrada na fonte fornecida.** A V2 conserva os números 48/30 e a proporção aproximada por classe, apesar da divergência demonstrada na recontagem de x_3. (`CLAUDE.md:29-30`.)

**Frase corrigida:**

> Na amostra fornecida do RELATO de 19/12 19h a 20/12 14h, 25 dos 44 laudos com veredito conhecido apresentam bloqueio. Há casos comprovados de escrita concorrente, ordem de travas e efeitos fora da transação. A contagem integral e a distribuição por classe serão conferidas na fonte.

## NOTAS

- O item 6 da V1 pode ser resolvido pela PARADA 5, sem novo aval de mérito.
- A guarda `exigir_colaboradores_travados` confirma a trava. A releitura está em `donos_relidos_sob_a_trava` (`app/chamados/services/trava_do_colaborador.py:92-112`).
- Existe também `exigir_entrega_travada`, inclusive com conferência da ordem (`app/folha/export.py:650-665`).
- A execução dos selos, a autorização do atalho e o conteúdo integral dos dois laudos mencionados em x_1 permanecem [nao verificado].

Nenhuma outra divergência material identificada nas fontes examinadas.

## Parágrafo exato para a skill

> Todo brief de construtor cujo diff toca porta de escrita cita, com arquivo:linha, as leis e cortes aplicaveis: ATOMICIDADE-DA-PORTA, E1-ORDEM-POR-TRANSACAO, PORTA-CONFERE-TRAVA, LEIS-MADRUGADA-2711-0825 item 4, O-OUTBOX-CONTRATO-DE-ENTRADA e PACOTE-0612-1205 item 3 com LIBERA-E4B-0612-1550. Usa as guardas existentes onde cabem e pergunta: o cadastro usado na decisao e relido sob a trava? Respeita os usos de on_commit previstos nos desenhos aprovados. O verificador confere o diff independentemente e nomeia a lei ou corte violado nos bloqueios correspondentes.

## 20/12 14:36 · sessao 90af1b5129bd · BECO-FATIA-3-EXPORT-FORA · sonda · origem=Code

RESUMO: achado | proximo: abrir contrato e completar envelope das comps 11/12 antes do pouso | onde: app/folha/export.py:1426

## 1. Integridade da sonda

| Competência | Universo | Varridos | Erros |
|---|---:|---:|---|
| 10/2026 | 1.016 | 1.016 | Zero |
| 11/2026 | 1.016 | 1.016 | [nao verificado] |
| 12/2026 | [nao verificado] | [nao verificado] | [nao verificado] |

O envelope termina no meio de `pos_demissao_cura` da competência 11. A execução completa, o código de saída e eventual prazo excedido estão [nao verificado].

Os números abaixo são os fornecidos pelo envelope. A conferência independente do script `sonda.py` está [nao verificado]. As referências identificam os sítios correspondentes no código.

## 2. Efeito por competência e sítio

P/R = minutos previstos/realizados lavrados nos dias apontados.

| Comp. | Sítio e causa | Colabs | Dias | Minutos P/R |
|---|---|---:|---:|---:|
| 10 | Retenção acrescenta | 2 | 2 | 1.248/300 |
| 10 | Raio-X acrescenta | 2 | 2 | 1.248/300 |
| 10 | Informativo rescisão retira | 19 | 19 | 9.795/0 |
| 10 | Informativo rescisão acrescenta | 1 | 1 | 720/0 |
| 10 | Borda dispensa indevida | 10 | 10 | 5.300/2.800 |
| 10 | Prontidão — recorte inclui fora | 34 | 34 | 11.303/0 |
| 10 | Prontidão — recorte perde dentro | 6 | 79 | 56.112/53.749 |
| 11 | Informativo rescisão retira | 8 | 8 | 3.680/0 |
| 11 | Borda dispensa indevida | 8 | 8 | 4.660/1.326 |
| 11 | Demais contadores | [nao verificado] | [nao verificado] | [nao verificado] |
| 12 | Todos os sítios | [nao verificado] | [nao verificado] | [nao verificado] |

Referências dos sítios: `app/folha/export.py:1350`, `:1389`, `:1472`, `:1257`, `app/folha/fora_da_folha.py:119`, `app/folha/views.py:632`.

### IDs — competência 10

- **Retenção e Raio-X:** 866 (29/09), 993 (15/10). Mesmos dois casos. `app/folha/fora_da_folha.py:125`.
- **Borda:** 104, 408, 441, 457, 746, 929, 939, 954, 963, 977. `app/folha/export.py:1472`.
- **Informativo acrescenta:** 741 (04/10). `app/folha/export.py:1389`.
- **Informativo retira:** 228, 325, 370, 400, 417, 576, 643, 666, 667, 782, 786, 840, 863, 931, 946, 951, 955, 970, 997. `app/folha/export.py:1389`.
- **Recorte inclui fora:** 126, 138, 228, 325, 338, 367, 370, 388, 400, 417, 422, 432, 443, 576, 643, 666, 667, 698, 744, 782, 786, 840, 855, 863, 890, 931, 942, 943, 946, 951, 955, 959, 970, 997. `app/folha/export.py:1263`.
- **Recorte perde dentro:** 60, 97, 639, 741, 866, 993. `app/folha/export.py:1268`.

A mudança efetiva do percentual de prontidão permanece [nao verificado]. A função utiliza valores materializados quando disponíveis e limita o percentual a 100%. `app/folha/export.py:1222`, `:1254`, `:1281`.

### IDs — competência 11

- **Borda:** 79, 343, 518, 769, 884, 912, 981, 984. `app/folha/export.py:1472`.
- **Informativo retira:** 292, 318, 373, 427, 569, 967, 1033, 1043. `app/folha/export.py:1389`.

### Pós-demissão

| Comp. | Classe | Colabs | Dias | Minutos P/R |
|---|---|---:|---:|---:|
| 10 | Cura | 347 | 9.886 | 22.260/0 |
| 10 | DP | 11 | 310 | 19.650/6.727 |
| 11 | Cura | 400 | 11.589 | 18.900/0 |
| 11 | DP | [nao verificado] | [nao verificado] | [nao verificado] |
| 12 | Ambas | [nao verificado] | [nao verificado] | [nao verificado] |

Os 347 e 400 representam o universo classificado como cura pela sonda. O efeito individual no TXT ou na prontidão desses universos está [nao verificado]. O leitor já classifica os dias fora do vínculo. `app/escala/services/leitor_celula.py:45`, `:517`.

IDs DP da 10: **41, 279, 457, 510, 676, 681, 743, 746, 851, 890, 904**. IDs de cura constam integralmente nos respectivos campos `pos_demissao_cura.ids` do envelope.

### TXT

| Comp. | Colabs com TXT alterado, gravado | Colabs com TXT alterado, lido | Linhas retiradas/acrescentadas | TXT já entregues afetados |
|---|---|---|---|---|
| 10 | 2 — 866, 993 | 2 — mesmos IDs | 4/0 em cada leitura | [nao verificado] |
| 11 | 1 — 993 | 1 — mesmo ID | [nao verificado] | [nao verificado] |
| 12 | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |

Os casos visíveis passam de `entra` a `fora`. A montagem exclui esses colaboradores em `app/folha/export.py:829` e `:840`.

A prova de alteração de TXT já entregue exigiria a comparação com o registro vigente por empresa e competência. `app/folha/export.py:668`, `:743`, `:785`. O envelope não fornece essa prova [nao verificado].

## 3. ENTRADA-DE-OBRA

**Passa.** Somente na competência 10 há 22 colaboradores distintos com alteração efetiva na retenção ou no informativo rescisão, sendo dois na retenção e vinte no informativo. Incluindo a dispensa indevida de borda, são 32 distintos. Contagem derivada dos IDs fornecidos. `app/folha/export.py:1350`, `:1389`, `:1472`.

Dinheiro errado já exportado permanece [nao verificado]. A entrada pelo critério quantitativo está satisfeita.

## 4. Contrato da obra

| Sítio | Contrato |
|---|---|
| Retenção e informativo | `_dias_sem_decisao` consulta o juiz T4.2 `_fora` pela ata e data, conservando a lista única dos dois consumidores. `app/folha/export.py:1426`, `app/escala/services/leitor_celula.py:38` |
| Borda da demissão | Respeitar `DENTRO`, `FORA_NA_BORDA`, `POS_DEMISSAO_CURA` e `POS_DEMISSAO_DP`, inclusive o fato lavrado e a lâmpada dispensada. `app/escala/services/leitor_celula.py:15`, `:60` |
| Raio-X | Consumir a mesma classificação e os mesmos dias publicados pela retenção. `app/folha/fora_da_folha.py:119`, `app/folha/views.py:632` |
| Prontidão | Usar o vínculo julgado e os mapas de minutos da grade da célula, incluindo abonos, limite diário e denominador zero. `app/folha/export.py:1257`, `app/ponto/services/dia_pago.py:399` |

**Casos RED exigidos**

- 866 em 29/09 e 993 em 15/10 — retenção, Raio-X, classificação e linhas TXT concordam. `app/folha/export.py:1096`, `app/folha/fora_da_folha.py:125`.
- 104 em 24/09 — fato lavrado na borda conserva o dia dentro. Testar também a borda com ausência abonada e lâmpada dispensada. `app/escala/services/leitor_celula.py:60`.
- 228 em 15/10 e 741 em 04/10 — retirada e acréscimo no informativo, sem retenção do desligado. `app/folha/export.py:1380`, `:1389`.
- Pós-demissão sem batida apurável recebe cura. Com batida apurável recebe tratamento DP e conserva a ocorrência para investigação. `app/escala/services/leitor_celula.py:45`, `app/ponto/services/cartorio.py:1750`.
- 60 e 97 — prontidão conserva os dias de trabalho do recorte, com paridade entre leitura e materialização. `app/ponto/services/dia_pago.py:399`, `app/ponto/services/fechamento.py:1319`.

**Dependências de pouso** [nao verificado]

- **INTERVALO:** repetir o RED de pausa isolada e o comparativo monetário após o pouso da autoridade do intervalo. `app/folha/export.py:1286`, `:1332`.
- **COMPETENCIA:** integrar a guarda unificada da competência paga antes de liberar qualquer escrita. `app/folha/export.py:668`, `app/docs/BACKLOG.md:2546`.

**Vedação absoluta:** nenhuma regravação de competência exportada. Divergências históricas seguem para conferência do DP, usando comparação de leitura com o TXT vigente. `app/folha/export.py:743`, `:802`.

O contrato pode avançar pelo critério quantitativo demonstrado. A cobertura integral das competências 11 e 12 e o impacto sobre TXT entregues continuam [nao verificado].

## 20/12 14:34 · sessao 206aa2628603 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: redesenhar | proximo: retirar a dependencia do contexto agregado e devolver a cura ao emissor e as portas de escrita | onde: app/chamados/services/disputa_emissao.py:758

**DECIDIDO PELA LEI CLAUDE.md:159-181 e L-123: redesenhar | contestavel.**

Os três bloqueios da or8 procedem por leitura. Dois retomam classes já encontradas na or7. O terceiro expõe uma janela que a segunda transação diminuiu, mas deixou aberta. A obra tem impacto suficiente para continuar existindo. O desenho atual necessita de revisão antes de outra volta de construção. `app/chamados/models.py:2602-2625`, `app/chamados/reconciliador.py:1885-1923`, `app/ponto/portas/celula.py:267-279`, `app/docs/BACKLOG.md:3448`.

A conferência usou exclusivamente os quatro anexos e a cópia or8. Execução independente dos contraexemplos, certificação do hash e comparação direta com a main [nao verificado].

## 1. Os três bloqueios

### A. Sobrescrita concorrente do contexto — CONFIRMADO

A trava do agregador protege contra outros agregadores. Os escritores externos podem chegar com uma instância antiga da disputa e gravar o JSON inteiro. `app/chamados/services/disputa_emissao.py:579-634`, `app/chamados/models.py:2577-2625`.

**Intercalação:**

1. O alerta carrega a disputa aberta por `gps_mock`. Nenhuma trava explícita protege essa leitura até a escrita posterior. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`.
2. Uma emissão toma Colaborador e Disputa, agrega as entradas A e B e cria as perguntas correspondentes. Confirma a transação. `app/chamados/services/disputa_emissao.py:579-634`, `:811-827`.
3. A saída fecha A. Outra emissão toma as mesmas travas, apresenta somente B e conserva A no histórico `entradas_denunciadas`. `app/ponto/registro_batida.py:222-229`, `app/chamados/services/disputa_emissao.py:599-634`.
4. O alerta retoma sua instância antiga. Seu `UPDATE` pode até esperar pela linha da Disputa, mas, ao executá-lo, continua utilizando o JSON antigo. Desaparecem as evidências acrescentadas nas emissões. `app/chamados/models.py:2620-2625`.
5. O callback toma Colaborador e relê as perguntas. Sem a evidência de A, a descoberta retorna vazia ou encontra somente B aberta. A continua viva no cenário sem célula e sem chamado-destino, com pai de `gps_mock`. `app/chamados/reconciliador.py:1859-1887`, `app/chamados/catalogo/premissa.py:46-68`.

O cenário permanece possível se o escritor externo ocorrer antes da segunda descoberta da or8. Adquirir Empresa e Colaborador novamente não recupera informação já sobrescrita. `app/chamados/reconciliador.py:1982-1992`.

### B. Nova entrada depois da leitura das abertas — CONFIRMADO

A trava de Colaborador usada na emissão e na retratação ainda permite que a batida de chão seja inserida por outra conexão. O teste concorrente existente comprova a visibilidade da batida enquanto seu callback espera a trava do colaborador. `app/ponto/registro_batida.py:222-229`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:494-503`.

**Intercalação:**

1. O primeiro ato encontra A fechada e uma pergunta candidata à retratação. Libera Colaborador. `app/chamados/reconciliador.py:1967-1973`.
2. O segundo ato toma Empresa e Colaborador. Captura o relógio e relê as abertas, obtendo conjunto vazio. `app/chamados/reconciliador.py:1982-1992`, `:1885-1887`.
3. Outra conexão insere B retroativa, posterior à saída de A, pertencente ao mesmo dia D e anterior ao relógio capturado. O INSERT não exige aquelas duas travas. A API admite retroatividade de até 48 horas. `app/api/hora_do_aparelho.py:63`, `:141-146`, `app/ponto/registro_batida.py:222-229`.
4. A consulta seguinte recebe os PKs denunciados e o conjunto anteriormente lido das abertas. B ainda está ausente dos parâmetros, mesmo que sua batida já esteja no histórico. D permanece candidato. `app/chamados/reconciliador.py:1888-1893`.
5. A retratação toma Disputa, Chamado e Pergunta, consulta C6, resposta, materialização e a cerca. A condição sobre entradas abertas não é conferida novamente. Grava a via terminal. `app/chamados/reconciliador.py:1910-1923`, `app/chamados/models.py:3950-3983`.

A geometria de uma primeira entrada fechada e uma segunda aberta no mesmo dia já aparece na fixture. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:260-274`.

### C. Inversão de travas na declaração de folga — CONFIRMADO

Há um detalhe adicional ao laudo x_2. A validação já adquire Colaborador antes de chegar ao ramo que aceita folga. Corrigir somente `_escrever_folga` seria tarde demais para esse produtor. `app/chamados/services/validacao.py:756-760`, `:799-800`.

| Passo | Retratação | Declaração de folga |
|---|---|---|
| 1 | Primeira descoberta sob Colaborador, seguida de liberação. | |
| 2 | | Adquire Colaborador na validação. |
| 3 | Adquire Empresa e espera Colaborador. | Mantém Colaborador. |
| 4 | Continua esperando. | Escreve a folga e alcança a regeneração das células. |
| 5 | Mantém Empresa. | A regeneração, encontrando cobrança viva, solicita Empresa. |

Referências da sequência: `app/chamados/reconciliador.py:1967-1985`, `app/chamados/services/validacao.py:589-597`, `:756-760`, `app/ponto/services/declarar_dia.py:179-193`, `app/escala/folgas.py:308`, `:353-359`, `app/ponto/portas/celula.py:267-279`.

As duas conexões formam um ciclo de espera entre travas de linha reais, adquiridas por `SELECT FOR NO KEY UPDATE`. `app/folha/export.py:612-614`, `app/chamados/models.py:3301-3306`.

A eventual vítima pode ser a retratação, que registra o erro e abandona a tentativa, ou a declaração, que pode retornar recusada. `app/chamados/reconciliador.py:1997-1998`, `app/ponto/services/declarar_dia.py:164-173`.

## 2. Origem dos defeitos e regra de bloqueio

O PRINCIPIO distingue o rito pelo caminho e o bloqueio pelo achado. Bug provado no caminho da fatia, regressão da volta, corrupção silenciosa e escrita em exportada são critérios de bloqueio. Dúvida bloqueia. `CLAUDE.md:159-168`.

| Bloqueio | Preexistência e crescimento | Critério do PRINCIPIO |
|---|---|---|
| A | A escrita integral de contexto é preexistente. A or8 acrescenta informação da qual depende a retratação, ampliando a consequência da sobrescrita. `app/chamados/models.py:2577-2625`, `app/chamados/services/disputa_emissao.py:599-634`. | **Corrupção silenciosa de dado** e bug no caminho da fatia. |
| B | A janela pertence à retratação introduzida pela obra e já estava na or7. A segunda descoberta da or8 conserva a separação entre a leitura das abertas e a escrita. `app/chamados/reconciliador.py:1885-1923`. | **Bug no caminho da fatia**, com gravação de uma retratação cuja premissa pode ser falsa. |
| C | A inversão da folga é anterior à or8. A or8 acrescenta outro participante Empresa → Colaborador e outra oportunidade de formar o ciclo. `app/ponto/portas/celula.py:267-279`, `app/chamados/reconciliador.py:1982-1985`. | **Regressão da volta**, pelo novo caminho de retratação que pode sofrer ou provocar o deadlock, além da dúvida quanto ao alcance da inversão preexistente. |

**Ressalva importante sobre C.** O mesmo gesto de registrar uma batida já possui um caminho independente que adquire Empresa e Colaborador para o mensal. `registrar_batida` aciona `_fechamento_por_evento`, que passa `serializar=True`. O mensal adquire as duas travas antes de julgar a competência. Portanto, a declaração de folga já encontra um participante capaz de fechar o ciclo nesse caminho da cópia. `app/ponto/registro_batida.py:228-229`, `:267-277`, `app/ponto/services/fechamento.py:2258-2268`, `:2334-2341`.

O delta x_4 confirma a introdução do participante específico da retratação na or8. A presença dos mesmos trechos, com as mesmas condições de execução, na main está [nao verificado].

Em particular, não atribuo à obra a invenção da inversão da folga. A regressão demonstrada pela or8 está na composição nova com a retratação. `app/ponto/services/declarar_dia.py:188-193`, `app/chamados/reconciliador.py:1982-1998`.

Dinheiro errado, alteração efetiva em competência exportada, deadlock efetivamente ocorrido e incidência desses três entrelaçamentos na frota [nao verificado].

A corrida direta da exportação apontada na or7 fica protegida no desenho da or8 pela aquisição de Empresa antes da cerca. Essa proteção precisa continuar valendo em qualquer desenho que preserve a retratação. `app/chamados/reconciliador.py:1982-1995`, `app/chamados/services/fio.py:1711-1765`.

## 3. QUANTO AFETA

### Impacto da obra original

O registro de 17/12 contém:

- **26 colaboradores** com o problema.
- **43 perguntas vivas com par noturno**.
- Um caso individual documentado, pergunta 52340, do dia 31/10, com o par 142873 → 143189.

`app/docs/BACKLOG.md:3448`.

O laudo x_3 também relata diferenças de pertencimento entre os pareadores, com 1.705 entradas exclusivas do cru e 697 exclusivas da autoridade histórica. A distribuição por colaborador e dia está [nao verificado].

As 43 perguntas não permitem determinar quantos pares distintos de colaborador e dia existem. Quantidade exata de dias, minutos por competência e impacto atualizado em 20/12 [nao verificado].

Também não há prova de que as 43 seriam automaticamente retiradas pela or8. A retratação exige evidência de PK, elegibilidade da pergunta e passagem pela cerca. `app/chamados/reconciliador.py:1861-1893`, `:1916-1924`.

A medida registrada de 26 pessoas supera o limite de dez da ENTRADA-DE-OBRA. Existe fundamento para a obra de prevenção da cobrança indevida. `CLAUDE.md:233-238`, `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:3448`.

O identificador exato `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado nos quatro documentos vivos pesquisados. Seu texto específico está [nao verificado]. Aplico o LACO-MEDE-IMPACTO localizado em `app/docs/CORTES.md:736` e a cura por classe da L-123 em `app/docs/LEIS.md:146`.

### Contagens de leitura para as três janelas

| Janela | Contagem de exposição pela autoridade existente |
|---|---|
| A — contexto | Disputas abertas alcançadas pelos escritores de alerta, N3, correção e foto, contendo perguntas `orfao_14h` vivas e evidência compartilhada. Contar disputas, colaboradores e dias, destacando perguntas sem célula e sem chamado-destino. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`, `app/chamados/reconciliador.py:1861-1887`. |
| B — nova entrada | Colaborador-dia com pergunta `orfao_14h`, entrada denunciada fechada e outra entrada aberta no mesmo dia pela autoridade histórica. Examinar também perguntas com decisão `entrada_fechada` e entrada aberta posterior. `app/chamados/reconciliador.py:1885-1893`, `:1921-1923`, `app/ponto/utils_turno_orfao.py:9-16`. |
| C — travas | Colaboradores que simultaneamente pertencem ao universo de candidatas à retratação e possuem declaração de folga capaz de provocar relavra com cobrança viva de batida. Contar colaboradores, empresas e dias. `app/chamados/reconciliador.py:1861-1893`, `app/ponto/services/declarar_dia.py:188-193`, `app/ponto/services/cartorio.py:133-156`. |

Essas contagens mediriam exposição. O número de sobrescritas já consumadas, a ordem efetiva de commits e a quantidade de deadlocks não podem ser demonstrados por uma fotografia atual dos registros. Resultados dessas medições [nao verificado]. A lei manda medir pela função real, conforme `CLAUDE.md:25-27` e `app/docs/LEIS.md:61`.

### Em B, a pergunta se perde para sempre?

**Não.** A via `motivo_retratado` exclui a pergunta antiga do domínio da identidade do fato, permitindo que outra pergunta nasça pelo mesmo motivo e dia. Essa exclusão também existe no dedup da emissão e no índice da identidade. `app/chamados/models.py:2988-2992`, `:3394-3404`, `:4434-4440`, `app/chamados/services/disputa_emissao.py:438-450`.

Uma emissão posterior volta a gerar perguntas mesmo quando o motivo já existe na disputa. Se B for denunciada e passar pelas guardas, uma nova pergunta pode nascer. `app/chamados/services/disputa_emissao.py:758-785`, `:811-827`.

Há condições para isso. A entrada precisa alcançar o universo da detecção e não ser silenciada pelas demais guardas, entre elas a faixa de horas e a justificativa pendente. `app/ponto/utils_turno_orfao.py:31-64`, `app/chamados/detector_anomalias.py:29-53`.

Portanto, a perda definitiva da possibilidade de cobrança não procede. O carimbo indevido da pergunta antiga continua sendo uma alteração incorreta. A ocorrência garantida de uma próxima emissão apta está [nao verificado].

## 4. Comparação com os bloqueios da or7

| or8 | Mesma classe da or7? | Trecho determinante |
|---|---|---|
| A | **Sim.** Perda da associação necessária à retratação. | x_3 B1: “Outra emissão pode substituí-la antes dessa leitura”. x_1 A1: “Uma anotação concorrente pode apagar a evidência preservada pela or8”. `app/chamados/services/disputa_emissao.py:599-634`, `app/chamados/models.py:2620-2625`. |
| B | **Não, como causa imediata.** É outra janela da mesma família de concorrência. | x_3 B1 descreve perda de testemunha por atualização do contexto. x_1 A2 coloca a mudança do fato real depois da leitura das abertas. `app/chamados/reconciliador.py:1872-1893`. |
| C | **Sim, como classe de ordem e alcance das travas.** | x_3 B2: “A retratação nova pode atravessar a entrega da competência”. x_2 B-OR8-1: “A declaração de folga conserva a ordem inversa”. `app/chamados/services/fio.py:1733-1737`, `app/chamados/reconciliador.py:1982-1985`, `app/ponto/portas/celula.py:267-279`. |

A or8 resolveu a substituição de evidência pelo próprio agregador e introduziu a serialização direta com a entrega. Os bloqueios sobreviventes mostram que as curas alcançaram participantes específicos, enquanto outros escritores e outras composições ficaram fora. `app/chamados/services/disputa_emissao.py:595-634`, `app/chamados/models.py:2602-2625`, `app/chamados/reconciliador.py:1982-1992`.

## 5. Escolha do caminho

### CONTINUAR com a or9 sobre o desenho atual

Seria necessário corrigir os escritores de contexto, fechar a concorrência com a inserção de Batida, preservar a associação individual da evidência e corrigir a aquisição invertida de travas. A correção de qualquer um desses pontos isoladamente deixa os demais contraexemplos. `app/chamados/models.py:2422-2438`, `:2577-2625`, `app/chamados/reconciliador.py:1872-1923`, `app/ponto/registro_batida.py:222-229`, `app/ponto/portas/celula.py:267-279`.

Pesa ainda o crescimento indefinido de `entradas_denunciadas`, cuja evidência antiga pode atingir uma pergunta posterior da fábrica pelo simples compartilhamento de dia. `app/chamados/services/disputa_emissao.py:599-634`, `app/chamados/services/fabrica_da_celula.py:139-175`, `app/chamados/reconciliador.py:1872-1893`.

**Descarto continuar por remendos nesse desenho**, pela exigência de cura na origem e por classe. `CLAUDE.md:11-24`, `app/docs/LEIS.md:146`.

### REDUZIR à prevenção da emissão

Há um recorte reconhecível que corresponde diretamente ao registro da obra:

- Detector consulta a geometria histórica.
- Emissor descarta evidência que já perdeu sua premissa.
- As APIs devolvem os motivos efetivamente emitidos.
- A classe da pergunta falsa é prevenida na origem.

`app/docs/BACKLOG.md:3448`, `app/ponto/utils_turno_orfao.py:9-42`, `app/chamados/services/disputa_emissao.py:758-835`, `app/api/views.py:759-814`, `app/api/views_core.py:748-803`.

Esse recorte pode dispensar `entradas_denunciadas`, a retratação nova e seus dois atos. Pesa contra a redução imediata o contraexemplo em que o emissor lê A aberta e a saída é confirmada antes de a pergunta nascer. O teste existente foi construído precisamente para essa concorrência. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470-516`.

Reduzir ao caso comum e declarar a classe curada deixaria esse caso no próprio emissor. O PRINCIPIO exige que o bug provado no caminho da fatia seja enfrentado. `CLAUDE.md:163-168`.

### REDESENHAR — escolha

O primeiro objetivo do redesenho deve ser recuperar a simplicidade do recorte preventivo, com a proteção concorrente na origem. A parte que pretende retirar automaticamente perguntas persistidas deve usar a identidade e a autoridade reais de cada pergunta. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:11-24`, `app/docs/LEIS.md:65`.

**Um desenho sem contexto histórico agregado e sem segunda descoberta é sustentável como direção, com as seguintes condições.**

1. A emissão continua lendo a autoridade histórica sob sua guarda existente. A janela entre essa leitura e o nascimento precisa ser enfrentada na origem da mudança do fato. `app/chamados/services/disputa_emissao.py:707-734`, `:758-796`, `app/ponto/registro_batida.py:222-229`.
2. A retirada de uma pergunta persistida pela ata utiliza as autoridades já existentes de lâmpada, vitalidade e veredito. `app/chamados/reconciliador.py:344-418`, `:1372-1418`.
3. A pergunta sem célula exige prova de associação ao fato particular. O motivo `orfao_14h` também é utilizado pela fábrica e para saída sem entrada. A ausência genérica de entrada aberta no dia não basta para retratar todas essas perguntas. `app/api/views.py:627-650`, `app/chamados/services/fabrica_da_celula.py:139-176`, `app/chamados/reconciliador.py:371-404`.
4. Se permanecer necessária uma retirada automática sob Empresa e Colaborador, usar um único ato pós-commit, relendo a empresa sob as travas na ordem existente, como faz `_colaborador_do_evento_travado`. Isso elimina a primeira descoberta transacional da or8. `app/ponto/services/fechamento.py:2323-2341`.

O quarto ponto, isoladamente, não resolve a corrida da inserção. Para obter serialização real, todas as mutações pertinentes do fato teriam de participar da proteção. A criação de Batida constitui a exceção demonstrada, e a lei preserva o registro de chão. `app/ponto/registro_batida.py:222-241`, `CLAUDE.md:120-121`.

Não está demonstrada uma associação individual já disponível para toda pergunta da família MARCO. O campo `batida_origem` tem semântica reservada à família BATIDA. Apropriá-lo para guardar a testemunha de `orfao_14h` exige revisão de contrato. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045`.

A proposta de redesenho, portanto, mantém a prevenção como núcleo. A retirada automática do passivo sem célula fica condicionada à prova da associação e da concorrência pela porta real. Os casos medidos permanecem na lista nominal de tratamento do DP enquanto essa retirada não estiver certificada, conforme o tratamento por dono e horizonte. `app/docs/LEIS.md:124`, `:147`, `app/docs/BACKLOG.md:3448`.

Comprovação integral de um desenho que simultaneamente dispense a evidência agregada, preserve toda retirada automática sem célula e feche a concorrência sem comprometer a batida de chão [nao verificado].

## 6. Menores curas na origem e REDs

Estes são os conjuntos mínimos identificados caso a respectiva operação permaneça na fatia. Todos os REDs abaixo são especificações de testes cuja falha é prevista pela leitura. Execução [nao verificado]. [nao verificado]

### A. Escrita concorrente do contexto

**Cura da classe:** fazer os escritores releem o estado corrente dentro de um atomic sob a guarda existente Colaborador → Disputa, preservando a semântica de primeira anotação, renovação e retirada de motivo.

| Sítio | Mudança |
|---|---|
| `app/chamados/models.py:2577-2607` | `anotar_contexto` decide e grava sobre o contexto relido. |
| `app/chamados/models.py:2620-2625` | `renovar_contexto` decide e grava sobre o contexto relido. |
| `app/chamados/models.py:2422-2438` | `aparar_motivo_respondido` relê motivos e contexto antes de retirar a chave. |
| `app/api/foto_recebida.py:117-129` | Confere novamente a vitalidade das perguntas de foto sob a mesma proteção que a retirada. |

Guarda existente: `app/chamados/models.py:3240-3308`.

**Chamadores da classe encontrados:**

- Alerta diário — `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`.
- Escalonamento N3 — `app/ponto/management/commands/escalonar_chamados_supervisao.py:132-162`.
- Correção web — `app/chamados/views.py:1365-1392`, `app/cha

[truncado em 20000 de 30740 caracteres]

## 20/12 14:34 · sessao ef1e49e9facb · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: continuar | proximo: medir o impacto e fechar a filiacao empresarial sob trava | onde: app/escala/services/cadastro_realidade.py:545

## 1. O bloqueio da m5 procede?

**SIM.** A m5 protege o cadastro da empresa, mas deixa a filiação empresarial do colaborador mudar entre duas consultas do predicado do beco. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–121`, `app/escala/services/cadastro_realidade.py:538–552`)

### Intercalação

Considere A com corte 21 e outubro pago exclusivamente por marca, B com corte 15 e novembro aberto, e C com um beco válido em 18/10.

| Passo | Pauta | Escritor cadastral |
|---|---|---|
| 1 | Trava A com `FOR NO KEY UPDATE`, relê Empresa e consulta K10 para outubro. | |
| 2 | Seleciona a célula de C enquanto ele pertence a A. Conserva PK, dia e janela. | |
| 3 | Continua segurando A. | `salvar_inteiro` trava C, altera `empresa_id` para B e confirma a transação. |
| 4 | Carrega C exclusivamente pelo PK. Recebe C pertencente a B. | |
| 5 | A tarefa do dia consulta a competência pela empresa atual de C. A janela do beco continua sendo a de A. | |
| 6 | Se o restante do predicado permanecer verdadeiro, escreve a pauta ancorada em A/outubro. | |

Travas e leituras de cada lado:

- Passos 1–2: `app/folha/export.py:599–618`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121`, `app/escala/services/cadastro_realidade.py:538–542`.
- Passo 3: `app/colaboradores/views.py:1432`, `:1457–1464`, `app/colaboradores/services/colaborador.py:72–91`, `:152–160`.
- Passos 4–5: `app/escala/services/cadastro_realidade.py:545–560`, `app/chamados/services/tarefa_do_dia.py:608–624`.
- Passo 6: `app/escala/services/cadastro_realidade.py:579–608`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125–158`.

A trava de A protege alterações na própria linha de Empresa. A transferência modifica a linha de C e pode confirmar enquanto A permanece travada. (`app/folha/export.py:611–618`, `app/colaboradores/services/colaborador.py:84–91`, `:152–160`)

### O que sai errado?

| Objeto | Efeito |
|---|---|
| Pauta | Cabeça e filha contendo colaborador e dia atribuídos à empresa e competência indevidas. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:131–158` |
| Dinheiro | Nenhuma escrita monetária direta por esse gesto. `app/pautas/services.py:175–212` |
| Exportada | Nenhuma alteração direta do TXT. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–160` |
| Célula | O predicado consulta a célula e suas autoridades. `app/escala/services/cadastro_realidade.py:538–608` |
| Efeito financeiro posterior por atuação do DP | [nao verificado] |

**A pauta errada permanece.** A reexecução encontra a cabeça existente pela âncora e considera o ato idempotente, inclusive quando a pauta já foi feita. A reversão explícita cancela as pautas registradas no manifesto, preservando a trilha, e pula as já feitas pelo destinatário. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:55–73`, `:140–148`, `app/pautas/services.py:303–321`)

A reprodução concorrente integral permanece [nao verificado].

## 2. Origem e classificação pelo PRINCÍPIO (7b)

**O alcance cresce com a obra.**

O laudo m4 e sua leitura comparada registram a existência anterior da pauta de folga para competências exportadas. A obra amplia essa entrada mediante K10, incluindo competências exclusivamente marcadas como pagas fora do sistema. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108–121`, `app/folha/services/competencia_paga.py:52–68`, anexo x_3, seção 2)

Há duas situações:

- A com TXT vigente. O mecanismo é compatível com uma janela preexistente. A identidade exata dessa intercalação na main está [nao verificado].
- A somente marcada. O caminho da pauta passa a alcançar esse universo pela obra. (`app/folha/services/competencia_paga.py:64–68`)

**BLOQUEIA pelo PRINCÍPIO (7b)** por mistura silenciosa de dados e defeito no caminho da fatia com escritor cadastral de produção identificado. Mesmo uma confirmação posterior de que parte da janela existia na main manteria aplicável esse ramo do portão. (`CLAUDE.md:162–167`, `app/colaboradores/views.py:1432`, `:1461`)

## 3. QUANTO AFETA — LACO-MEDE-IMPACTO

A ocorrência depende da combinação de cinco condições.

- A competência de origem estar paga.
- Existir célula candidata ao beco.
- Ocorrer transferência empresarial no intervalo das leituras.
- O predicado continuar verdadeiro com o cadastro relido.
- Ainda existir possibilidade de escrever a pauta daquela âncora.

(`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108–148`, `app/escala/services/cadastro_realidade.py:538–597`)

A medida somente de leitura deve percorrer as competências pela janela existente, consultar K10 e executar `dias_folga_nao_definida_sem_porta` ou o próprio comando em modo seco. (`app/ponto/janelas.py:48–72`, `app/folha/services/competencia_paga.py:23–35`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:120–150`)

| Medida por empresa e competência | Resultado disponível |
|---|---|
| Colaboradores distintos com beco nas competências pagas por TXT | [nao verificado] |
| Colaboradores distintos com beco nas competências somente marcadas | [nao verificado] |
| Pares colaborador-dia nos dois universos | [nao verificado] |
| Pautas existentes com filiação empresarial divergente | [nao verificado] |
| Transferências ocorridas durante a janela crítica | [nao verificado] |
| Minutos efetivamente afetados | [nao verificado] |

O predicado entrega colaboradores e dias. A escrita da pauta não altera minutos gravados diretamente. A medida de minutos associados aos dias exigiria consultar a lavratura existente. (`app/escala/services/cadastro_realidade.py:597–608`, `app/pautas/services.py:175–212`, `app/docs/LEIS.md:115`)

Uma contagem cadastral atual mede exposição. A incidência histórica da corrida depende de evidência temporal da transferência e da execução da pauta, indisponível neste pedido. [nao verificado]

Os números 1.134 e 620 mencionados no aval pertencem à medida prevista para a obra. A quantificação deste defeito específico continua [nao verificado]. (`app/docs/CORTES.md:636`)

O limite de redução exige menos de dez colaboradores e nenhuma exportada errada. Essa condição permanece sem prova. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 4. Mesma classe dos bloqueios da m4?

**SIM.** A classe comum é a alimentação cadastral da decisão de escrita sem garantir sua consistência sob as travas pertinentes. (`app/docs/LEIS.md:146`)

| Laudo | Trecho determinante |
|---|---|
| m4, B1 | “O consumidor usa o zero anteriormente carregado, pula a HE e baixa o evento.” `app/chamados/reconciliador.py:1721` na m4, conforme x_2 |
| m4, B2 | “A consulta K10 e a criação da ausência continuam usando essa instância.” `app/ponto/management/commands/marcar_abandono_provisorio.py:99–105` |
| m4, B3 | “A pauta toma a trava e utiliza o corte antigo.” `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–117` na m4, conforme x_2 |
| m5, bloqueio novo | “A segunda consulta carrega C já pertencente a B. A janela conservada continua sendo a de A.” `app/escala/services/cadastro_realidade.py:545–552` |

B1 e B3 foram tratados na m5. O bloqueio novo é especialmente próximo de B2, pois ambos misturam a competência de uma empresa com a filiação atual do colaborador em outra. (`app/chamados/reconciliador.py:1722–1730`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99–105`)

O gatilho literal da PARADA 3(c) presente nesta cópia usa repetição do arquivo sem queda dos bloqueios ou repetição dos testes vermelhos. Os anexos mostram arquivos diferentes e queda de três para um bloqueio. O corte `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado nesta cópia, portanto seu teor literal está [nao verificado]. (`CLAUDE.md:212–219`, anexos x_1 e x_2) [nao verificado]

## 5. Caminho

**DECIDIDO PELA LEI L-001, L-002 e L-123 — CONTINUAR | contestável, condicionado à medida do impacto.** (`app/docs/LEIS.md:59–60`, `:146`, `app/docs/CORTES.md:736`)

A origem do defeito é identificável. Já existem a autoridade de pagamento, a autoridade da janela e as portas de trava e releitura necessárias à cura. (`app/folha/services/competencia_paga.py:23–68`, `app/ponto/janelas.py:48–72`, `app/chamados/services/trava_do_colaborador.py:103–123`)

A próxima intervenção deve fechar a classe inteira nos consumidores alcançados pela obra, incorporando o censo abaixo à junção e aos lotes restantes. O BACKLOG exige a migração integral no pouso. (`app/docs/BACKLOG.md:2546`)

**O que pesa contra continuar**

- A repetição da classe após duas curas pontuais. (`app/escala/services/cadastro_realidade.py:538–552`, `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105`)
- O custo de manter a precedência de travas nas operações em lote. (`app/folha/export.py:650–665`)
- A existência de consumidores reservados para outros lotes e obras. (anexo x_4, D8, `app/docs/BACKLOG.md:2546`)
- Impacto produtivo ainda [nao verificado].

Se a medida exigida demonstrar o enquadramento abaixo do limite, a saída prevista pela lei é reduzir os casos residuais a cadastro, aviso ou lista ao DP. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 6. Menor cura na origem

### Mudanças necessárias

1. Em `app/escala/services/cadastro_realidade.py:538–545`, conservar a empresa esperada de cada célula na primeira carga. A segunda carga deve conferir filiação e atividade. Em lote multiempresa, a comparação precisa ser por célula e empresa esperada.

2. No caminho de escrita da pauta, adquirir as travas dos colaboradores candidatos em ordem crescente, depois da trava da Empresa e antes da carga definitiva. Reutilizar `PerguntaDisputa.trava_na_ordem` e `donos_relidos_sob_a_trava`. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–121`, `app/chamados/models.py:3239`, `:3301–3306`, `app/chamados/services/trava_do_colaborador.py:103–123`)

3. Excluir os colaboradores que já tenham mudado de empresa ou deixado de estar ativos antes da aquisição. Manter as travas dos restantes até a confirmação das pautas. A guarda de precedência já existe em `app/folha/export.py:650–665`.

Filtrar somente a segunda consulta elimina a intercalação exata denunciada. Ainda seria possível transferir o colaborador após aquela consulta e antes da escrita. A trava dos donos fecha também essa variante. (`app/escala/services/cadastro_realidade.py:545–552`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121–158`)

### Quem mais lê o mesmo predicado

| Consumidor | Consequência |
|---|---|
| Pauta DP | Filiação confirmada sob trava até a escrita. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121–158` |
| Lista C11 do admin | Beneficia-se da conferência de filiação na segunda carga. Continua sendo leitura. `app/escala/services/cadastro_realidade.py:612–641`, `:1099–1105` |
| Reatar beco ao limbo | Beneficia-se da mesma conferência, mas precisa reconferir filiação e competência na fronteira de sua própria escrita. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118` |

### RED proposto — T6d

Ampliar `PautaFolgaCadastroConcorrenteTest`, reutilizando as duas conexões e a confirmação de PIDs da testemunha existente. (`app/folha/tests/test_consumidores_competencia_paga.py:60–78`, `:584–605`)

- A, corte 21, outubro pago somente por marca.
- B, corte 15, novembro aberto.
- C em A com beco válido em 18/10, confirmado primeiro pelo predicado real.
- Intercalar o escritor cadastral **imediatamente depois da materialização das células em 538–542 e antes da carga dos colaboradores em 545**.
- Confirmar a transferência A→B na segunda conexão.
- Executar o comando real e exigir zero cabeça, zero filha e nenhum manifesto de reversão produzido nesse caso.
- Controle com B/novembro pago, exigindo a pauta na competência correta.

A asserção de ausência da pauta de A é a mordida sobre `app/escala/services/cadastro_realidade.py:545–552` e `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–158`.

Uma segunda variante deve tentar transferir C depois de sua releitura protegida e antes da escrita da pauta, comprovando que o escritor espera a liberação da trava de C. (`app/colaboradores/services/colaborador.py:84–91`)

Execução do RED e produção integral do beco pelas portas reais [nao verificado].

## 7. Censo dos sítios ainda descobertos pela m5 e pelo brief m6

### Escritas e decisões anteriores à trava

| Sítio | Achado |
|---|---|
| **Abandono B2** | C anterior à trava determina K10 e a falta. Reservado à junção e explicitamente fora de m6. `app/ponto/management/commands/marcar_abandono_provisorio.py:42–78`, `:96–112` |
| **Pauta de folga** | Novo bloqueio confirmado. `app/escala/services/cadastro_realidade.py:538–552` |
| **Reatar beco ao limbo** | Seleciona o beco nas competências abertas e depois trava C e Chamado, reconferindo somente o pai na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118` |
| Lavrador de HE | Seleciona competência e cadastro antes da apuração. Janela, limite e candidatos antecedem as travas de decisão e retrato. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–235`, `:268–283` |
| Revogação de recusa automática | Recebe limite e minutos externos, trava o dono e utiliza os valores recebidos. `app/ponto/portas/he.py:517–563` |
| Relavra parcial de HE | Utiliza empresa e janela recebidas antes da trava do retrato. `app/ponto/services/he_pendente_lavrado.py:286–301` |
| Cartório | Escolhe E pelo C recebido, toma E→C e relê células. Consultas posteriores utilizam a empresa da instância anterior. D8 reserva esse arquivo. `app/ponto/services/cartorio.py:1055–1113`, `:1296–1313`, `:1409–1417` |
| Encerramento humano de chamado | Consulta competência antes da trava de C na escrita de estado. D8 reserva esse arquivo. `app/chamados/models.py:180–203`, `:325–337`, `:397–416` |
| Reuso do fio | Veto anterior à aquisição da trava pela porta de escrita. D8 reserva esse arquivo. `app/chamados/services/fio.py:1339–1345`, `:1391–1414` |

Os sítios do cartório e do fio precisam entrar na conferência da junção. O próprio corte da competência paga condiciona o pouso à passagem da espinha por `chamados/models.py` e `fio.py`. (`app/docs/CORTES.md:636`, `app/docs/BACKLOG.md:2546`)

### Sítios adjacentes identificados

| Sítio | Achado |
|---|---|
| Selo de leitores de HE | Examina ativação antes da trava E e conserva a instância anterior na apuração e lavra. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60` |
| Pauta pago versus devido | Fotografa empresa e competência antes da trava C. A conferência posterior protege o gravado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137`, `:163–168`, `:198–208` |
| Vigia seco da ponta pequena | Carrega empresa, limite e colaboradores antes da consulta seca. `app/ponto/management/commands/recusar_ponta_pequena.py:56–100` |
| Aplicação COL900 | Prepara a reversão pela resposta de K9 antes do ato. A m6 reconfere a escrita da célula, mas a intercalação exata da preparação permanece [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:56–89` |
| Outras guardas do fio | Memoizam empresa e veredito no escopo. Precedência das travas em todos os chamadores [nao verificado]. `app/chamados/services/fio.py:1702–1736`, `:1810–1825` |

A cobrança, a central de HE e a seleção de competências ainda apresentam leituras cadastrais sujeitas a mudanças concorrentes. São leitores ou seletores de operações posteriores. (`app/chamados/services/cobranca_folha.py:62–70`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`)

O m6 declara cobertura da regeneração, edição e reversão de célula, universo de competências protegidas, exportação pela tela e fechamento em lote. A cura efetiva desses caminhos permanece [nao verificado], pois o anexo x_4 descreve construção em voo.

Exaustividade para além dos consumidores localizados [nao verificado].

## 8. FILAS 8, 9 e 10

| Fila | Obrigatória antes do pouso? | [nao verificado]
|---|---|
| **8 — aquisição tardia de Empresa** | Permanece em fila pela evidência disponível. A porta admite inversão sob atomic ancestral, mas os chamadores de produção identificados chegam pelo consumidor ordinário ou efeito pós-commit. Chamador produtivo com C previamente travado [nao verificado]. `app/ponto/services/fechamento.py:2261–2343`, `app/chamados/management/commands/consumir_eventos_celula.py:17–31` |
| **9 — espera de empresas com limite zero** | Obrigatória a conferência da regressão antes do pouso. A aquisição adicional é comprovada e necessária à cura de B1. A degradação efetiva da drenagem permanece [nao verificado]. Os contadores existentes permitem medir pendentes, idade e mortos. `app/chamados/reconciliador.py:1544–1576`, `:1696`, `:1725`, `:1749`, `app/chamados/management/commands/consumir_eventos_celula.py:32–38` |
| **10 — dublês residuais** | **Sim, quanto aos resíduos comprovadamente órfãos da volta.** O PRINCÍPIO determina sua retirada no mesmo marco. Preservar as asserções e os dublês que ainda tenham uso. `CLAUDE.md:168`, `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520` |

Caso a junção introduza um chamador real que concretize a FILA 8, ela passa ao portão de bloqueio. A FILA 9 exige a mesma classificação se for demonstrada regressão de drenagem. (`CLAUDE.md:162–174`)

**Conclusão:** manter o bloqueio da m5, medir o alcance, fechar a filiação empresarial na origem e levar os demais sítios da classe à certificação da obra inteira. (`CLAUDE.md:162–174`, `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2546`)

Leitura exclusivamente estática, sem alterações de arquivos. Hash independente, execução dos testes e impacto em produção [nao verificado]. Um dos explorers excedeu a janela de 120 linhas numa leitura de `app/escala/services/cadastro_realidade.py:492–642`, sem justificativa prévia, em desacordo com a dieta solicitada.

## 20/12 14:32 · sessao be8a20b52521 · - · - · origem=Ronald (tmux)

Censo da m5, além do bloqueio de pauta e dos três sítios de célula, exportação e fechamento em lote previstos na m6:

| Sítio | Situação |
|---|---|
| Abandono provisório | B2 continua aberto. Candidato materializado antes da trava de E, K10 consultado pela filiação antiga e falta gravada por C. `app/ponto/management/commands/marcar_abandono_provisorio.py:42–78,96–112`. |
| Lavrador de HE | Seleciona competências e cadastro antes das travas, conserva janela e limite durante revisão e publicação. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–235,268–283`. |
| Revogação automática de HE | A porta recebe minutos e limite anteriores à trava de C. Pode revogar decisão indevidamente e encaminhar recálculo financeiro. `app/ponto/portas/he.py:151–167,517–563`. |
| Relavra parcial de HE | Usa empresa e janela anteriores à trava do retrato. `app/ponto/services/he_pendente_lavrado.py:286–301`. |
| Selo de leitores | Usa ativação e cadastro anteriores à trava E, depois carrega colaboradores por PK sem conferir a filiação. Pode relavrar retrato de outra empresa. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60`. |
| Cartório | Trava E escolhida pelo C antigo, trava C e relê células, mas conserva C na decisão K9 e K6. D1 da m6 estende indiretamente K10 ao K9 sem fechar a janela. `app/ponto/services/cartorio.py:1055–1113,1296–1313,1409–1417`. |
| Encerramento humano | A decisão sobre competência das ancoradas antecede a trava C do escritor. `app/chamados/models.py:180–203,231,325–337,397–416`. |
| Re-chaveamento pelo reuso | Veto de competência pela empresa anterior à trava C. A porta relê a pergunta sem repetir o veto. `app/chamados/services/fio.py:1339–1345,1403–1414`. |

Sítios adjacentes:

- Pauta pago versus devido, cuja âncora e filiação antecedem a trava C. O hash protege os valores gravados. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137,163–168,198–208`.
- Preparo de reversão pelo comando COL900 consulta K9 antes da escrita. Intercalação completa com `apesar_da_lavra` [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:56–89`.
- A costura já relê C sob trava, mas consulta competência sem aquisição demonstrada de E. `app/chamados/services/fio.py:1023–1058`.
- As guardas por escopo de escrita e coletor memoizam empresa e veredito. Travas de cada abridor [nao verificado]. `app/chamados/services/fio.py:1702–1736,1810–1825`.

Leitores com efeito de consulta e contagem, incluindo cobrança, central HE, seleção de competências e vigia seco, também podem observar cadastros de instantes distintos. `app/chamados/services/cobranca_folha.py:62–70`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`, `app/ponto/management/commands/recusar_ponta_pequena.py:56–100`.

O `reatar_beco_folga_ao_limbo` foi solicitado posteriormente ao esgotamento dos 24 comandos delegados. Seu sítio e guarda estão [nao verificado] nesta leitura.

Nenhuma escrita executada.

## 20/12 14:32 · sessao eee732c82cdd · - · - · origem=Ronald (tmux)

- **Fila 8 — permanece em fila.** A porta composta permite aquisição tardia da Empresa e conserva travas sob atomic ancestral. Os chamadores produtivos identificados entram pelo cron ou pelo efeito pós-commit. Chamador produtivo com ordem invertida [nao verificado]. `app/ponto/services/fechamento.py:2261–2343`, `app/folha/export.py:599–618`, `app/chamados/management/commands/consumir_eventos_celula.py:17–31`. A E4B trata o efeito mensal diretamente, sem chamar a porta composta. `app/chamados/services/foto_e4b.py:75–80`.

- **Fila 9 — permanece em fila, condicionada à certificação.** Existe ampliação comprovada da espera por travas. A degradação efetiva da drenagem está [nao verificado]. Retirar a aquisição reabriria B1. Os indicadores existentes são pendentes, idade do mais velho e mortos. `app/chamados/reconciliador.py:1544–1576`, `:1696`, `:1725`, `:1749`, `app/chamados/management/commands/consumir_eventos_celula.py:32–38`. Dúvida sobre regressão bloqueia pelo `CLAUDE.md:162–167`.

- **Fila 10 — retirar os resíduos comprovadamente órfãos no mesmo marco.** A obrigação decorre de `CLAUDE.md:168`. A L-111 trata especificamente de funções sem chamador produtivo (`app/docs/LEIS.md:139`). Os dublês residuais merecem limpeza sem enfraquecer as testemunhas. `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520`. Bloqueio funcional independente por esses dublês [nao verificado].

Leitura estática, sem alteração de arquivos.

## 20/12 14:32 · sessao 29a6afb6f078 · - · - · origem=Ronald (tmux)

**22 comandos.** A leitura confirmou a intercalação da pauta e seus efeitos em `app/escala/services/cadastro_realidade.py:538–608` e `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–160`.

O consumidor adicional é `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118`. Ele seleciona o beco nas competências abertas, monta as perguntas por pai e depois trava Colaborador e Chamado, reconferindo somente o pai na fila. A filiação empresarial e a competência previamente selecionadas permanecem sem reconferência nesse trecho.

Aferir o universo afetado exige contar colaboradores distintos e pares colaborador-dia retornados pelo predicado real por empresa, competência e fonte de pagamento. A incidência histórica da intercalação permanece [nao verificado].

Ressalva da dieta de leitura, a janela `cadastro_realidade.py:492–642` excedeu inadvertidamente 120 linhas. Nenhuma janela foi relida e nenhum arquivo foi alterado.

## 20/12 14:31 · sessao ec67c0276b0d · REABRIR-QUESTIONARIO-DESTRUTIVO · leitura · origem=Code

RESUMO: continuar | proximo: rq6 fora da cj4, corrigir a seleção composta e congelar o arquivo de testes inteiro | onde: app/chamados/juizes.py:1965

**DECIDIDO PELA LEI CLAUDE.md:162-169 e app/docs/LEIS.md:153 — continuar | contestável.**

Os dois bloqueios se confirmam. O primeiro conserva um defeito anterior no caminho de produção da fatia. O segundo constitui uma regressão introduzida pela rq5. Ambos admitem cura localizada, pelas autoridades existentes.

## 1. B1 da rq5 — seleção de resposta pela coluna

**CONFIRMADO.**

Reconstrução do contraexemplo por leitura:

1. A supervisão reabre a pergunta A em T2 pela porta `reabrir_disputa_supervisao`. O escritor registra a REABERTURA e limpa a resposta. `app/chamados/views.py:1477-1479`, `app/chamados/services/disputa_emissao.py:1871-1892`.
2. Com o relógio do servidor recuado para T1, o colaborador responde pela API normal. O escritor grava texto, instante T1 e ato RESPOSTA. `app/api/views.py:2576-2585`, `app/chamados/services/disputa_emissao.py:1700-1740`.
3. A redução cronológica processa a RESPOSTA T1 antes da REABERTURA T2. Resultado: coluna respondida, composta pendente. O auxiliar do teste existente exercita precisamente essa divergência. `app/chamados/models.py:5064-5075`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99`.
4. A emissão permite agregar outra pergunta B, de outro dia, à disputa aberta. B recebe resposta vigente e fica aguardando validação. `app/chamados/services/disputa_emissao.py:1244-1246`, `app/chamados/services/disputa_emissao.py:1290-1307`, `app/chamados/models.py:2132-2136`.
5. A competência de A é trancada pela aprovação do fechamento. O C6 considera A morta pela leitura da tranca, preservando suas colunas. `app/ponto/views.py:1390`, `app/ponto/services/fechamento.py:1779-1799`, `app/chamados/juizes.py:1605-1606`, `app/chamados/services/competencia_trancada.py:131-152`.
6. B impede o fechamento da disputa. A está pendente morta e B está respondida. Logo, `pendentes_a_cobrar` devolve zero. `app/chamados/models.py:2132-2146`, `app/chamados/services/acoes_disputa.py:114-118`.
7. O seletor de corrigíveis consulta `q_respondida_com_texto`, que lê a coluna. A entra indevidamente porque tem instante e texto gravados e ausência de materialização. B também entra. `app/chamados/juizes.py:1694-1698`, `app/chamados/juizes.py:1777-1782`, `app/chamados/juizes.py:1962-1968`.
8. O anúncio oferece duas retiradas e o POST aceita duas. O escritor fotografa novamente A e limpa as duas perguntas. A cerca de competência não veta essa escrita fora de ato cercado. `app/chamados/templatetags/chamados_tags.py:270-275`, `app/chamados/views.py:1473-1479`, `app/chamados/services/disputa_emissao.py:1871-1892`, `app/chamados/services/fio.py:1717-1735`.

O efeito indevido é a inclusão de A numa operação de retirada de respostas vigentes, com nova escrita e nova fotografia sobre uma pergunta que a autoridade composta já considera pendente. `app/chamados/models.py:5066-5075`, `app/chamados/juizes.py:1965`.

**Execução integral do cenário e efeito financeiro efetivo:** [nao verificado].

### Nasce ou cresce com a obra?

O seletor já existia na rq3. O delta fornecido altera a seleção das pendentes, deixando o seletor de retiradas intacto. A rq5 elimina o contraexemplo anterior com pendente viva e conserva o residual com pendente morta. `app/chamados/services/acoes_disputa.py:105-133`, `app/chamados/juizes.py:1962-1968`, x_3, trecho de `acoes_disputa.py`.

O laudo anterior também descreve a retirada pela coluna no gesto histórico de Reabrir. A equivalência com a main atual, conferida diretamente em sua árvore, está [nao verificado].

**Enquadramento no PRINCÍPIO (7b):**

| Critério | Veredito |
|---|---|
| Dinheiro errado | [nao verificado] |
| Competência exportada alterada | [nao verificado] |
| Corrupção ou mistura silenciosa | Efeito sobre a trilha confirmado por leitura. Corrupção financeira [nao verificado]. `app/chamados/services/disputa_emissao.py:1871-1892` |
| Irreversibilidade | [nao verificado]. Há fotografia da resposta anterior. `app/chamados/services/disputa_emissao.py:1872-1875` |
| Regressão da rq5 | O defeito do seletor é anterior. `app/chamados/juizes.py:1965` |
| Bug no caminho da fatia | **Sim.** O POST passa diretamente pelo seletor defeituoso. `app/chamados/services/acoes_disputa.py:133-148`, `app/chamados/views.py:1473-1479` |

O último critério sustenta o bloqueio mesmo diante da anterioridade do seletor. `CLAUDE.md:162-167`, `CLAUDE.md:23-24`.

## 2. B2 da rq5 — falsa baixa do relógio solto

**CONFIRMADO.**

1. A rq3 mantinha `test_recobrar_questionario.py` na lista de relógio solto. A rq5 retirou sua entrada. x_3, trecho de `app/core/tests/testes_sem_relogio.txt:124`.
2. O `setUp` ainda lê `timezone.now()` e `timezone.localdate()` reais. Outros métodos também leem o relógio real. Há oito sítios explícitos fora do congelamento local. `app/chamados/tests/test_recobrar_questionario.py:63,70,98,112,181,191,209-210`.
3. O novo congelamento começa somente dentro do auxiliar dos casos FCM, após a própria leitura de `agora`. `app/chamados/tests/test_recobrar_questionario.py:112-134`.
4. O selo considera o arquivo inteiro congelado assim que encontra `freeze_time`, inclusive no import. `app/core/tests/test_selo_teste_sem_relogio.py:28-35`.
5. O arquivo desaparece do contador, embora o débito permaneça. Essa deficiência do selo já possui registro próprio no BACKLOG. `app/core/tests/test_selo_teste_sem_relogio.py:67-74`, `app/docs/BACKLOG.md:2298`.

A produção do estado ocorre pela alteração dos testes e da lista. Uma porta de aplicação que produza esse defeito em dados de colaboradores está [nao verificado]. [nao verificado]

**Enquadramento:** regressão da volta na cobertura e na contabilização do débito. A falsa baixa nasce na rq5, enquanto o relógio solto e a deficiência do selo são anteriores. Bloqueia pelo `CLAUDE.md:163-164`.

## 3. QUANTO AFETA — medida fornecida

| Estado medido | Quantidade | Colaboradores | Dias |
|---|---:|---:|---:|
| Universo de disputas abertas | 38.665 perguntas, 521 disputas | [nao verificado] | [nao verificado] |
| Divergência booleana ato × coluna | 0 perguntas | 0 | 0 no estado medido |
| Disputas mistas | 311 disputas | Pelo menos 18 | [nao verificado] |
| B3 da rq3, validada sem materialização com irmã pendente viva | 45 perguntas, 18 disputas | 18 | [nao verificado] |

Fonte da fotografia fornecida: `mede.py:10-28`.

**B1 da rq5:** zero ocorrências na fotografia, pois o contraexemplo exige divergência booleana, inexistente no universo medido. `mede.py:14-19`.

**B2 da rq5:** o defeito reside na suíte. Quantidade de colaboradores e dias prejudicados em produção está [nao verificado]. [nao verificado]

As 45 perguntas pertencem ao B3 da rq3. O dado demonstra o estado das perguntas, sem demonstrar perda de respostas, retirada efetiva ou dinheiro alterado. `mede.py:21-28`.

### Contagem somente de leitura que falta

No universo das disputas abertas, medir:

- As respostas selecionadas por `perguntas_corrigiveis` quando `pendentes_a_cobrar` devolve zero, confrontando-as com `pergunta_respondida(DecisaoPergunta.composta(p))`. Contar colaboradores distintos, perguntas e pares colaborador/dia de turno. `app/chamados/services/acoes_disputa.py:105-133`, `app/chamados/juizes.py:1092-1112`, `app/chamados/juizes.py:1962-1968`.
- As disputas mistas pelo universo efetivamente alcançável pelo Reabrir, contando colaboradores e dias das respostas cuja retirada a obra evita. `app/chamados/services/fio.py:121-134`, `app/chamados/services/acoes_disputa.py:129-148`.
- Distribuir o resultado por competência e verificar os efeitos em minutos e competências exportadas pelas autoridades existentes. `app/docs/CORTES.md:736`.

A ENTRADA-DE-OBRA determina que, abaixo de dez colaboradores e sem dinheiro errado já exportado, a saída é cadastro, lista ao DP ou aviso. O LACO-MEDE-IMPACTO estende expressamente essa peneira à decisão de laço. `CLAUDE.md:233-239`, `app/docs/CORTES.md:736`.

A obra principal possui registro de 198 pessoas e a fotografia fornecida demonstra pelo menos 18 colaboradores em disputas mistas. Há fundamento para conservar seu escopo principal. `app/docs/BACKLOG.md:3331`, `mede.py:21-28`.

## 4. Comparação das classes rq3 × rq5

| Bloqueio rq5 | Correspondência rq3 | Mesma classe? |
|---|---|---|
| B1 — seleção pela coluna | B2, seção 10: “O ramo em memória usa o instante composto. O SQL usa o instante da coluna.” A rq5, seção 4, encontra essa divergência na seleção de retirada. | **Sim**, derivação divergente do insumo do C21. `app/chamados/services/acoes_disputa.py:116-133`, `app/chamados/juizes.py:1965` |
| B2 — falsa baixa do relógio | B1, seção 5: “seu verde não cobre o primeiro contraexemplo”. A rq5, seção 9, afirma que o selo considera o arquivo inteiro curado pela expressão `freeze_time`. | **Sim**, na classe geral selo sem mordida. São defeitos em selos distintos. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-126`, `app/core/tests/test_selo_teste_sem_relogio.py:28-35` |

Os quatro bloqueios anteriores tiveram estes destinos:

- **B1:** contrato de deploy corrigido. `app/chamados/templatetags/chamados_tags.py:263-278`.
- **B2:** cobrança unificada pela composta. Persiste a seleção de retirada pela coluna. `app/chamados/services/acoes_disputa.py:114-133`.
- **B3:** precedência da cobrança sustentada pelo aval de 20/10. `app/docs/BACKLOG.md:3331`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287-311`.
- **B4:** retorno do FCM utilizado na nota, auditoria e mensagem da recobrança. `app/chamados/services/disputa_emissao.py:2015-2040`, `app/chamados/views.py:1483-1491`.

**Ressalva sobre o disparo do laço:** o CLAUDE.md disponível utiliza coincidência do arquivo do `onde:` e contagem sem redução, ou repetição de testes vermelhos da inteira. Nos dois laudos fornecidos, o arquivo mudou e os bloqueios caíram de quatro para dois. `CLAUDE.md:214-218`, resumos de x_1 e x_2. [nao verificado]

O corte específico **ENTRADA-E-LACO-POR-CLASSE-1912-1600** não foi localizado pelo identificador na cópia disponível. Seu teor está [nao verificado]. A comparação por classe acima permanece sustentada pelos laudos e pelo código.

## 5. Decisão de escopo e pouso [nao verificado]

**CONTINUAR, com rq6 limitada aos dois bloqueios.**

A obra tem uma finalidade expressamente autorizada: preservar as respostas e cobrar somente o que falta, com trilha. `app/docs/BACKLOG.md:3331`.

A origem do primeiro defeito está identificada num seletor compartilhado. A do segundo está delimitada a um arquivo de testes. A cura cabe no C21, na composta, no escritor e no mecanismo de relógio existentes. `app/chamados/juizes.py:1962-1968`, `app/chamados/models.py:5150-5163`, `app/chamados/tests/test_recobrar_questionario.py:36-38`.

**A rq5 deve sair da cj4.** O PRINCÍPIO impede o pouso com os bloqueios demonstrados. As três outras obras podem seguir conforme suas dependências e os portões aplicáveis à árvore sem a rq5. `CLAUDE.md:162-174`. [nao verificado]

Pesam a favor da preservação da rq5 como base da próxima volta os três contraexemplos anteriores corrigidos, o alcance da obra principal e a existência de uma cura localizada. `app/chamados/services/acoes_disputa.py:114-118`, `app/chamados/services/disputa_emissao.py:2015-2040`, `app/chamados/templatetags/chamados_tags.py:263-278`, `app/docs/BACKLOG.md:3331`.

A inteira verde da cj4 e a condição das três obras restantes foram informadas no pedido. A execução independente e as dependências entre seus diffs estão [nao verificado]. [nao verificado]

## 6. Menor cura na origem e RED necessário

### B1 — seleção composta

| Sítio | Mudança mínima |
|---|---|
| `app/chamados/juizes.py:1962-1968` | O seletor canônico deve aplicar C21 à composta, com prefetch de decisões. Pode aproveitar `q_texto_da_resposta` como pré-filtro pelo texto. Preservar o retorno queryset e os vetos existentes. |
| `app/chamados/views.py:1492-1497` | Corrigir também a contagem residual de perguntas sem resposta pela composta, para que A, quando isolada e morta, produza a recusa correta. |

A composta corrente utiliza texto da coluna e instante do ato. `app/chamados/models.py:5156-5163`. O pré-filtro pelo texto já existe para essa finalidade. `app/chamados/juizes.py:1785-1788`.

**RED proposto:** estender o cenário de `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99,264-285`:

1. Produzir A pela sequência T2/T1.
2. Acrescentar B de competência aberta e respondê-la pela API.
3. Trancar a competência de A pela porta existente.
4. Confirmar A morta, B vigente e disputa aberta.
5. Exigir que modal e detalhe anunciem uma retirada.
6. Fazer POST e comparar a fotografia completa de A antes e depois.
7. Confirmar somente a retirada de B.

Na rq5 a asserção da quantidade encontra dois candidatos pelo seletor atual. A execução do RED está [nao verificado]. `app/chamados/juizes.py:1965-1968`.

Exigir também o cenário com nenhuma resposta vigente corrigível, verificando a recusa adequada. `app/chamados/views.py:1492-1497`.

### B2 — relógio

Congelar `RecobrarQuestionarioTest` por inteiro, incluindo preparação da fixture e todos os métodos. Existe precedente funcional de congelamento de classe em `app/chamados/tests/_fixture_rota_b.py:18-20` e `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:21`.

**RED proposto:** no teste de renovação de prazo, exigir que a fixture tenha o prazo vencido correspondente ao instante fixo escolhido para a classe, que o teste esteja nesse instante e que o POST grave exatamente esse instante mais vinte minutos. A rq5 ainda depende do relógio real. `app/chamados/tests/test_recobrar_questionario.py:55-70,92-98`.

Execução do RED [nao verificado].

A baixa torna-se verdadeira quando a classe inteira estiver congelada. A deficiência geral do varredor conserva seu registro próprio em `app/docs/BACKLOG.md:2298`.

### Outros leitores da classe

O seletor de retirada alcança também a porta do colaborador, inclusive sua releitura sob trava. `app/chamados/models.py:2769-2783,2808-2813`. As portas HTML e API delegam a ela. `app/chamados/views.py:1375`, `app/api/views.py:2649`.

Os demais sítios localizados que ainda selecionam pelo instante da coluna são:

| Leitor | Local |
|---|---|
| Fila de respondidas a validar | `app/chamados/juizes.py:1971-1976` |
| Consumidores dessa fila, validação em lote e mensageria | `app/chamados/services/validacao.py:1392`, `app/api/views_mensageria.py:554` |
| Universo de ressuscitação | `app/chamados/models.py:1597-1609` |
| Pré-filtro SQL de vitalidade | `app/chamados/models.py:4260-4279` |
| Universo das prontas para materialização | `app/chamados/services/materializacao.py:2374-2384` |
| Métrica de respostas posteriores à cobrança | `app/chamados/services/verbos.py:343-358` |
| Crédito de perguntas no raio-X, ramo sem confirmação de vitalidade | `app/chamados/services/raiox.py:152-164` |
| Perguntas mudas com resposta no fio | `app/chamados/canal.py:65-69` |
| Auditoria I21 e C2 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1604-1617,1633-1638` |
| Comando BUG PAR 103 | `app/chamados/management/commands/bug_par_103.py:73` |
| Reconciliação de órfãs | `app/ponto/management/commands/reconciliar_grade.py:459-461` |

Há ainda leitores intencionais da integridade da própria projeção, dos marcos de escrita e do passivo, em `app/chamados/services/vigia_fio.py:790-803`, `app/chamados/veredito_lavrado.py:206-208`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:47,71` e `app/chamados/management/commands/estoque_l130_instante_sem_texto.py:37,97`.

A existência desses sítios está confirmada. A reprodução de um defeito por cada uma dessas portas está [nao verificado]. O PRINCÍPIO destina achados fora do marco ao ESMERIL. `CLAUDE.md:168-170`.

## 7. F1 a F5 — obrigatoriedade antes do pouso [nao verificado]

| Item | Decisão | Fundamento |
|---|---|---|
| F1 | Fila | A operação sem efeito recebe recusa. `app/chamados/views.py:1492-1497` |
| F2 | Fila | O escritor veta o desligado. Produtor residual pela porta normal [nao verificado]. `app/chamados/services/disputa_emissao.py:1850-1855`, `app/colaboradores/services/desligamento.py:230-250` |
| F3 | Fila | O contrato vigente compara disputa e quantidade. A identidade individual permanece fora desse contrato. `app/chamados/views.py:1470-1478` |
| F4 | Fila, com ampliação da janela registrada | O push foi antecipado em relação à gravação do prazo. A falha concreta que demonstraria uma regressão consumada está [nao verificado]. `app/chamados/services/disputa_emissao.py:2015-2028`, x_3 |
| F5 | Fila | Defeito anterior no ramo de reabertura integral. O trecho alterado pela rq5 é o da recobrança. `app/chamados/views.py:1483-1491,1505-1521` |

Com a prova fornecida, **nenhum dos cinco constitui bloqueio independente adicional**. F4 merece especial atenção pela alteração comprovada da ordem das operações. Se houver reprodução da nova falha pela porta de produção, o PRINCÍPIO exige sua cura antes do pouso. `CLAUDE.md:163-167`. [nao verificado]

**Fecho:** a rq6 tem dois bloqueios delimitados. O saldo fora do marco permanece sujeito ao destino previsto no PRINCÍPIO e na L-099. `CLAUDE.md:168-170`, `app/docs/LEIS.md:124`.

Verificação efetuada somente por leitura da cópia e dos anexos fornecidos. Execuções independentes, identidade Git da main e medidas adicionais de produção estão [nao verificado].

## 20/12 14:31 · sessao 05dfd11db605 · O38 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a contagem do inline por pergunta e a repeticao dos avisos | onde: app/chamados/views_cobrar.py:230

Os três contraexemplos originais da dz2 foram tratados. Restam dois defeitos demonstráveis no inline, envolvendo a validação conjunta do par de intervalo e a apresentação de recusas repetidas. `app/chamados/services/validacao.py:883`, `app/chamados/views_cobrar.py:230`, `app/templates/chamados/partials/_lista_chamados.html:174`.

## 1. Bloqueios encontrados

### B1 — BLOQUEIA — O inline deixa de contar uma metade do intervalo validada

Contraexemplo pela porta real.

1. O emissor produz duas perguntas do intervalo, uma de saída e outra de volta. Ambas estão respondidas e aguardando validação. `app/chamados/services/disputa_emissao.py:1289`.
2. O inline seleciona as duas. `app/chamados/views_cobrar.py:179`.
3. Ao validar a primeira, `_validar_o_par` carimba também a validação da irmã e materializa ambas. `app/chamados/services/validacao.py:684`.
4. O inline incrementa `validadas` uma vez. Na segunda iteração, a irmã já deixou de ser viva e o `continue` impede sua contagem. `app/chamados/views_cobrar.py:230`, `app/chamados/views_cobrar.py:235`, `app/chamados/juizes.py:1605`.

**Resultado:** duas perguntas validadas, duas batidas, JSON com `validadas=1` e `pendentes=0`. O teste existente do par comprova os dois carimbos e as duas batidas pela porta de validação. `app/chamados/tests/test_bug_par_projetado.py:108`, `app/chamados/tests/test_bug_par_projetado.py:138`.

Há também um contraexemplo de contagem duplicada entre momentos diferentes. Uma pergunta de posto cuja validação ficou é contabilizada. Enquanto outra pergunta respondida mantém a disputa aberta, a supervisão reabre o questionário e o colaborador responde novamente à primeira. A contagem final pode incluir essa mesma PK em `validadas`, `nao_gravados` e `pendentes`. A contagem acumulada e a recontagem final ocorrem em momentos distintos, fora de uma trava comum. `app/chamados/views_cobrar.py:221`, `app/chamados/views_cobrar.py:234`, `app/chamados/views_cobrar.py:242`, `app/chamados/views.py:1467`, `app/chamados/services/disputa_emissao.py:1704`.

Ocorrência concreta dessas sequências em produção [nao verificado].

### B2 — BLOQUEIA — A mesma irmã recusada pode aparecer duas vezes no aviso

Contraexemplo com três perguntas na mesma disputa.

- A, declaração de hora que grava.
- B, escolha respondida que será aceita.
- C, irmã anteriormente validada cuja competência aprovada recusa o plantio.

A agregação de motivos e a produção dos tipos envolvidos existem. `app/chamados/services/disputa_emissao.py:580`, `app/chamados/catalogo/perguntas.py:55`, `app/chamados/catalogo/perguntas.py:83`.

Ao validar A, o materializador tenta C e devolve sua recusa. Ao validar B, tenta novamente C, que continua validada e sem materialização. A casca concatena o resultado próprio com o aviso da irmã em cada chamada. `app/chamados/services/materializacao.py:2401`, `app/chamados/services/materializacao.py:2518`, `app/chamados/services/acoes_disputa.py:52`.

A tela recebe duas frases com prefixos diferentes e o mesmo aviso de C. O `Set` deduplica as frases inteiras. Portanto, conserva os dois avisos e repete o motivo de C. Isso descumpre a deduplicação exigida em D3. `app/chamados/views_cobrar.py:240`, `app/templates/chamados/partials/_lista_chamados.html:174`.

## 2. Os três bloqueios da dz2

| Bloqueio anterior | Conferência na origem |
|---|---|
| B1 — Reabertura durante o plantio | **Curado no contraexemplo original.** Ausência de desfecho e validação composta vazia devolvem `ok=False`, `reaberta`, sem registrar `val_perg_disp`. `app/chamados/services/validacao.py:883–913`. |
| B2 — Âncora validada contada como pendente | **Curado no contraexemplo original.** O inline conta a validação vigente e recalcula as pendências pelo C6 e L-130. Restam os casos do novo B1. `app/chamados/views_cobrar.py:234–244`. |
| B3 — Aviso da irmã desaparece quando `ok=True` | **Curado no contraexemplo original.** O JavaScript apresenta os avisos e motivos também no sucesso. Resta a repetição demonstrada no novo B2. `app/templates/chamados/partials/_lista_chamados.html:168–177`. |

## 3. `validar_pergunta` e a testemunha do desfecho

| Situação | Resultado pelo código |
|---|---|
| Reaberta no meio | `ok=False`, `reaberta`, `recusada`. A saída precede a trilha de validação. `app/chamados/services/validacao.py:888–913`. |
| Resolvida por outro ato | A releitura encontra `materializada_em` preenchido. Devolve `ja_materializada` e informa que outro ato resolveu a pergunta. `app/chamados/services/validacao.py:892`, `app/chamados/services/validacao.py:957–961`. |
| Validada, sem plantio e com erros apenas das irmãs | `ok=True`, `sem_plantio`, frase informando validação sem materialização. Os erros das irmãs permanecem separados. `app/chamados/services/validacao.py:918–964`. |
| Validação devolvida | `ok=False`, `nao_gravou`, `recusada`, `devolvida=True`. Conserva o motivo da própria pergunta. `app/chamados/services/validacao.py:893–897`, `app/chamados/services/validacao.py:928–932`. |
| Par do intervalo | O savepoint exige ambos os carimbos. Só depois agrega os desfechos. Havendo criação nas duas metades, a frase identifica o par. `app/chamados/services/validacao.py:683–706`, `app/chamados/services/validacao.py:949–953`. |
| Disputa fechada no meio | O S144 consulta o juiz do lastro e pode carimbar a pergunta. O retorno da validação distingue esse carimbo relido do plantio próprio. A porta de fechamento também reconfere a disputa sob trava. `app/chamados/signals.py:160–181`, `app/chamados/services/materializacao.py:2578`, `app/chamados/services/validacao.py:883–892`, `app/chamados/models.py:2322–2330`. |

A escolha de posto `posto_dropdown` conserva a validação, recebe `ok=False`, `estado='nao_gravou'` e `desfecho='recusada'`. O materializador não possui ramo de plantio para esse tipo e o catálogo traduz a causa como `NAO_GERA_BATIDA`. `app/chamados/services/materializacao.py:2204–2226`, `app/chamados/catalogo/recusa.py:59`, `app/chamados/tests/test_validar_diz_o_desfecho.py:525–528`.

A casca do detalhe e do fio apresenta essa recusa traduzida. O inline conta a validação composta que efetivamente ficou. A classificação do lote trata `posto_dropdown` separadamente. `app/chamados/services/acoes_disputa.py:47`, `app/chamados/views_cobrar.py:234`, `app/chamados/services/validacao.py:1375`.

Os dois significados de `ok` continuam existindo no contrato entre o serviço e o inline. A correção elimina a dependência daquela ambiguidade para contar uma pergunta individual. `app/chamados/services/validacao.py:933`, `app/chamados/views_cobrar.py:243`.

## 4. Contrato de `Resultado` e retornos positivos

| Ramo | Retorno positivo |
|---|---|
| `hora`, criação | `{p.pk: 'batida_criada'}`, somado aos desfechos das irmãs eventualmente gravadas. `app/chamados/services/materializacao.py:1692`, `app/chamados/services/materializacao.py:1778–1779`. |
| `hora`, reaproveitamento | Mesmo mapa, com `p.pk: 'batida_reaproveitada'`. `app/chamados/services/materializacao.py:1735`, `app/chamados/services/materializacao.py:1778–1779`. |
| `data_hora` | Mapa unitário de criação ou reaproveitamento pela marca emitida pelo escritor. `app/chamados/services/materializacao.py:1867`. |
| `escolha`, inclusive `declara_falta` | `{p.pk: 'resolvida_sem_batida'}`. `app/chamados/services/materializacao.py:1887–1890`. |

Todos os retornos positivos dos três ramos satisfazem a exigência nova da PK principal. A unidade verifica o mapa dentro do `atomic` e só retorna `Resultado(True, _batida_ok)` depois do carimbo bem-sucedido. A recusa sempre possui o mapa unitário correspondente. `app/chamados/services/materializacao.py:2138`, `app/chamados/services/materializacao.py:2227`, `app/chamados/services/materializacao.py:2258–2296`.

Os quatro consumidores do atributo o leem diretamente. O passivo conserva o consumo booleano. `app/chamados/services/materializacao.py:1993`, `app/chamados/services/materializacao.py:2519`, `app/chamados/services/validacao.py:706`, `app/chamados/services/validacao.py:858`, `app/chamados/services/passivo_validado.py:633`.

Pelo censo dos ramos, não encontrei retorno positivo legítimo que passe a provocar rollback pela exigência nova. Execução independente [nao verificado].

A transferência prematura do aviso de reuso, F2 da dz2, foi corrigida. O `finally` exige materialização bem-sucedida e o desfecho próprio de reaproveitamento. `app/chamados/services/materializacao.py:2282–2286`.

### FILA N1 — A frase da reprovação ainda presume criação

O RED de reuso força a reprovação de uma batida preexistente e confirma que ela permanece no espelho. Entretanto, `_causa_da_recusa` afirma que a batida criada foi desfeita no rollback, independentemente do desfecho de criação ou reaproveitamento. `app/chamados/tests/test_validar_diz_o_desfecho.py:383–402`, `app/chamados/services/materializacao.py:609`.

Reprodução com o juiz real, nas condições exatas desse RED [nao verificado].

## 5. Inline, releitura e selo

- Cada iteração selecionada incrementa `validadas` no máximo uma vez e acrescenta no máximo um registro próprio a `nao_gravados`. O par validado indiretamente escapa dessa contagem, conforme B1. `app/chamados/views_cobrar.py:212–239`.
- `pendentes` usa o mesmo C6, o mesmo juiz de resposta e a mesma disputa da seleção inicial. A eleição do cartão é repetida antes de cada ação, enquanto a recontagem final conserva o objeto `d` original. `app/chamados/views_cobrar.py:179`, `app/chamados/views_cobrar.py:229`, `app/chamados/views_cobrar.py:242`.
- A casca que devolve `None` por `AtoDoPlantioMudou` é absorvida pelo `or {}`. Seu aviso permanece disponível. `app/chamados/services/acoes_disputa.py:26–33`, `app/chamados/views_cobrar.py:233–241`.
- A lista inicialmente vazia possui retornos próprios para espera do colaborador e ausência de respostas aguardando validação. `app/chamados/views_cobrar.py:180–210`.
- Uma pergunta apagada antes da reconferência é pulada. Se desaparecer depois da ação e antes de `_validacao_ficou`, o `refresh_from_db()` pode levantar `DoesNotExist`. As decisões possuem FK `PROTECT`. Produtor real de exclusão nessa janela [nao verificado]. `app/chamados/views_cobrar.py:147`, `app/chamados/views_cobrar.py:230`, `app/chamados/models.py:4852`.

**Conferência da composta:** no serviço, a pergunta nasce de `objects.get`, sem prefetch, e é relida antes da validação. O registro do ato invalida eventual cache de decisões. No inline, o refresh integral descarta o prefetch anterior à ação. A composta chama `leitura`, que consulta `p.decisoes.all()`. `app/chamados/services/validacao.py:749`, `app/chamados/services/validacao.py:767`, `app/chamados/models.py:5343–5347`, `app/chamados/views_cobrar.py:144–148`, `app/chamados/models.py:5038`, `app/chamados/models.py:5157`.

A liberação nova da ALLOWLIST está restrita à função `_validacao_ficou`, conforme x_9. `app/chamados/tests/test_contract_leitores_vitalidade.py:300–301`.

### FILA N2 — A liberação do selo admite a regressão dentro da função

Contraexemplo de mutação localizada em `_validacao_ficou`, substituindo a leitura composta por `perg.validada_em is not None`.

A catraca de vitalidade aceita qualquer ocorrência detectada dentro de função presente na ALLOWLIST. A catraca de leituras compostas, por sua vez, não inclui `_validacao_ficou` em `FUNCOES`. A troca acima escaparia desses dois selos. `app/chamados/tests/test_contract_leitores_vitalidade.py:366–368`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:15–29`.

O código vigente usa corretamente a composta. Execução desse mutante adicional [nao verificado].

## 6. Tela e deploy [nao verificado]

Com cliente e servidor da dz4, uma escolha aceita isoladamente recebe toast verde. O desfecho `resolvida_sem_batida` está entre os aceites sem alerta de falta de gravação. `app/templates/chamados/partials/_lista_chamados.html:171–177`, `app/chamados/tests/test_validar_diz_o_desfecho.py:375–381`.

Motivo contendo HTML passa por `textContent`, portanto é exibido como texto. `app/templates/core/_dialogo.html:37`.

A deduplicação funciona para motivos integralmente iguais, inclusive o motivo da âncora presente em `avisos` e `nao_gravados`. A repetição parcial permanece no contraexemplo B2. `app/templates/chamados/partials/_lista_chamados.html:174–175`, `app/chamados/tests/test_validar_diz_o_desfecho.py:324–328`.

### FILA N3 — Compatibilidade durante o deploy [nao verificado]

| Combinação | Efeito |
|---|---|
| Página velha, servidor novo | O handler anterior continua omitindo os motivos quando `ok=True`. A proteção `if(!window.validarInline)` também conserva o handler carregado até renovação da página. `x_1_diff_dz4.patch`, `app/templates/chamados/partials/_lista_chamados.html:149`. |
| Página nova, servidor velho | O `nao_gravados` antigo não traz `desfecho`. Uma escolha aceita entra em `faltaGravar` e recebe toast amarelo. `x_1_diff_dz4.patch`, `app/templates/chamados/partials/_lista_chamados.html:171–177`. |

Sequência efetiva de publicação e duração da coexistência de versões [nao verificado].

## 7. Tradução e leitores das recusas antigas

A restrição a `posto_dropdown` preserva a tradução da recusa de posto produzida pelo código atual, cujo texto inclui o tipo da resposta. A reprovação de uma hora pelo juiz deixa de receber a explicação indevida de escolha de posto. `app/chamados/services/materializacao.py:2223–2226`, `app/chamados/catalogo/recusa.py:59`, `app/chamados/catalogo/recusa.py:95–105`.

Leitores relevantes do motivo persistido:

- Modal do fio e cartão de atendimento exibem `recusa_motivo`. `app/templates/chamados/partials/modal_fio.html:238`, `app/templates/chamados/partials/_card_atendimento.html:197`.
- Explicador lê o motivo registrado. `app/chamados/services/explicador.py:120`.
- Flip automático extrai o identificador da batida vizinha. `app/ponto/services/flip_auto.py:139`.
- Auditoria verifica a existência de motivo para recusas com dono. `app/chamados/management/commands/auditar_invariantes_chamados.py:1086`.
- Grade, aplicação de declaração e casca traduzem os erros devolvidos pelo serviço. `app/ponto/services/veredito_celula.py:317`, `app/chamados/services/declaracao_texto.py:750`, `app/chamados/services/acoes_disputa.py:48`.

O anexo fornecido não apresenta registros históricos de `recusa_motivo`. A existência de recusas legítimas antigas de posto contendo apenas a expressão removida, bem como a exposição efetiva de dados pessoais por mensagens de exceção, permanece [nao verificado].

## 8. RED e mutantes

O placar declara seis falhas no RED e os sete mutantes mortos. M4 derruba dois testes. `x_5_placar.txt:2–9`. [nao verificado]

| Mutante | Teste e asserção compatíveis com a alteração | [nao verificado]
|---|---|
| M1 | Reaberta no meio — `assertFalse(r['ok'])` e frase de reabertura. `app/chamados/tests/test_validar_diz_o_desfecho.py:261–265`. |
| M2 | Resolvida por outro ato — `assertTrue(r['ok'])`, `ja_materializada`, separação da irmã. `app/chamados/tests/test_validar_diz_o_desfecho.py:288–296`. |
| M3 | Âncora validada — `pendentes == 0`. `app/chamados/tests/test_validar_diz_o_desfecho.py:320`. |
| M4 | Âncora e irmã — presença única do motivo, aviso amarelo e aceite verde. `app/chamados/tests/test_validar_diz_o_desfecho.py:327–328`, `app/chamados/tests/test_validar_diz_o_desfecho.py:368–381`. |
| M5 | Reuso reprovado — lista `reusos` vazia, vínculo original preservado. `app/chamados/tests/test_validar_diz_o_desfecho.py:397–402`. |
| M6 | Reprovação do lastro — texto sem posto e código `OUTRO`. `app/chamados/tests/test_validar_diz_o_desfecho.py:469–488`. |
| M7 | Leitura crua — `assertEqual(vermelhos, [])` na catraca que inclui `validar_pergunta`. `app/chamados/tests/test_e4c_f5_selo_catraca.py:24`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:340–356`. |

O placar é coerente com as asserções esperadas. A linha exata da falha de cada execução e os patches efetivamente executados, exceto os apresentados no relato x_9, permanecem [nao verificado].

### Produzibilidade dos estados

- M1 admite a reabertura real entre os atos de validação e plantio. M2 admite outro plantio da disputa nesse intervalo. `app/chamados/services/validacao.py:825–879`, `app/chamados/views.py:1467`.
- M3 usa a emissão real da âncora. O hook do teste reabre seletivamente a irmã dentro do `atomic` do inline. A concorrência externa naquele ponto exato fica bloqueada pela trava. O estado final equivalente pode ser produzido pela recusa individual da irmã entre duas iterações. `app/chamados/tests/test_validar_diz_o_desfecho.py:85–108`, `app/chamados/tests/test_validar_diz_o_desfecho.py:304–313`, `app/chamados/views_cobrar.py:221–234`, `app/chamados/services/validacao.py:1089`.
- Os tipos e respostas de hora, GPS e foto usados em M1, M2 e M4 estão previstos no catálogo. As fixtures abreviam a criação das perguntas. `app/chamados/catalogo/perguntas.py:55–94`, `app/chamados/tests/test_validar_diz_o_desfecho.py:67–78`.
- M5 e M6 demonstram o tratamento de uma reprovação forçada do juiz, inclusive rollback. A produção natural do resultado `False` nas configurações exatas dessas fixtures permanece [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:390`, `app/chamados/tests/test_validar_diz_o_desfecho.py:463`, `app/chamados/tests/test_validar_diz_o_desfecho.py:476`.
- A âncora e a seleção de posto anteriormente artificiais passaram a nascer pelas portas reais, curando F5 da dz2. `app/chamados/tests/test_validar_diz_o_desfecho.py:85–108`, `app/chamados/tests/test_validar_diz_o_desfecho.py:515–528`.

## 9. Dublês ajustados

| Teste | Conferência | [nao verificado]
|---|---|
| `test_bug_par_sem_banco` | Carrega a classe real por AST e conserva o veto K6 e a exigência da trilha. `app/chamados/tests/test_bug_par_sem_banco.py:23–29`, `app/chamados/tests/test_bug_par_sem_banco.py:197–213`. |
| `test_fio_le_o_juiz` | A recusa simulada agora devolve motivo e `Resultado(False, ...)`. As asserções sobre devolução e disputa fechada permanecem. `app/chamados/tests/test_fio_le_o_juiz.py:253–264`. |
| `test_o317_passivo_pela_porta` | O dublê respeita o retorno. Continua exigindo zero chamadas de escrita no dry-run. `app/chamados/tests/test_o317_passivo_pela_porta.py:287–299`. |
| `test_saida_noturna_c45_sem_banco` | A irmã simulada recebe mapa positivo. Conserva a prova de isolamento da primeira recusa e do plantio posterior. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:232–261`. |
| `test_validacao_respeita_tranca` | O mapa positivo permite alcançar o teste da guarda do fechamento, conservando sua asserção de trilha. `app/chamados/tests/test_validacao_respeita_tranca.py:91–101`. |
| `test_e4c_f5_voltaB_sitios` | O recibo passa a persistir a validação que a contagem lê. Conserva as asserções de encaminhamento e contagem. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:180–191`. |
| `test_e4_backfill_porta_c3` | A marca de criação e a ContextVar com default correto foram acrescentadas. O teste conserva a prova de veto anterior ao escritor e de chamada no controle permissivo. `app/chamados/tests/test_e4_backfill_porta_c3.py:463`, `app/chamados/tests/test_e4_backfill_porta_c3.py:642`, `app/chamados/tests/test_e4_backfill_porta_c3.py:753–762`. |

### FILA N4 — Prova incompleta de criação nos dublês

O dublê de `test_dia_batida_c1` simula uma nova entrada com `SimpleNamespace(pk=97)`, sem `criada_neste_toque`. O ramo real, portanto, classifica essa entrada simulada como reaproveitamento. O teste afirma apenas a verdade booleana da materialização e a chamada ao escritor. `app/chamados/tests/test_dia_batida_c1.py:317–351`, `app/chamados/services/materializacao.py:1867`.

O dublê de backfill continua despachando diretamente ao ramo de materialização, sem executar a conferência do mapa e o carimbo da unidade real. Essa limitação já existia e persiste após a adaptação. `app/chamados/tests/

[truncado em 20000 de 21889 caracteres]

## 20/12 14:30 · sessao 4d10d54db6e9 · - · - · origem=Ronald (tmux)

**Bloqueio (c) confirmado.** A inversão da folga é anterior à or8, que adiciona o participante Empresa → Colaborador capaz de fechar o ciclo. O mensal pós-commit também merece comparação com a main para determinar se a mesma batida já adquiria ambas as travas. `app/ponto/services/declarar_dia.py:188-193`, `app/ponto/portas/celula.py:267-279`, `app/chamados/reconciliador.py:1982-1985`, `app/ponto/services/fechamento.py:2334-2341`.

A correção deve alcançar `validar_pergunta`, que toma a trava antes mesmo de descobrir a resposta de folga, e a declaração direta de folga. Uma guarda na aquisição comum deve verificar as sentinelas existentes de precedência, com releitura do colaborador e de sua empresa sob trava. `app/chamados/services/validacao.py:756-760`, `:799-800`, `app/ponto/services/declarar_dia.py:188-209`, `app/folha/export.py:621-640`, `app/ponto/services/fechamento.py:1115-1137`.

O teste concorrente deve exigir que a retratação espere **Empresa**, já adquirida pela declaração antes de Colaborador, usando dois PIDs e `pg_blocking_pids`. Ambas as operações precisam concluir corretamente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:437-469`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:140`, `app/ponto/tests/test_declarar_dia.py:144-157`.

Censo e ressalvas enviados ao agente principal. Incidência real, reprodução executada e equivalência integral com a main [nao verificado]. Nenhuma escrita realizada.

## 20/12 14:30 · sessao b78c45bce0b3 · - · - · origem=Ronald (tmux)

**(b) confirmado por leitura.** A segunda descoberta mantém Empresa e Colaborador, mas o INSERT pela porta de chão pode ocorrer entre a leitura das abertas e o carimbo. A prova concorrente existente demonstra que a marca pode ficar visível enquanto seu callback espera Colaborador. `app/chamados/reconciliador.py:1982-1992`, `app/ponto/registro_batida.py:222-229`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:494-503`.

Uma releitura adicional apenas desloca a janela. A origem que escapa à serialização é a criação de Batida. Anotação e exclusão já tomam Colaborador antes de Batida. `app/ponto/registro_batida.py:346-348`, `:433-442`.

**A cobrança pode nascer novamente.** `motivo_retratado` exclui a pergunta antiga da identidade, do índice de unicidade e do dedup da emissão. Uma emissão posterior que acuse a entrada B pode criar uma pergunta nova. A efetiva ocorrência dessa emissão e a permanência das condições de detecção estão [nao verificado]. `app/chamados/models.py:2992`, `:3394-3403`, `:4434-4440`, `app/chamados/services/disputa_emissao.py:335`, `:438-450`, `:811-827`, `app/chamados/detector_anomalias.py:29-53`.

O teste concorrente precisa suspender o segundo julgamento imediatamente após obter `abertas=set()`, registrar B retroativa do mesmo dia em conexão distinta, observar sua existência enquanto seu callback espera Colaborador e deixar o primeiro julgamento prosseguir. A pergunta deve seguir viva, sem carimbo nem decisão de retratação. O cenário sem B deve continuar retratando. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:260-274`, `:471-516`, `app/chamados/reconciliador.py:1885-1923`. Vermelho por execução [nao verificado].

A retirada do callback terminal e do histórico agregado permite preservar a correção da detecção e da emissão, mas devolve a corrida original da saída concorrente ao emissor. `app/chamados/services/disputa_emissao.py:758-796`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:471-516`. Um desenho apoiado no veredito existente da lâmpada preserva a autoridade da ata. Seu alcance para pergunta sem célula exige prova adicional. `app/chamados/reconciliador.py:1372-1418`.

## 20/12 14:30 · sessao 2a4baf2f62cc · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado 2 | proximo: completar a ordem das travas nos atos compostos e certificar pelo Code | onde: app/ponto/portas/celula.py:272

## 1. Entrega

| Decisão | Implementação |
|---|---|
| D1 | K9 consulta K10 com a fonte do pagamento e conserva a autoridade individual do holerite. `app/folha/export.py:728–740` |
| D2 | O universo de competências inclui marcas ativas. A frase identifica pagamento fora do sistema. `app/ponto/management/commands/gerar_celulas.py:172–214` |
| D3 | Regeneração autônoma, edição e reversão consultam a guarda sob as travas. Há ressalvas nos atos compostos, descritas abaixo. `app/ponto/portas/celula.py:272`, `:739`, `:1397` |
| D4 | A exportação relê Empresa após adquirir sua trava. `app/folha/views.py:157–159` |
| D5 | O lote protegido adquire as travas antes de materializar o universo. A escrita confere também a janela do cadastro relido. `app/ponto/services/fechamento.py:748–765`, `:1137–1142` |
| D6 | A migration 0014 exige as três FKs, conferindo coluna e destino. `app/folha/migrations/0014_competenciapagaforadosistema.py:40–45` |
| D7 | Retorno `paga`, motivo `competencia paga`, indicador `todas_pagas` e texto correspondente na tela. `app/ponto/portas/he.py:411`, `app/ponto/services/ponta_pequena.py:35`, `app/ponto/services/gestao_he.py:519`, `app/templates/relatorios/index.html:129` |

A guarda financeira continua consultando K6, conforme D5 e GUARDA-10-B-2511. `app/ponto/services/fechamento.py:1937–1949`

## 2. Achados restantes de D3

### ACHADO 1 — Regeneração composta

O cadastro futuro trava as células antes de chamar a regeneração. A aquisição incondicional de Empresa e Colaborador nesse ponto poderia inverter a ordem em relação à edição. `app/ponto/services/cadastro_futuro.py:30–65`, `app/ponto/portas/celula.py:732–762`

A regeneração adquire ambas as travas quando inicia seu próprio ato. Nos atos compostos, conserva a aquisição preexistente para cobrança viva. A guarda passa a ser consultada dentro do atomic. `app/ponto/portas/celula.py:272–294`

Chamadores identificados:

| Chamador | Situação |
|---|---|
| Cadastro futuro | Pode chegar com células travadas. `app/ponto/services/cadastro_futuro.py:32`, `:54–65` |
| Sincronização de calendário | Trava vínculo e células antes da relavra. `app/escala/folgas.py:668–688` |
| Restauração de vínculo | Trava referências de células antes de chamar o suplemento futuro. `app/colaboradores/services/vinculo.py:1061–1071` |
| Propagação de template | Uma regeneração anterior do lote pode ter registrado Colaborador antes de chegar à empresa seguinte. `app/escala/services/cadastro_tipo.py:342–372` |
| Gerador em lote | As regenerações compartilham o atomic do comando. `app/ponto/management/commands/gerar_celulas.py:327`, `:349–353` |

A proteção concorrente integral desses compositores permanece pendente.

### ACHADO 2 — Chamadores que chegam com Colaborador travado

| Chamador | Comportamento da porta |
|---|---|
| Troca de plantão | A edição relê a guarda sob Colaborador, sem adquirir Empresa tardiamente. `app/ponto/portas/celula.py:897`, `:933`, `:731–739` |
| Permuta de plantões | A permuta trava os donos antes de encaminhar à troca. A mesma ressalva alcança a edição. `app/ponto/portas/celula.py:1186`, `:1263` |
| Desligamento | A cascata trava colaboradores antes de fechar os vínculos e alcançar a regeneração futura. `app/colaboradores/services/desligamento.py:158–184`, `:232`, `app/colaboradores/services/vinculo.py:685–691` |

O Plano de Folgas já possui a aquisição correta de Empresa antes de Colaborador. `app/escala/views_plano_folgas.py:115–123`

## 3. RED-CERTO — testemunhas novas

Arquivo `app/folha/tests/test_competencia_paga_lote2.py`. Os casos concorrentes utilizam `TransactionTestCase` e o escritor real em outra conexão, com confirmação de PID distinto. `app/folha/tests/test_consumidores_competencia_paga.py:60–79`

| Teste | Motivo previsto do RED na BASE | Produção que deve matá-lo | [nao verificado]
|---|---|---|
| L1 regenerar, linha 83 | K9 ignora a marca ativa e a competência fica aberta. | `app/folha/export.py:731`, `app/ponto/management/commands/gerar_celulas.py:172` |
| L1 editar, linha 86 | A edição aceita o dia exclusivamente marcado. | `app/ponto/portas/celula.py:739–752` |
| L1 reverter, linha 89 | A reversão aceita restaurar o DNA anterior da competência marcada. | `app/ponto/portas/celula.py:1397–1399` |
| L2 regenerar, linha 134 | A marca confirma após a leitura aberta. O resultado anterior permite escrever. | `app/ponto/portas/celula.py:272–294` |
| L2 editar, linha 137 | A marca confirma entre a guarda e a trava. | `app/ponto/portas/celula.py:732–739` |
| L2 reverter, linha 140 | A marca confirma depois da guarda inicial. | `app/ponto/portas/celula.py:1391–1399` |
| L3, linha 168 | O TXT utiliza o corte 21 carregado antes da trava e inclui 18/10. | `app/folha/views.py:158` |
| L4, linha 189 | O lote usa a janela anterior e contabiliza a falta de 18/09. O teste exige a falta de 17/08 no mensal e no DiaPago. | `app/ponto/services/fechamento.py:748–765` |
| L4b, linha 210 | O avulso confirma apenas o identificador da empresa e grava a apuração anterior à mudança de corte. | `app/ponto/services/fechamento.py:1137–1142` |
| L5, linha 222 | Controle esperado verde na BASE. Uma competência somente marcada deve recalcular. | `app/ponto/services/fechamento.py:1937–1949` |
| L6, linha 235 | A migration aceita a tabela preexistente mesmo sem uma FK. Cada uma das três é retirada isoladamente no teste. | `app/folha/migrations/0014_competenciapagaforadosistema.py:40–45` |

Os resultados dos testes são previsões por leitura estática. Execução do RED e da suíte [nao verificado]. [nao verificado]

## 4. Oito mutantes para certificação

| Mutante | Arquivo e trecho original da cura | Trecho mutado | Teste que deve cair | [nao verificado]
|---|---|---|---|
| M1 | `app/folha/export.py:731` — `fonte = competencia_ja_paga(..., fonte=True)` | Restaurar a fonte calculada exclusivamente por K6. | L1 |
| M2 | `app/ponto/management/commands/gerar_celulas.py:172` — inclusão dos pares de marcas ativas | Suprimir essa inclusão. | L1 |
| M3 | `app/ponto/portas/celula.py:278` — `if ato_autonomo or tem_cobranca:` | `if tem_cobranca:` | L2 regenerar |
| M4 | `app/ponto/portas/celula.py:739` — leitura da guarda após E→C | Mover a leitura da guarda para antes das travas. | L2 editar |
| M5 | `app/ponto/portas/celula.py:1396–1399` — segunda consulta à guarda | Suprimir a segunda consulta e conservar a inicial. | L2 reverter |
| M6 | `app/folha/views.py:158` — `empresa = Empresa.objects.get(pk=empresa.pk)` | Suprimir a releitura. | L3 |
| M7 | `app/ponto/services/fechamento.py:748–765`, `:1139–1142` — aquisição antecipada e conferência da janela | Restaurar a aquisição posterior à materialização e conferir somente `empresa_id`. | L4 e L4b |
| M8 | `app/folha/migrations/0014_competenciapagaforadosistema.py:40–45` — conferência das FKs | Suprimir a conferência de `marcado_por`. | L6 |

Mortes dos mutantes [nao verificado].

## 5. Fila 6 e selos existentes

A busca alcançou os testes de ponta pequena e o card de Relatórios. O teste T3 também exige explicitamente o indicador `paga`. `app/ponto/tests/test_ponta_pequena_na_borda.py:107–110`, `app/ponto/tests/test_ponta_pequena_prazo_evento.py:321`, `app/relatorios/tests/test_index_enxuto.py:114–118`, `app/folha/tests/test_consumidores_competencia_paga.py:162`

Os leitores produtivos identificados usam o retorno internamente, na vigia, no comando e nos contextos renderizados. Exposição por API móvel ou persistência dessas chaves [nao verificado]. `app/ponto/services/vigia_de_hora.py:114`, `app/ponto/management/commands/recusar_ponta_pequena.py:94–109`, `app/chamados/views.py:797`, `app/relatorios/views.py:49`

O selo anterior que exige ausência de trava adicional na frota sem cobrança foi preservado. Seu mutante acompanha a condição atual. `app/ponto/tests/test_e4b_c5_sem_banco.py:1510–1512`, `app/chamados/tests/e4b_c7_mutantes.py:155–157`

## 6. Validação e conclusão

- `python3 -m py_compile` concluído com êxito nos 19 arquivos Python alterados.
- `git diff --check` concluído sem erros.
- Suíte Django, migrations em banco, mutantes e impacto em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** K9 compõe K10 e holerite. A aquisição e a releitura utilizam as portas existentes. Juízes novos, zero. `app/folha/export.py:728–740`, `app/ponto/portas/celula.py:278–294`

A entrega cobre as três corridas unitárias por construção. A certificação e a resolução dos dois achados de composição transacional permanecem abertas.

## 20/12 14:30 · sessao 9c9ed48a84fb · - · - · origem=Ronald (tmux)

**(a) Confirmado.** Há quatro caminhos de produção que podem sobrescrever o contexto recém-agregado: alerta diário, escalonamento N3, solicitação web de correção e upload de foto. Os três métodos vulneráveis são `anotar_contexto`, `renovar_contexto` e `aparar_motivo_respondido`. O agregador usa a trava do colaborador, mas os escritores externos preservam sua instância antiga até o `UPDATE`, perdendo silenciosamente informações recentes. `app/chamados/models.py:2422-2438`, `:2577-2625`, `app/chamados/services/disputa_emissao.py:579-634`.

A cura na origem exige releitura e reavaliação das guardas sob a ordem existente Colaborador → Disputa. Na foto, a consulta de vitalidade também deve acontecer sob essa proteção. Os testes de ausência de consultas na repetição da anotação exigem conciliação explícita com a nova necessidade de reler o estado corrente. `app/chamados/models.py:3240-3308`, `app/api/foto_recebida.py:117-129`, `app/chamados/tests/test_porta_anotacao_contexto.py:196-198`, `:220-223`.

**(b) A pergunta pode renascer.** `motivo_retratado` sai do domínio da identidade. Uma próxima emissão apta sobre o mesmo dia pode criar nova pergunta, inclusive dentro da mesma disputa. A ocorrência dessa próxima emissão e sua aceitação pelas demais guardas estão [nao verificado]. `app/chamados/models.py:2988-2992`, `:3394-3404`, `app/chamados/services/disputa_emissao.py:438-450`, `:811-835`.

**Desenho reduzido.** Retirar a retratação nova permite conservar o detector histórico e o refiltro durante a emissão, eliminando a evidência agregada e o segundo atomic. Permanece a corrida na qual a emissão lê aberta e a saída commita antes de nascer a pergunta. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470-516`.

Retratar genericamente pela ausência de entrada aberta em determinado dia é insuficiente. `orfao_14h` pertence à família MARCO e a fábrica também gera perguntas legítimas pela ata. A evidência compartilhada por dia pode alcançar essas perguntas. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045`, `app/chamados/services/fabrica_da_celula.py:139-176`, `app/chamados/reconciliador.py:1872-1893`.

Análise exclusivamente por leitura, sem execução de testes nem alterações de arquivos. A correspondência exata com a main permanece [nao verificado]. [nao verificado]

## 20/12 14:29 · sessao ece5167872f3 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 1 | fila 10 | proximo: fechar a concorrencia da filiacao empresarial na pauta e certificar novamente | onde: app/escala/services/cadastro_realidade.py:545

## 1. Veredito de B1 e B3

| Bloqueio original | Veredito |
|---|---|
| B1 — Limite de HE anterior à trava | **Curado na origem.** A condição pelo limite antigo saiu. O decisor recebe o colaborador relido sob Empresa e Colaborador. O contraexemplo 0→15 está fechado. `app/chamados/reconciliador.py:1722–1730` |
| B3 — Corte anterior à trava | **Curado na origem.** A Empresa é relida antes da consulta K10 e do cálculo da janela. O contraexemplo 21→15 está fechado. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121` |

A execução independente dos dois contraexemplos está [nao verificado]. O placar fornecido registra os respectivos REDs na base. `x_6_placar.txt:2`.

## 2. Achado bloqueante

### BLOQUEIA 1 — A pauta ainda pode misturar a empresa da competência com a empresa atual do colaborador

O comando protege o cadastro da Empresa. O predicado do beco materializa primeiro as células dos colaboradores daquela empresa e, em outra consulta, carrega os colaboradores exclusivamente pelos PKs selecionados. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104`, `app/escala/services/cadastro_realidade.py:538–545`.

Contraexemplo:

1. A tem outubro marcado como pago e corte 21. B tem novembro aberto e corte 15. C pertence a A e possui um beco válido em 18/10.
2. A pauta trava A e seleciona a célula de C. `app/escala/services/cadastro_realidade.py:538`.
3. O cadastro transfere C para B pela porta real `salvar_inteiro`. O escritor trava C e grava sua nova empresa. A trava de A não impede essa transferência. `app/colaboradores/views.py:1432`, `:1461`, `app/colaboradores/services/colaborador.py:84–91`, `:152–160`.
4. A segunda consulta carrega C já pertencente a B. A janela conservada continua sendo a de A. A carga da tarefa consulta a competência considerando a empresa atual de C. `app/escala/services/cadastro_realidade.py:545–552`, `app/chamados/services/tarefa_do_dia.py:612–624`.
5. Permanecendo verdadeiro o predicado do beco, C entra na pauta ancorada em A/outubro, embora seu cadastro relido corresponda a B/novembro, aberta. `app/escala/services/cadastro_realidade.py:579–597`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:131–158`.

A inconsistência está na alimentação do próprio consumidor desta volta. Existe escritor cadastral de produção capaz de produzir a intercalação. A reprodução integral do beco desde seu nascimento e a execução concorrente desse caso estão [nao verificado].

Classifico como bloqueante pela mistura de filiação empresarial durante a decisão de escrita. `CLAUDE.md:162–167`.

## 3. Outbox e porta composta

| Situação | Veredito |
|---|---|
| Caminho ordinário do cron | Reconciliação sob C, fábrica sob C em outro atomic, decisão sob E→C em terceiro atomic. `app/chamados/reconciliador.py:1706–1730` |
| Colaborador transferido duas vezes | A porta compara a empresa relida com a travada a cada tentativa. No atomic externo da execução ordinária, libera as travas da tentativa anterior antes de repetir. `app/ponto/services/fechamento.py:2332–2343` |
| Colaborador desaparece | O `DoesNotExist` da releitura durante a entrada na porta permite baixa normal, ressalvadas falhas anteriores. `app/chamados/reconciliador.py:1725–1744` |
| Colaborador inativo | O decisor utiliza a situação relida e veta a recusa antes do espelho. `app/ponto/services/ponta_pequena.py:49–56` |
| Exceção dentro da decisão | Sai do atomic da HE, alcança o tratamento externo e deixa o evento pendente com tentativa acrescida. `app/chamados/reconciliador.py:1730–1738` |
| `Empresa.DoesNotExist` ou de outro modelo | Propaga para o tratamento de falha. A captura interna é específica de `Colaborador.DoesNotExist`. `app/folha/export.py:614`, `app/chamados/reconciliador.py:1726–1733` |
| `Colaborador.DoesNotExist` nascido dentro da decisão | Também propaga. O `else` que executa o decisor está fora da captura da entrada. `app/chamados/reconciliador.py:1725–1733` |

### FILA 8 — A porta composta admite aquisição tardia de Empresa quando chamada sob Colaborador

Contraexemplo concreto de uso da porta:

- Um chamador abre atomic e trava C.
- Outro ato trava E e tenta adquirir C.
- O primeiro chama `_colaborador_do_evento_travado`, que tenta adquirir E sem conferir a ordem previamente.

As aquisições ficam invertidas. Se houver transferência durante um atomic ancestral, o `continue` também pode conservar as travas anteriores até o commit externo. `app/ponto/services/fechamento.py:2334–2342`, `app/folha/export.py:599–618`.

O chamador de produção localizado do consumidor é o management command, que chega pelo escopo de exclusividade, sem atomic externo declarado. Por isso, mantenho em fila. Chamador de produção do consumidor que já chegue com C travado [nao verificado]. `app/chamados/management/commands/consumir_eventos_celula.py:17–31`.

### FILA 9 — A espera pela entrega alcança agora empresas com limite zero

Contraexemplo concreto. Um lote contém primeiro um colaborador de empresa com limite zero cuja linha está travada por uma exportação, seguido de colaboradores de outras empresas. A m5 espera pela primeira Empresa antes de descobrir o zero. A m4 pulava essa aquisição. Os demais grupos aguardam, e o prazo de 45 segundos somente é conferido ao final do lote. `app/folha/views.py:126–157`, `app/chamados/reconciliador.py:1544`, `:1696`, `:1725`, `:1749`.

A exclusividade por schema impede que a próxima execução do cron ultrapasse a execução em espera. `app/chamados/reconciliador.py:1557–1576`.

A aquisição é parte expressa de D1. A degradação efetiva do tempo de drenagem, o volume afetado e a duração das esperas estão [nao verificado].

### Outro chamador da porta composta

O efeito mensal de `recalcular_por_evento` continua chamando a mesma porta através do efeito agendado após commit. Seu contrato permanece igual, pois a implementação da porta foi preservada. `app/ponto/services/fechamento.py:2261–2276`, `:2291–2298`, `:2323–2343`.

A releitura inclui todos os campos de C e E, incluindo situação, empresa, corte, limite, ativação, vigência e piso da janela de HE. As células, decisões, batidas e o espelho continuam consultados pelo decisor dentro do escopo protegido. `app/ponto/services/fechamento.py:2330–2342`, `app/ponto/services/ponta_pequena.py:49–110`, `app/ponto/services/espelho.py:437–443`.

## 4. Pauta

A instância anterior de **Empresa** fornece somente o PK necessário à aquisição e à releitura. Fonte, seleção de competências, janela, texto da cabeça e âncora utilizam a releitura. Resta o problema de filiação empresarial descrito no bloqueante. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–152`.

| Efeito da desativação entre lista e trava | Resultado |
|---|---|
| Código de saída | O `continue` segue normalmente para a próxima empresa. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106–107` |
| Reversão | A empresa descartada não acrescenta PKs. Se nenhuma pauta for escrita, o arquivo não chega a ser criado. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:154–159` |
| Resumo | A empresa descartada não acrescenta dias, colaboradores nem cabeças. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:129–130`, `:163–164` |
| Modo seco | Continua sem `travar_entrega`. Com cadastro e dados estáveis, compartilha fonte, janela, predicado, textos e identidade da pauta. A diferença esperada é a escrita e seu contador. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–150` |

## 5. REDs e mutantes

O placar registra quatro falhas na base, seis mutantes mortos e controle verde. `x_6_placar.txt:1–8`. [nao verificado]

| Caso | Asserção discriminante identificada |
|---|---|
| RED T9a | Exige uma recusa após 0→15. `app/folha/tests/test_consumidores_competencia_paga.py:383` |
| RED T9c | Exige recusa sem falha e registro exclusivo de B antes de C. `app/folha/tests/test_consumidores_competencia_paga.py:433–434` |
| RED T6b | Exige zero cabeça e zero filha em outubro. `app/folha/tests/test_consumidores_competencia_paga.py:636–637` |
| RED T6c | Exige que somente o dry consulte a fonte da empresa desativada. `app/folha/tests/test_consumidores_competencia_paga.py:655` |
| M1 | Restaura seleção pelo limite antigo. T9a exige a recusa ausente. `app/folha/tests/test_consumidores_competencia_paga.py:383` |
| M2 | Entrega o cadastro antigo. T9a e T9b exigem resultados opostos após a alteração. T9c exige a Empresa correta. `app/folha/tests/test_consumidores_competencia_paga.py:383`, `:388`, `:433–434` |
| M3 | Trava A e relê C em B. T9c exige a decisão válida sob B. `app/folha/tests/test_consumidores_competencia_paga.py:433–434` |
| M4 | Suprime a releitura da Empresa. T6b e T6c discriminam corte e atividade antigos. `app/folha/tests/test_consumidores_competencia_paga.py:636`, `:655` |
| M5 | Suprime o descarte da inativa. T6c discrimina a consulta indevida. `app/folha/tests/test_consumidores_competencia_paga.py:655` |
| M6 | Engole a falha da recusa. T10 exige ausência de baixa, tentativa acrescida e reversão da decisão. `app/folha/tests/test_consumidores_competencia_paga.py:468–472` |

Todos os nomes de testes vermelhos do placar coincidem com as mordidas esperadas. Os tracebacks e a identificação da asserção que efetivamente encerrou cada execução estão [nao verificado]. [nao verificado]

**T9b é controle verde na base.** A m4 já entrava no segundo atomic quando o limite inicial era positivo e então relia o cadastro. O limite atualizado para zero interrompia o decisor. A ausência de T9b entre os quatro vermelhos é coerente com esse comportamento. `app/ponto/services/ponta_pequena.py:117`, `x_6_placar.txt:2`.

### Qualidade das testemunhas

- As duas conexões são comprovadas pela comparação de PIDs PostgreSQL, com confirmação do escritor antes de prosseguir. `app/folha/tests/test_consumidores_competencia_paga.py:60–78`.
- T9a–T9c utilizam registro real das batidas, cartório, leitura dos nove minutos e emissão real do evento. `app/folha/tests/test_consumidores_competencia_paga.py:318–342`.
- T9c prova a transferência **entre os atomics**. A transferência durante a aquisição da Empresa e a repetição dupla da porta continuam sem testemunha nesta volta. `app/folha/tests/test_consumidores_competencia_paga.py:409–419`.
- T6b e T6c usam escritor cadastral e comando reais. O beco continua montado diretamente pela fixture, inclusive ata e veredito. Essa ressalva integra a FILA 3 herdada. `app/folha/tests/test_consumidores_competencia_paga.py:584–628`, `app/escala/tests/test_f3_beco1_folga_na_lista.py:91–127`.

### Os três dublês ajustados

Preservaram suas asserções de relógio, retratação, carimbos, falha e reprocessamento. O `nullcontext` representa a entrada na porta composta, sem provar suas travas. A prova específica de precedência permanece no T9 e no T9c. `app/chamados/tests/test_os6_relogio_memoria.py:750–760`, `app/ponto/tests/test_e4b_c5_sem_banco.py:248`, `:443–452`, `app/ponto/tests/test_os6_turno_aberto_saida.py:520`, `:618–669`, `app/folha/tests/test_consumidores_competencia_paga.py:300–304`, `:434`.

### Asserção retirada do T9

**Retirada correta.** A ausência de aquisição da Empresa com limite zero era precisamente o atalho que permitia B1. Permanecem zero consulta ao espelho, zero recusa, zero falha e baixa do evento. `app/folha/tests/test_consumidores_competencia_paga.py:306–316`.

## 6. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum juiz adicional introduzido. K10 continua sendo consultado pelo decisor e pela pauta. `app/ponto/services/ponta_pequena.py:58–64`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108` |
| Derivação paralela | Janela e minutos continuam saindo das autoridades existentes. `app/ponto/services/ponta_pequena.py:75–81`, `app/ponto/services/he_pendente_lavrado.py:90`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:120` |
| Ordem de trava | Correta na entrada ordinária da HE. Ressalvas das FILAS 8 e 9. `app/ponto/services/fechamento.py:2334–2342` |
| Órfão | A importação antiga de `travar_entrega` saiu do consumidor. `app/chamados/reconciliador.py:1675–1679` |
| Selo sem mordida | Os seis mutantes têm asserções discriminantes identificadas. A prova dos tracebacks está [nao verificado]. `x_6_placar.txt:3–8` |
| Texto que diz mais que código | O compromisso de uso da Empresa relida está atendido. A proteção integral da filiação empresarial na pauta permanece bloqueada. `app/escala/services/cadastro_realidade.py:538–545` |

### FILA 10 — Dublês residuais da aquisição antiga

Os três ambientes ainda fornecem `travar_entrega=Mock()` diretamente em `folha.export`, embora a nova porta simulada simplesmente devolva o colaborador por `nullcontext`. Esses atributos deixaram de representar a aquisição da etapa HE. `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520`.

## 7. Fila herdada da m4

Os sete achados anteriores permanecem contabilizados.

| Fila | Contraexemplo conservado |
|---|---|
| 1 — Migration | Tabela com índice correto e FK de autoria ausente passa na conferência. `app/folha/migrations/0014_competenciapagaforadosistema.py:21` |
| 2 — Catraca | Alias `f = form` seguido de `f.save()` escapa da conferência literal. `app/core/censo_escritas.py:609`, `:734` |
| 3 — Testemunhas | Publicação de holerite e produção integral do beco continuam sem testemunha de origem. `app/folha/tests/test_competencia_ja_paga.py:221`, `app/escala/tests/test_f3_beco1_folga_na_lista.py:91` |
| 4 — K10 em dois instantes | Marcar após a leitura da marca e invalidar o TXT antes da segunda leitura pode produzir falso negativo. Produtor real de invalidação sem substituta [nao verificado]. `app/folha/services/competencia_paga.py:52–68` |
| 5 — Retomada | Desfazer uma marca após a baixa do evento pode deixar o dia sem novo evento. `app/folha/services/competencia_paga.py:124`, `app/ponto/services/vigia_de_hora.py:108–124` |
| 6 — Vocabulário | Pagamento exclusivamente externo continua recebido como `entregue=True`. `app/ponto/portas/he.py:411`, `app/ponto/services/gestao_he.py:519` |
| 7 — Registro | K10 implementado permanece ausente do registro vivo. `app/folha/services/competencia_paga.py:37`, `app/core/juizes.py:185–188`, `:352–362` |

## 8. Certificação e limite do laudo

A volta fornecida registra o hash solicitado, **20.993 testes, zero vermelhos e Ruff verde**. `x_7_volta.txt:1`. [nao verificado]

A execução independente, a confirmação independente do hash, a incidência dos contraexemplos em produção e a comparação monetária da frota estão [nao verificado].

B2 permanece reservado à junção, conforme o escopo informado. Sua cura nessa junção está [nao verificado].

Laudo entregue em leitura estática, sem alterações de arquivos.

## 20/12 14:29 · sessao a05dfbc9871e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval corrigido ao chat | onde: app/chamados/tests/test_e1_v13_ordem.py:3

## DIVERGÊNCIAS

### 1. A ordem atribuída à E1 está errada

A **E1-ORDEM-POR-TRANSACAO** determina que toda transação que escreve Disputa, Chamado ou Pergunta trave antes o Colaborador dono. Havendo vários colaboradores, a aquisição ocorre por PK crescente. A ordem global dessas entidades é Colaborador → Disputa → Chamado → Pergunta. A regra está implementada e permanece vigente. (`app/chamados/tests/test_e1_v13_ordem.py:3-7`, `app/chamados/models.py:3241-3249`, x_2 `BACKLOG.md:2140`.)

A ordem Empresa → Colaborador pertence ao contrato da trava da entrega, inclusive ao aval **LEIS-MADRUGADA-2711-0825**, item 4. (`app/folha/export.py:599-604`, `app/chamados/tests/test_e4c_f5_c4_red.py:1128-1131`.)

**Frase corrigida:** “E1-ORDEM-POR-TRANSACAO (Colaborador antes de Disputa, Chamado e Pergunta, por transação, com os donos em ordem de PK); LEIS-MADRUGADA-2711-0825 item 4 (Empresa antes do Colaborador quando a trava da entrega for exigida).”

### 2. O aval da E4B citado foi substituído

O **E4B-RECALCULO-FORA-DA-TRAVA-0612-1200** foi substituído integralmente cinco minutos depois pelo PACOTE-0612-1205. A solução técnica do outbox foi posteriormente aprovada pelo **LIBERA-E4B-0612-1550**. (x_2 `PROMPTS.md:3574`, `RELATO.md:5621`, `RELATO.md:529`; `app/docs/PROMPTS.md:3591`.)

**Frase corrigida:** “PACOTE-0612-1205 item 3 e LIBERA-E4B-0612-1550 (recalculo da regen pelo outbox existente, com trilha do veto e sem travar a Empresa em toda regeneração).”

### 3. A proibição de `on_commit` está generalizada indevidamente

O **O-OUTBOX-CONTRATO-DE-ENTRADA** exige a gravação do `EventoCelula` no mesmo atomic do veredito. O consumidor executa o processamento posteriormente. O próprio `LEIS.md` classifica esse corte entre os atos. (`app/docs/CORTES.md:565`, `app/docs/LEIS.md:212`, `app/docs/LEIS.md:391`.)

Há usos existentes de `on_commit` amparados por decisões escritas.

- FECHAMENTO-ONLINE, para preservar a batida de chão diante de falha no recálculo. `app/ponto/services/fechamento.py:2184-2200,2282-2284`.
- CONTRATO-20-DOIS-EVENTOS, E2, para reavaliação após regeneração. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:1-9`, `app/ponto/portas/celula.py:626`.
- As próprias guardas citadas no aval utilizam sentinelas `on_commit` para acompanhar a duração das travas. `app/chamados/services/trava_do_colaborador.py:33-40,84`, `app/folha/export.py:583-586,618`.

**Frase corrigida:** “Nos fluxos sujeitos ao contrato do outbox, o evento durável nasce no atomic do fato e é processado pelo consumidor. Respeitar os usos de `on_commit` previstos nos desenhos aprovados.”

### 4. O modelo de brief versionado não foi localizado

A existência de um arquivo específico de modelo está **[nao verificado]**. A regra existente aponta briefs em `logs/<OBRA>/`, diretório ignorado pelo Git. A cópia disponível é produzida por `git archive`. (`bin/disjuntor.py:3253-3260`, `.gitignore:53-54`, `bin/codex_pergunta.sh:34`.)

O PRONTO pode ser cumprido alterando a conduta versionada que já rege os briefs e verificadores.

**Frase corrigida:** “Registrar a conduta no bloco CODEX item 5(a) da skill `cura-e-selos`, pelo rito da petrea.”

Fundamento: `.claude/skills/cura-e-selos/SKILL.md:38-45`, `CLAUDE.md:293-306`.

### 5. A medida de 48 verificadores e 30 bloqueados não confere com x_3

Na janela indicada, considerando as colheitas diretas de `verif_*/r.rc`, até 20/12 às 14h, a recontagem é:

| Resultado | Quantidade |
|---|---:|
| Laudos com bloqueio | 24 |
| Laudos sem bloqueio | 19 |
| RC 0 sem veredito informado | 1 |
| Verificadores não abertos | 7 |
| Verificador superado, RC 9 | 1 |
| Total de colheitas | **52** |

Prova da recontagem em x_3:

- Com bloqueio: RELATO:649, 668, 673, 702, 714, 739, 900, 992, 1021, 1025, 1040, 1067, 1109, 1131, 1219, 1225, 1233, 1306, 1333, 1339, 1341, 1376, 1384, 1401.
- Sem bloqueio: RELATO:631, 632, 675, 781, 786, 855, 859, 877, 919, 922, 923, 972, 987, 1058, 1080, 1108, 1182, 1362, 1444.
- Demais: RELATO:621, 704, 910, 1013, 1135, 1164, 1291, 1300, 1313.

Entre os 43 laudos com veredito conhecido, **24/43 = 55,8% com bloqueio**. O resumo adicional da pr3, com sete bloqueios, aparece em x_3 RELATO:21. Incluí-lo resulta em 25/44 = 56,8%.

A proporção alegada de 30/48 corresponde a 62,5%. A origem desses dois números e a atribuição de aproximadamente metade dos bloqueios à escrita concorrente permanecem **[nao verificado]**.

**Frase corrigida:** “Na amostra fornecida, 24 dos 43 laudos com veredito conhecido têm bloqueio; a medida integral e a distribuição por lei serão conferidas nos registros completos.”

### 6. O PRONTO precisa definir a unidade e a janela

A janela apresentada no aval tem 19 horas. A fórmula escrita conta verificadores de todas as voltas, inclusive de uma mesma obra. Por exemplo, ABONO tem a9 bloqueado e a10 e a11 verdes. (x_1; x_3 RELATO:649, 781, 1362.)

O rendimento por primeiro laudo de cada obra exigiria consultar seu histórico anterior. A cobertura desse histórico e as citações literais das leis nos laudos anteriores estão **[nao verificado]**.

**Frase corrigida:** “Medir a proporção de laudos concluídos sem bloqueio, em todas as voltas, nas 24 horas anteriores e posteriores à entrada em vigor da conduta. Contar as citações por lei nos laudos existentes, identificando lacunas de registro.”

## NOTAS

### ATOMICIDADE-DA-PORTA

Referência correta e vigente. O corte exige transação para a porta de escrita, verificação AST e prova em `TransactionTestCase`. O selo existe e a correção das violações consta como feita em 13/12. A dívida de testes continua regida pelo teto existente. (`app/docs/PROMPTS.md:1327`, `bin/tests/test_atomicidade_da_porta.sh:2-14,90-106`, `app/docs/BACKLOG.md:2689-2690`.)

### PORTA-CONFERE-TRAVA

Referência correta. A obra está fechada e arquivada como feita. A porta confere e entrega o dono relido sob a trava, conforme RESPOSTA-LEI-C20-PURO-2311-1450. (x_2 `BACKLOG.md:2140`, `CORTES.md:712`.)

Na cópia, as chamadas diretas de `exigir_colaboradores_travados` em produção são:

| Sítio | Referência |
|---|---|
| `DisputaSupervisao.remover_motivo` | `app/chamados/models.py:2501` |
| `PerguntaDisputa.descarimbar_em_lote` | `app/chamados/models.py:4094` |
| `DecisaoPergunta.registrar` | `app/chamados/models.py:5329` |
| `reabrir_para_correcao` | `app/chamados/services/disputa_emissao.py:1852` |
| `retratar_perguntas_absolvidas_por_celula` | `app/chamados/reconciliador.py:733` |
| Foto E4B | `app/chamados/services/foto_e4b.py:236` |
| `donos_relidos_sob_a_trava` | `app/chamados/services/trava_do_colaborador.py:112` |

A última função também atende indiretamente outras portas, inclusive fechamento de disputa, materialização e Resolver. (`app/chamados/models.py:2326`, `app/chamados/services/materializacao.py:1167,2481`, `app/ponto/services/veredito_celula.py:261,371`.)

A guarda cabe na porta que exige a trava do dono. Ela confere o registro e recusa a falta da trava. A releitura efetiva do cadastro cabe em `donos_relidos_sob_a_trava`. O juiz C20 recebe a instância, usando a estampa apenas como chave do memo. (`app/chamados/services/trava_do_colaborador.py:92-112`, `app/chamados/juizes.py:1157-1159,1234-1245`.)

**Existe guarda equivalente para Empresa.** `exigir_entrega_travada`, com possibilidade de conferir também a ordem pelo argumento `antes_de`. Já é chamada em `DecisaoPergunta._conferir_estoque`. (`app/folha/export.py:650-665`, `app/chamados/models.py:5423-5435`.)

### Lugar da conduta e rito

- `fila-e-dossie` já exige leis herdadas com arquivo:linha para mão única. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.
- `cura-e-selos` já exige que o pre-verificador receba as leis dos sítios tocados e examine a ordem das travas. É o ponto adequado para ampliar a conduta a todo brief de escrita. `.claude/skills/cura-e-selos/SKILL.md:38-45`.
- O disjuntor possui o leitor do conteúdo dos briefs. A pergunta de autoconferência deve ficar fora do campo `perguntas de lei`, cuja sintaxe exige resolução pelo Ronald. `bin/disjuntor.py:3153-3159,3203-3228`.
- O diff na skill é **petrea, mão única, com opus final completo e APROVA-DIFF**. `CLAUDE.md:293-306`.

### Os briefs recentes

O x_4 traz censo de escritores, mas declara que a volta não os modifica. Ainda assim, D2 altera a leitura decisória em `validar_pergunta`, cabendo conferir sua relação com a porta de escrita.

O x_5 já exemplifica grande parte da conduta pretendida. D3 exige ordem das travas e releitura, D4 exige releitura da Empresa e D5 exige releitura do corte. Os testes L2 a L4 verificam essas corridas. Falta citar nominalmente os cortes correspondentes. [nao verificado]

### Viabilidade

A conduta corrigida cabe no texto existente da skill, sem mudança de script, hook, selo ou teto. O ritual de verificação existente já comporta a conferência pretendida. (`.claude/skills/cura-e-selos/SKILL.md:38-45`, x_1 PROIBIDO.)

A medida posterior pode ser registrada após 24 horas usando as colheitas existentes. A disponibilidade integral dos laudos da janela anterior permanece **[nao verificado]**.

## Parágrafo proposto para o brief

> Todo diff que toca porta de escrita cita, com arquivo:linha, as leis e cortes aplicáveis. Conferir ATOMICIDADE-DA-PORTA, E1-ORDEM-POR-TRANSACAO, PORTA-CONFERE-TRAVA, a ordem da trava da entrega quando exigida e os contratos vigentes do outbox. Usar as guardas existentes onde cabem. O cadastro usado na decisão é relido sob a trava? O evento durável nasce no atomic do fato quando o contrato o exige? O verificador confere essas condições pelo diff e nomeia a lei ou o corte efetivamente violado em cada bloqueio correspondente.

Fundamento: `.claude/skills/cura-e-selos/SKILL.md:38-45`, `app/chamados/tests/test_e1_v13_ordem.py:3-7`, `app/folha/export.py:650-665`, `app/docs/CORTES.md:565` e x_2 `RELATO.md:529`.

## 20/12 14:29 · sessao 471023eea38e · Q-VIVAS-LEITORES-SEM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver ao construtor para preservar a porta de resposta, propagar hoje e completar a prova de custo | onde: app/chamados/services/janela_colab.py:78

## 1. Perda de ações

**BLOQUEIA 1 — Pergunta viva sem destino explícito perde a porta que tinha na base.**

Contraexemplo concreto, percorrendo o produtor existente:

1. Chamado antigo de furo, fechado, com uma pergunta respondida que satisfaz `q_vivas`, mas está morta pelo C6, como a fixture do RED. (`app/chamados/tests/test_c1_janela_colab.py:86-130`)
2. O administrador reabre sua disputa. A reabertura do chamado pode ser recusada porque a premissa está regularizada. O chamador ignora esse retorno e cria uma nova pergunta de conversa sem `chamado_destino`. (`app/chamados/models.py:1452-1454`, `1505-1510`, `app/chamados/services/acoes_disputa.py:275-283`)
3. Essa conversa nasce viva e é exibida no cartão do container pela regra de `chamado_que_lista`. (`app/chamados/models.py:3443-3452`, `app/chamados/juizes.py:346-350`, `1678-1679`, `app/chamados/services/fio.py:117-118`)
4. Na base, a primeira pergunta assegura a presença do chamado. Na versão nova, ela morre no C6, a conversa fica fora da triagem inicial e sua presença impede a correção. O chamado inteiro sai. (`x_1_diff.patch`, `app/chamados/services/janela_colab.py:78-112`, `app/chamados/models.py:2700-2706`)
5. O detalhe deixa de oferecer **Responder em Meu Atendimento**, embora exista resposta admissível pela porta do colaborador. (`app/chamados/views.py:223-240`, `1280-1287`, `app/templates/chamados/detalhe_local.html:56-58`)

Há produtor para o contraexemplo no código corrente. Sua ocorrência entre os 613 chamados retirados [nao verificado].

| Ação | Efeito nos chamados retirados |
|---|---|
| Responder ou corrigir diretamente uma pergunta morta | HTML e REST já recusavam pelo C6. `app/chamados/views.py:1280-1287`, `app/api/views.py:2568-2575` |
| Responder pergunta viva ancorada pelo container | Regressão demonstrada no BLOQUEIA 1. |
| Solicitar correção/reabrir questionário | Preservada quando o predicado do cartão autoriza. A porta ainda exige respostas efetivamente corrigíveis. `app/chamados/models.py:2700-2706`, `2775-2784` |
| Declarar hora ou ausência | O formulário do cartão exige `aberto` ou `em_analise`. Esses estados permanecem entre as candidatas. `app/templates/chamados/partials/_card_atendimento.html:215-231`, `410-425` |
| Enviar mensagem | O resolvido mantém o formulário no detalhe. O fechado já não o oferecia. Os POSTs existentes continuam podendo receber mensagem tardia. `app/templates/chamados/detalhe_local.html:374-416`, `app/chamados/views.py:1087-1096` |
| Anexar atestado | O formulário do cartão independe do status do chamado. A autorização efetiva depende da ausência estar aberta. `app/templates/chamados/partials/_card_atendimento.html:67-74`, `app/api/views.py:3041-3047` |
| Aceitar escala ou agenda | Ambas as portas recusam chamados em `ENCERRADOS`. `app/chamados/services/acoes_chamado.py:89-94`, `132-137` |

O produtor normal de `ausencia_colab` mantém o chamado vivo enquanto a ausência está aberta. A existência, entre os retirados, de algum chamado encerrado com ausência ainda aberta, sem documento e com candidata de `q_vivas` [nao verificado]. (`app/ponto/services/ausencia.py:986-1005`, `1014-1024`)

A guarda do detalhe em `views.py:233` suprime a ação de resposta do contraexemplo, embora o detalhe em si continue acessível ao titular e pelo drawer. (`app/chamados/views.py:233-240`, `389-400`, `app/templates/chamados/partials/_meus_arquivados.html:28-38`)

## 2. Superado e cancelado

Permanecem fora da janela quando possuem candidata com destino explícito em `q_vivas`. A base fazia o mesmo. Sem candidata, continuam fora.

`ENCERRADOS` contém apenas `resolvido` e `fechado`. `cancelado` e `superado` pertencem ao conjunto mais amplo `TERMINAIS`. A implementação respeita literalmente D2. (`app/chamados/catalogo/motor.py:24-32`, `app/chamados/services/janela_colab.py:78-84`, `x_1_diff.patch`)

## 3. Eleição e universo da correção

**Conferem para o predicado de correção, com dados e relógio estáveis.**

| Degrau | Verificação |
|---|---|
| Eleição da disputa | Mesmas funções `_carga_disputas_do_fio` e `disputas_do_chamado_em_lote`. `app/chamados/services/janela_colab.py:94-97`, `app/chamados/services/fio.py:308-309`, `348-349` |
| Prioridade | Aberta própria primeiro, depois disputa aberta da pergunta de maior PK pelo destino. `app/chamados/services/fio.py:161-182` |
| Universo | Inclui perguntas fora de `q_vivas` e perguntas sem destino ancoradas pelo container. `app/chamados/services/janela_colab.py:99-108`, `app/chamados/services/fio.py:330-347` |
| Predicado | Filtra as perguntas da disputa eleita e chama o mesmo método do cartão. `app/chamados/models.py:2700-2706`, `app/chamados/services/fio.py:255-257`, `601` |

Contraexemplo de divergência entre **ações do cartão e visibilidade** demonstrado no BLOQUEIA 1. Uma divergência exclusivamente entre os dois predicados de correção, mantendo o mesmo estado e instante, [nao verificado].

## 4. Relógio

**BLOQUEIA 2 — D4 está incompleta no caminho da correção.**

A primeira avaliação entrega `hoje` ao C6, inclusive aos degraus da janela viva e da materialização. (`app/chamados/services/janela_colab.py:89`, `app/chamados/juizes.py:1667-1687`, `1719-1720`)

Na segunda avaliação, `permite_correcao_no_cartao` chama `aguarda_o_colaborador`, que chama `fio_vivo` sem `hoje`. (`app/chamados/services/janela_colab.py:112`, `app/chamados/models.py:2704-2706`, `app/chamados/services/fio.py:226-237`)

Contraexemplo: chamado de outubro com uma resposta morta e outra pergunta sem resposta, carimbada por `VIA_CELULA_ABSOLVEU`, cuja célula perdeu o veredito e cuja jornada apresenta falta. Para `hoje=20/01/2027`, o fato de outubro está fora da janela viva. Em 20/12/2026, ainda pode estar dentro. A primeira passagem pode considerar ambas mortas e a segunda considerar a pergunta pendente, impedindo a correção. (`app/chamados/juizes.py:649-687`, `783-798`, `1666-1687`)

Para leitores sem `hoje` explícito, o resultado do C6 coincide enquanto o dia local permanece o mesmo. A travessia da meia-noite pode produzir diferença, pois a primeira passagem fixa o dia e a segunda volta ao relógio corrente. (`app/chamados/services/janela_colab.py:62`, `app/chamados/juizes.py:658-662`)

O teste B verifica a propagação em seu ramo, sem alcançar a avaliação da correção. (`app/chamados/tests/test_c1_janela_colab.py:139-149`)

## 5. Custo nas quatro portas

**BLOQUEIA 3 — A prova de D7(f) cobre somente os degraus baratos.**

Existe carga integral em lote do C6 empregada por outros leitores, incluindo calendário e tarefa do dia. A implementação nova utiliza o lote da tranca e deixa a falta e a materialização no caminho avulso. A carga integral tem contrato temporal próprio, que precisa ser respeitado na integração. (`app/chamados/services/carga_pergunta_viva.py:67-175`, `app/colaboradores/services/calendario.py:210-211`, `app/chamados/services/tarefa_do_dia.py:677-684`)

### Consultas do seletor

Contagem estática, considerando empresa já carregada e uma avaliação do queryset devolvido.

| Candidatas fora da janela | Consultas |
|---|---:|
| Zero | 2 |
| Uma em chamado não encerrado | 3 |
| Muitas em chamados não encerrados | 3 |
| Uma ou muitas encerradas | 3 + tranca + degraus avulsos + eventual carga da correção |

Fundamento em `app/chamados/services/janela_colab.py:62-114`. A empresa com FK fria pode acrescentar uma consulta. (`app/chamados/services/janela_colab.py:42`)

A tranca consulta uma vez por empresa e competência, com consultas adicionais por etapas da trilha humana. A correção acrescenta a carga das disputas, eventual eleição pelo destino, complementação de perguntas e outra tranca. (`app/chamados/juizes.py:1197-1218`, `1403-1409`, `1448-1502`, `app/chamados/services/janela_colab.py:94-112`)

### Degraus que escapam do lote

- Decisões, célula e destino chegam carregados. A comparação resposta/lâmpada trabalha sobre esses dados. (`app/chamados/services/janela_colab.py:72-75`, `app/chamados/models.py:5038`, `app/chamados/juizes.py:1510-1569`)
- Degrau da falta consulta ausência, vínculo e turnos por pergunta. (`app/chamados/juizes.py:1667-1673`, `app/escala/servico_jornada.py:349-365`, `401-405`)
- Degrau da materialização pode repetir a classificação da falta e consultar batida plantada, batida no slot, turno e trilha de retratação. (`app/chamados/juizes.py:789-793`, `806-831`, `883-891`, `294-305`)

Contraexemplo para D7(f): dois versus dez chamados encerrados, cada qual com pergunta sem resposta, célula sem veredito e dia dentro da janela viva. A consulta de ausências do degrau da falta cresce com a quantidade de perguntas, mesmo na mesma competência. (`app/chamados/juizes.py:1666-1674`, `app/escala/servico_jornada.py:349-351`)

### Custo nos leitores

| Porta | Avaliação e trabalho adicional |
|---|---|
| API v2 | Seletor avaliado pelo `sorted`, prefetch de followups e nova carga dos cartões. Já consulta separadamente o C6 pelo `consulta_do_app`. `app/api/views.py:989-1005` |
| Meu Atendimento | Prefetch de followups e autores. Reavalia o queryset derivado `_vivos` e executa consultas de crédito. `app/chamados/services/fio.py:462-473`, `649-657`, `app/chamados/services/raiox.py:71-77` |
| Detalhe | Paga a triagem de todas as candidatas do colaborador para testar `.exists()` de um único chamado. Se positivo, carrega seu cartão. `app/chamados/views.py:233-236` |
| Arquivados | Materializa os IDs do seletor, consulta `count()` e busca até 50 registros do complemento. `app/chamados/views_arquivar.py:207-220` |

A reavaliação do queryset no fio não executa novamente o corpo Python do seletor. Ela reutiliza a restrição de IDs já calculada. (`app/chamados/services/janela_colab.py:114`, `app/chamados/services/fio.py:649-653`)

O total de consultas de cada endpoint completo [nao verificado].

## 6. Auditor I6

Preserva o sentido, em uma leitura estável. O I6 já exigia simultaneamente pergunta viva e destino alcançável. Toda pergunta viva com destino explícito que passava pela base continua protegida pela exceção do C6. (`app/chamados/management/commands/auditar_invariantes_chamados.py:530-548`, `app/chamados/models.py:4243-4250`, `app/chamados/services/janela_colab.py:78-89`)

O I6 continua recusando a existência de porta quando o destino é nulo. Portanto, ele não certifica a ausência da regressão do BLOQUEIA 1. (`app/chamados/management/commands/auditar_invariantes_chamados.py:530-532`, `540-547`)

## 7. RED, mutantes e volta

O RED A tem o motivo correto por inspeção. Uma resposta de 19:02 diante da luz de 19:00 passa por `q_vivas`, morre pelo C6 e, na base, mantém o chamado indevidamente na lista. (`app/chamados/tests/test_c1_janela_colab.py:86-137`, `app/chamados/juizes.py:1562-1569`, `1631`, `app/chamados/models.py:4277-4280`, `x_1_diff.patch`)

| Mutante proposto em x_2 | Mordida esperada e compatível com x_4 |
|---|---|
| M1 — aceitar todas as candidatas | A exige exclusão. `test_c1_janela_colab.py:133` |
| M2 — ignorar pergunta viva | B exige inclusão. `test_c1_janela_colab.py:147` |
| M3 — retirar proteção do aberto | C exige inclusão. `test_c1_janela_colab.py:156` |
| M4 — nunca preservar correção | D exige inclusão. `test_c1_janela_colab.py:169` |
| M5 — sempre preservar correção | D verifica limite e eleição. `test_c1_janela_colab.py:172-176` |
| M6 — consultar C6 dentro da janela | E exige ausência de chamadas ao juiz. `test_c1_janela_colab.py:194` |
| M7 — retirar prefetch | F compara consultas. `test_c1_janela_colab.py:222-228` |
| M8 — omitir `hoje` na primeira passagem | B inspeciona o argumento. `test_c1_janela_colab.py:149` |
| M9 — eleger a disputa da primeira candidata | D introduz a aberta própria. `test_c1_janela_colab.py:175-176` |
| M10 — omitir perguntas adicionais | D introduz a pergunta validada fora de `q_vivas`. `test_c1_janela_colab.py:178-186` |
| M11 | Troca literal e asserção que falhou [nao verificado]. |

**FILA 1 — Certificação incompleta dos mutantes.** O placar informa os nomes dos testes que falharam. As asserções efetivamente atingidas, as trocas executadas e a identificação de M11 [nao verificado]. (`x_4_placar.txt:2-13`) [nao verificado]

A volta fornecida declara 21.084 testes verdes e Ruff zero para o hash informado. A execução independente e a correspondência Git da cópia [nao verificado]. (`x_5_volta.txt:1`) [nao verificado]

## 8. Impacto em produção

**FILA 2 — O alcance das duas medidas não fecha aritmeticamente.**

| Medida | Resultado |
|---|---:|
| Alcance original | 774 |
| Encerrados no alcance original | 558 |
| Não encerrados, protegidos por D2 | 216 |
| Máximo retirável desse mesmo conjunto, antes das correções | 558 |
| Retirados em x_8 | 613 |
| Diferença mínima a explicar | 55 |

(`x_3_brief.md:13-17`, `x_8_impacto.txt:1-2`)

Se as duas medidas descrevem o mesmo universo e instante, 613 é impossível pela regra anunciada. As correções disponíveis ainda reduziriam o máximo de 558. A identidade dos conjuntos, os estados individuais, as correções e a eventual diferença de fotografia [nao verificado].

**FILA 3 — Custo observado da frota.** Segundo x_8, a mediana passou de 12 para 30 ms, o p95 de 20 para 111 ms e o p95 de consultas de 2 para 20. Os máximos novos foram 312 ms e 27 consultas. (`x_8_impacto.txt:3-5`) [nao verificado]

A medida isolada comprova o custo reportado do seletor por colaborador. A aceitabilidade nas quatro rotas completas, sob concorrência e frequência reais, [nao verificado]. O BLOQUEIA 3 decorre da garantia de lote incompleta, independentemente de um teto de latência.

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza C6, `ENCERRADOS`, eleição e predicado de correção. `app/chamados/services/janela_colab.py:55-59`, `81-112` |
| Derivação paralela | A eleição é compartilhada. A triagem inicial deixa escapar a âncora pelo container, conforme BLOQUEIA 1. |
| Import circular | Imports adicionados dentro da função e import reverso do seletor dentro de `montar_chamados_fio`. `app/chamados/services/janela_colab.py:53-60`, `app/chamados/services/fio.py:460-462` |
| Selo sem mordida | F morde o prefetch, mas não os degraus caros do C6. BLOQUEIA 3. |
| Órfão | Perda da porta do container demonstrada no BLOQUEIA 1. |
| Dinheiro, exportada e corrupção de dados | Efeito concreto [nao verificado]. |

**FILA 4 — Texto excede o comportamento.** O docstring nomeia `api_disputa_perguntas` como consumidor do seletor. Essa API consulta `consulta_do_app`, com universo próprio. A imprecisão já existia na base. (`app/chamados/services/janela_colab.py:11-12`, `app/api/views.py:2454-2463`)

## 10. Volta j2

**A mudança de ordem preserva a mordida específica do teste F.** [nao verificado]

O sinal de nascimento do chamado fechado aciona a varredura que pode fechar disputas anteriores sem credor vivo. Criar todos os chamados antes das disputas evita essa interferência. (`app/chamados/signals.py:96-110`, `app/chamados/services/disputa_emissao.py:2390-2423`, `2453-2455`, `app/chamados/tests/test_c1_janela_colab.py:196-221`)

Os lotes continuam contendo dois e dez chamados, metade com correção disponível. O teste confirma no banco que as disputas corrigíveis permanecem abertas e verifica exatamente os IDs esperados. (`app/chamados/tests/test_c1_janela_colab.py:200-228`)

Retirar o prefetch continua fazendo `DecisaoPergunta.leitura` consultar decisões por pergunta. Assim, a ordem nova mantém o caso que detecta esse N+1. (`app/chamados/models.py:5038`, `app/chamados/services/janela_colab.py:75`)

A certificação específica do mutante após j2 [nao verificado]. O limite da prova permanece o descrito no BLOQUEIA 3.

Nenhum arquivo foi criado, editado ou apagado. A verificação utilizou somente a leitura da cópia e os anexos fornecidos.

_5667 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
