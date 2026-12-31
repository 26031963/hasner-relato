# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 19:00** · publicado em **31/12/2026 19:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 19:00 · sessao 1171975f38bb · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: achado | proximo: Code rodar as suítes e os mutantes | onde: app/ponto/services/intervalo_admin.py:157

Diff entregue na cópia, sem commit. [nao verificado]

### K-1 a K-9

- **K-1** — Montagem de col990 com as marcas 07:00, 13:20, 14:20 e 15:20. O teste exige 440 minutos trabalhados, pausa indenizada de 60 para zero, dois turnos para um, vizinho preservado e reversão da conta. `app/ponto/tests/test_intervalo_admin.py:33`, `:68`.
- **K-2** — Montagens `aberto`, `duas_longas` e noturna do item 4 incorporadas. A noturna usa escala 6x1, das 22:40 às 07:00, e exige 440 minutos trabalhados. Seu resultado na pista permanece [nao verificado]. `app/ponto/tests/test_intervalo_admin.py:149`, `:157`, `:167`.
- **K-3** — Trava e derrubada condicionadas à marca de intervalo. Flip humano recuperou a trava anterior. A releitura conserva a recusa quando surge uma confirmação sem a trava da empresa. `app/ponto/registro_batida.py:388`, `:413`, `:436`, `:506`, `:512`; `app/ponto/services/flip_batida.py:24`.
- **K-4** — As três antecipações de trava foram examinadas individualmente.
  - `acoes_chamado.py:389` permanece necessária nas chamadas diretas. Dispensa a aquisição repetida quando a empresa já está travada. A batida é lida depois da trava do colaborador, em `:404`.
  - `fio.py:1025` permanece somente para `estado_primeiro`, porque `reler_chamado_vivo` trava o colaborador em `acoes_chamado.py:65`. A leitura das batidas ocorre posteriormente, em `fio.py:1037`.
  - `regularizacao_ext.py:106` permanece porque os alvos são lidos depois das travas, em `:130` e `:135`. Condicionar essas antecipações à marca exigiria leitura adicional ou alteração da ordem existente.
- **K-5** — Dublês completados exclusivamente com `is_intervalo`. `app/ponto/tests/test_feriado_um_juiz.py:171`, `:234`; `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:48`; `app/ponto/tests/test_resolver_f1a.py:217`; `app/chamados/tests/test_fila_validar_lote.py:52`.
- **K-6** — Selo exige três botões na linha e os três dentro do painel. `app/core/tests/test_selo_espelho_sinais.py:114`.
- **K-7** — Leitura das ofertas tolera batidas sem o atributo e exige oferta exclusivamente na saída correta. `app/colaboradores/tests/test_intervalo_admin_calendario.py:23`; `app/ponto/services/intervalo_admin.py:142`.
- **K-8** — O defeito demonstrado pela montagem aberta estava na exigência de lavratura do oráculo. Corrigido pela conclusão efetiva do motor. `app/ponto/services/intervalo_admin.py:157`.
- **K-9** — `relavrar` utiliza `apos_lavra`. Ausência da conclusão ou falha técnica recusa o ato com a frase prevista. Retirada integralmente a passagem acrescentada de `lavras_completas`. `app/ponto/services/intervalo_admin.py:157`; `app/ponto/services/fechamento.py:2323`, `:2367`, `:2382`.

### Teto

Medido por `git diff --numstat 6a41a8ed76`.

| Peça | Adições | Teto |
|---|---:|---:|
| Produto | 368 | 370 |
| Testes | 290 | 290 | [nao verificado]

Análise sintática e `git diff --check` concluídos sem erros. Nenhuma linha Python acrescentada acima de 160 colunas. Suítes, RED e mutantes [nao verificado], conforme o rito solicitado.

### Doze defeitos para plantar

Os mutantes abaixo estão especificados para o Code executar. Todos permanecem [nao verificado] quanto ao resultado da execução.

| Nº | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `turnos = [t for t in antes if t.data_turno == dia]` → acrescentar logo depois `if len(turnos) != 1: return [], 'Exige turno único.'` em `app/ponto/services/intervalo_admin.py:83`. | `test_origem_par_repetir_desfazer`, `test_oferta_e_desfazer_mesma_saida_e_custo_do_mes`. |
| 2 | `Batida.objects.filter(pk__in=dados['pks']).update(is_intervalo=valor)` → usar `dados['pks'] if valor else dados['pks'][:1]` no filtro. `app/ponto/registro_batida.py:353`. | `test_origem_par_repetir_desfazer`. |
| 3 | `if vao < motor._intra_minima(dia, bruto) - TOLERANCIA_INTRA_MIN:` → retirar `- TOLERANCIA_INTRA_MIN`. `app/ponto/services/intervalo_admin.py:65`. | `test_limites_da_pausa_devida`. |
| 4 | `if vao > 120:` → `if vao > 121:`. `app/ponto/services/intervalo_admin.py:63`. | `test_limites_da_pausa_devida`. |
| 5 | `if paga:` e `if competencia_ja_paga(*chave):` → `if False:` nos respectivos pontos. `app/ponto/services/intervalo_admin.py:58`, `:214`. | `test_entregas_recusam_as_duas_acoes`, `test_entrega_entre_batida_e_passada`. |
| 6 | `if gravada.is_intervalo and _derrubar_intervalo(gravada, acao, ator or getattr(request, 'user', None)):` → `if False:`. `app/ponto/registro_batida.py:436`. | `test_alteracao_de_qualquer_ponta_e_foto`, inclusive a confirmação concorrente sem trava. |
| 7 | `if not lavradas:` → `if not lavradas or not linhas_do_periodo(colab, dia, dia, versao='oraculo').get(dia):`. `app/ponto/services/intervalo_admin.py:163`. | `test_termina_em_entrada_e_conserva_pendencia`. |
| 8 | `if len(pares) != 1 or [b.pk for b in pares[0]] != [b.pk for b in bs]:` → trocar `len(pares) != 1` por `not pares`. `app/ponto/services/intervalo_admin.py:187`. | `test_duas_duplas_e_marca_de_trabalhou`. |
| 9 | `if not lavradas:` → `if False:`. `app/ponto/services/intervalo_admin.py:163`. | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry`. |
| 10 | Retirar `not tem_acao(ator, 'regularizar_batida') or` de `app/ponto/services/intervalo_admin.py:169` e `or not tem_acao(request.user, 'regularizar_batida')` de `app/ponto/views.py:3532`. | `test_competencia_11_e_permissao`, `test_sem_permissao_sem_botao`. |
| 11 | Inserir `return` imediatamente após `relavrar(colab, dia)` e antes de `ch, _ = ChamadoColaborador.abrir(...)`. `app/ponto/services/intervalo_admin.py:223`. | `test_passada_celular_e_manual_entram_na_resolver`. |
| 12 | `if any(nova.colaborador_id == log.objeto_id and ini < nova.timestamp < fim for nova in novas):` → `if True:`. `app/ponto/services/intervalo_admin.py:239`. | `test_passada_sem_conflito_ate_duas_consultas`. |

**Pendente da sessão** — confirmar a montagem noturna, o verde dos testes antigos e novos e a morte dos doze mutantes [nao verificado]. [nao verificado]

## 31/12 18:55 · sessao 4615c9db314e · AEJ-GERADOR · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 31/12 18:54 · sessao 35e8c9713b03 · AEJ-GERADOR · leitura · origem=Code

RESUMO: a ideia fica de pé, mas o livro precisa nascer antes dos descartes da API e ter gravação durável | proximo: resolver NSR e contingência de gravação | onde: app/ponto/registro_batida.py:171-238

Os três anexos foram consultados pelo texto colado no pedido. Os arquivos correspondentes não estão presentes na cópia. Produção e execução dos testes [não verificado]. [nao verificado]

## 1. (4a) As duas portas de entrada

| Caso | Kernel e painel |
|---|---|
| Entrada na API | `/api/ponto/bater/` → `api_bater_ponto` → `registrar_batida`. `app/api/urls_core.py:14`, `app/api/urls.py:67`, `app/api/views_core.py:662`, `app/api/views.py:678`. |
| Mesmo tipo em segundos | Deduplicação de ±5 minutos sobre o horário efetivo. Retorna `ja_registrada` com o ID anterior. **Perde o novo toque.** `app/api/views_core.py:533-550`, `app/api/views.py:554-571`. |
| Tipo oposto colado | Janela de 60 segundos, ou 300 quando há marcos de turno, com exceção para marcação que casa com marco próprio. Retorna `ignorada_intervalo`, sucesso HTTP e ID anterior. **Perde o novo toque.** `app/ponto/registro_batida.py:54-77,124-157,221-228`, `app/api/views_core.py:678-692`, `app/api/views.py:694-706`. |
| Férias | Cadastro `situacao=ferias` retorna 403 antes de gravar. Férias reconhecidas pelas datas, com outra situação cadastral válida, geram anomalia e aviso. `app/api/views_core.py:411-413`, `app/api/views.py:432-434`, `app/chamados/detector_anomalias.py:113-119`. |
| Desligado | 403 antes de gravar, pelo estado cadastral. **Perde o toque.** `app/api/views_core.py:406-410`, `app/api/views.py:427-431`, `app/colaboradores/services/desligamento.py:29-42`. |
| Fora da área | Grava primeiro. Depois verifica geofence, registra alerta e pode notificar supervisão. `app/api/views_core.py:775-780`, `app/api/views.py:791-796`, `app/ponto/services/geofence.py:254-329`. |
| Hora errada | Aceita hora passada até 48h. Hora futura, antiga demais ou ilegível vira hora do servidor. Guarda a hora interpretável do aparelho e produz warning conforme tolerância de três minutos. `app/api/hora_do_aparelho.py:63-67,124-153,209-222`. |

- A porta também reaproveita batida do mesmo tipo em ±60s ou da mesma chave `(colaborador, timestamp)`, inclusive retratada. `app/ponto/registro_batida.py:189-204`.
- O teste exige zero linhas para férias, desligado e situação inválida nas duas APIs. `app/api/tests/test_l030_batida_pela_porta.py:65-77`.
- Existe ainda o POST web `/ponto/bater/`, que também alcança a porta central. O livro precisa cobri-lo. `app/ponto/urls.py:12`, `app/ponto/views.py:368-375`, `app/ponto/services/triagem_batida.py:721-742`.

## 2. (4b) NSR, concorrência e falha

A FAQ 41 exige sequência unitária por estabelecimento (CNPJ completo ou CPF), começando em 1 na primeira operação. O banco configurado é PostgreSQL com schemas por tenant. `Batida.sequencia` representa posição na jornada. `app/config/settings/saas.py:83-95`, `app/ponto/models.py:30,111`, `app/api/views_core.py:551-559`.

| Alternativa | Custo e consequência |
|---|---|
| Número na hora, trava por estabelecimento | Proposta de cursor dedicado, leitura sob trava, INSERT do registro e atualização do cursor/hash. Aproximadamente três operações SQL mais transação [não verificado]. Há fila curta inevitável pela cadeia. Existe precedente de trava transacional em `app/core/services/carga_semanal.py:35-40`. |
| Captura agora, numeração depois | Um INSERT estimado no caminho quente [não verificado]. Rotina exclusiva por estabelecimento numera em ordem durável e encadeia com recuperação idempotente. FAQ 41 e leiaute p. 5 não autorizam expressamente numeração posterior. [falta a portaria]. |
| Sequence PostgreSQL | Alocação barata, porém sujeita a lacunas por rollback e ordem concorrente de commits. Continua precisando serializar o hash anterior. Comportamento medido nesta cópia [não verificado]. | [nao verificado]

- **Teto vigente** de 26 consultas sem pergunta e 62 com três perguntas, com justificativa exigida para aumento. `app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,344-355`.
- Evitar trava na própria `Empresa`, que já participa das transações da folha. A trava fiscal deve terminar antes dos sinais e juízes da batida. `app/folha/export.py:662-683`, `app/ponto/signals.py:46,168,246`.
- Falha do livro precisa de isolamento transacional, alerta e captura alternativa durável. Sem esta última, perde-se exatamente o toque que o julgamento descarta. O precedente de fechamento posterior já protege a batida, mas é insuficiente para capturar recusas anteriores à gravação. `app/ponto/registro_batida.py:245-259`, `app/docs/LEIS.md:78`.
- Escolha proposta: numeração síncrona sob trava curta, condicionada à prova de desempenho e contingência. A solução legal para indisponibilidade total do armazenamento depende de [falta a portaria].

## 3. (4c) `offline_pendente` e mutabilidade

- Escritor atual de `offline_pendente` não localizado. As duas APIs gravam `app`; o endpoint offline antigo retorna 410. A escolha permanece no modelo. `app/api/views_core.py:663`, `app/api/views.py:679`, `app/ponto/views.py:432-441`, `app/ponto/models.py:21`.
- A tela lista pendentes não aprovadas. Aprovar muda origem para `app`. Rejeitar chama `apagar`, que executa DELETE físico e registra trilha. `app/ponto/views.py:447-498`, `app/ponto/registro_batida.py:431-455`.
- PWA mantém recusas definitivas no celular e retira da fila marcações confirmadas ou deduplicadas. `app/static/pwa.js:135-184`. Estoque atual de pendentes no servidor [não verificado].
- Antes de gravar, a API pode corrigir E/S pelo estado do turno ou pelos marcos retroativos, e substituir a hora do aparelho. `app/api/views_core.py:511-513,574-604`, `app/api/views.py:531-534,594-625`.
- Depois de gravar, a porta central permite alterar tipo, horário, origem, aprovação e retratação, além de apagar. Portanto `Batida` é mutável. `app/ponto/registro_batida.py:304-307,337-409,431-455`.

## 4. AFD campo a campo

Numeração dos campos conforme anexo `x_2_leiaute_afd.txt`, páginas 2–6. O gerador permanece registrado como ausente em `app/docs/BACKLOG.md:2938`.

| Registro | Campos e fontes |
|---|---|
| **1 — Cabeçalho** | 1=`000000000`; 2=`1`; 3=identificador CNPJ (`1`); 4=`Empresa.cnpj`; 5=CNO/CAEPF [não verificado]; 6=`Empresa.razao_social`. `app/colaboradores/models.py:41-43`. |
| 1, continuação | 7=INPI [não verificado]; 8–9=limites dos registros exportados; 10=hora de geração; 11=`004`; 12–13=tipo e identificador do desenvolvedor [não verificado]; 14=espaços para REP-P; 15=CRC. Anexo x_2, p. 2. |
| **2 — Empregador** | 1=NSR [não verificado]; 2=`2`; 3–4=hora da operação e CPF do responsável [não verificado]; 5–8=identificação, CNPJ/CPF, CNO/CAEPF e razão social como tipo 1; 9=local de prestação, candidato `Posto.endereco`, número, complemento, bairro, cidade e CEP; 10=CRC. `app/colaboradores/models.py:221-237`. |
| **5 — Empregado** | 1=NSR [não verificado]; 2=`5`; 3=`Colaborador.criado_em`/`atualizado_em` como candidatos; 4=I/A/E, histórico fiscal completo [não verificado]; 5=`Colaborador.cpf`; 6=`Colaborador.nome`; 7=identificação adicional de quatro posições [não verificado]; 8=CPF responsável [não verificado]; 9=CRC. `app/colaboradores/models.py:321-322,382-383`. |
| **6 — Eventos sensíveis** | 1=NSR; 2=`6`; 3=hora de gravação; 4=evento REP-P 02/07/08. Armazenamento fiscal de retorno de energia e disponibilidade [não verificado]. O diagnóstico existente consulta contagens. `app/tenants/management/commands/cron_healthcheck.py:6-28`. |
| **7 — Marcação** | 1=NSR [não verificado]; 2=`7`; 3=`Batida.timestamp`; 4=`Batida.colaborador.cpf`; 5=`Batida.criado_em`; 6=`Batida.canal` (APK→01, PWA→02); 7=bit online/offline [não verificado]; 8=SHA-256 encadeado [não verificado]. `app/ponto/models.py:27-30,50-84`, `app/colaboradores/models.py:321`. |
| **9 — Trailer** | 1=`999999999`; 2–7=contagens efetivamente exportadas dos tipos 2, 3, 4, 5, 6 e 7; 8=`9`. Anexo x_2, p. 5. Tipo 4 no REP-P: [falta a portaria]. |

**Lacunas que impedem gerar o AFD a partir das tabelas atuais:**

- Identidade histórica do empregador. A porta de cadastro registra trilhas específicas de configuração, sem histórico completo da identificação fiscal. `app/colaboradores/services/estrutura.py:64-106`.
- Identidade histórica do empregado. CPF, nome e empresa são mutáveis. `HistoricoVinculo` cobre vínculo; falta comprovação de todas as operações cadastrais fiscais e de CPF de todos os responsáveis. `app/colaboradores/views.py:1571-1575,1611-1616`, `app/colaboradores/models.py:557-586,678-684`.
- Hora e fuso. Configuração São Paulo com `USE_TZ=True`. Preservação do offset original [não verificado]. Segundos viram `00` na serialização AFD, mantendo a precisão original no livro. `app/config/settings/base.py:95-97`, anexo x_2, p. 1.
- `timestamp_dispositivo`, `timestamp_gap_ms` e `sincronizado_em` são anuláveis. O envio PWA não fornece indicador explícito de offline. Defasagem de relógio é insuficiente para determinar conectividade. `app/ponto/models.py:80-84`, `app/static/pwa.js:160-169`.
- CNO/CAEPF são opcionais, CEI não consta nesses campos. CPF de 12 posições admite zero à esquerda ou espaço à direita. FAQ 47 e 50.
- Formato obrigatório do anexo x_2: ISO-8859-1, CRLF, ordem NSR, CRC-16/KERMIT, SHA-256 do tipo 7 com hash predecessor, nome com INPI e empregador, literal final de 100 posições e assinatura `.p7s` CAdES destacada. FAQ 28, 35, 39 e 49.

## 5. (4f) Comprovante

- A PWA mostra confirmação, hora e mensagem do servidor. Diferencia registro, duplicata e toque ignorado. Offline mostra armazenamento local. PDF fiscal nessa confirmação [não verificado]. `app/templates/ponto/bater_ponto_v2.html:124-185,376-423`.
- Existem PWA e Android nativo. O código nativo mora fora deste repositório, portanto sua confirmação exata [não verificado]. `app/templates/core/gate_android.html:7-8`, `app/docs/BACKLOG.md:2680`.
- **É possível entregar pela arquitetura atual:** página PWA e item de menu dinâmico do Android 35+, com WebView autenticada e PDF por download. `app/api/painel_do_app.py:23-73`, `app/api/views.py:3022-3056`, `app/holerite/views.py:1254-1277,1396-1412`.
- Android 34 e iOS possuem caminho web alternativo para PDF. Botão nativo imediatamente após a batida e download nativo em versões antigas exigem verificar o cliente. `app/templates/holerite/ver.html:35-56,161-176`, `app/core/tests/test_app_35.py:45-53`. Distribuição e funcionamento real nos aparelhos [não verificado].
- FAQ 30, 40 e 44 exigem PAdES, acesso após cada marcação sem autorização prévia, extração de pelo menos 48 horas e certificado da desenvolvedora. Demais campos obrigatórios do comprovante [falta a portaria].

## 6. O livro e as leis da casa

- **L-025** permite preservar a apuração atual. A exibição crua do espelho precisa ser revista porque hoje lê marcações de `Batida`, inclusive retratadas, e perderia as novas marcações exclusivas do livro. `app/docs/LEIS.md:76`, `app/relatorios/pdf_espelho.py:260-273`.
- **L-030** exige preservar a batida de chão e documenta as barreiras atuais, ainda pendentes de decisão do DP. **L-007** exige escritor único e trilha. **L-002** exige leitores da mesma autoridade. **L-006** exige cadastro para o marco zero empresarial. `app/docs/LEIS.md:78,173,65,60,64`.
- Falta ao desenho identidade imutável do toque, distinguindo retransmissão de dois toques reais, além dos eventos cadastrais e sensíveis, identidade fiscal histórica, NSR, hash e contingência. A deduplicação temporal atual não distingue esses casos. `app/ponto/registro_batida.py:189-204`, `app/static/pwa.js:160-169`.

## 7. Fatias propostas, em ordem

| Fatia | Produto | Teste | [nao verificado]
|---|---|---|
| 1. Livro | Marco zero cadastrado, captura durável pelas portas de chão, eventos fiscais, NSR e hash. | Todos os descartes, retransmissão, dois processos concorrentes, rollback, retomada, isolamento entre estabelecimentos, teto e DIFF da folha. Precedentes `app/api/tests/test_l030_batida_pela_porta.py:65-77`, `app/ponto/tests/test_f4e_ordem_batida.py:176,332,399`. |
| 2. AFD | Exportação por estabelecimento e período, diretamente do livro, assinatura destacada. | Arquivo de referência byte a byte, CRC `2189` para `123456789`, cadeia entre períodos, contagens e validação da assinatura. Anexo x_2, pp. 1–6; FAQ 28, 35, 39 e 41. |
| 3. Comprovante | PDF assinado por marcação, acesso individual e extração das últimas 48h. | Titularidade, assinatura válida, fronteira das 48h, acesso após marcar, PWA e aparelho Android 35+. FAQ 30, 40 e 44; `app/core/tests/test_app_35.py:45-53`. |

**Dependência de ativação fiscal:** definir as regras de contingência, conferir a portaria compilada e obter o INPI. A arquitetura é viável, mas a conformidade integral permanece [falta a portaria].

## 31/12 18:54 · sessao 88c819d7596c · - · - · origem=Ronald (tmux)

- O turno permanece com dívida de unificação em `app/docs/BACKLOG.md:1951`, incluindo a sobra da grade. O programa da célula consta como pousado em `app/docs/BACKLOG.md:972`, mas há pendências de histórico e vínculo em `:2279`, `:2998` e `:3594`.
- A folha ainda instancia o v2 por `app/core/regua_cct.py:517` e `app/ponto/services/fechamento.py:988`. A versão `motor` alimenta a lavra que paga, enquanto `oraculo` é lavrado separadamente (`fechamento.py:1497-1554`).
- A inversão humana aceita motivo vazio (`app/ponto/views.py:3535`). A regularização externa altera tipo e hora e pode apagar registros (`app/chamados/services/regularizacao_ext.py:127-162`).
- Correções automáticas de tipo anteriores à gravação ficam somente em warnings (`app/api/views_core.py:573-604`). Uma hora informada até três minutos no futuro é substituída pela hora atual sem emissão de trilha (`app/api/hora_do_aparelho.py:62-67,148-153,209-210`).
- O modo de intervalo por duração entrega minutos sem horários de início e término (`app/ponto/juiz_batida.py:407-440`). A pré-assinalação fixa do motor é financeira e preserva as marcas (`app/ponto/motor_calculo_v2.py:2194-2255`).
- Tela do colaborador e PDF mostram horários e rótulo das retratadas, mas omitem o motivo estruturado (`app/templates/ponto/espelho.html:269-271`, `app/relatorios/pdf_espelho.py:599-600`). A ficha administrativa exibe esse motivo em tooltip (`app/templates/colaboradores/partials/_calendario_grade.html:144-146`).

## 31/12 18:54 · sessao cadd6ebb42e8 · - · - · origem=Ronald (tmux)

**AEJ, fontes e lacunas**

- **01** Empresa fornece razão social e CNPJ. Datas inicial/final e geração são parâmetros do arquivo, versão `002` vem do leiaute. CAEPF/CNO não verificados. `app/colaboradores/models.py:40–47`.
- **02** REP-P tipo 3, identificador interno do arquivo. Número do INPI obrigatório para marcação original, cadastro correspondente não verificado. `app/ponto/models.py:12–59`, leiaute 02 e pergunta 49.
- **03/06** CPF único, nome, empresa, admissão/demissão, `cod_esocial` de 30 caracteres. Vínculos históricos de escala por posto e vigência existem, mas histórico completo de matrículas por vínculo empregatício não foi provado. `app/colaboradores/models.py:317–327,550–587`, `app/escala/models.py:1127–1133`, `app/folha/models.py:248–278`.
- **04** `vinculo_do_dia` escolhe geradora vigente da célula, `marcos_do_dia` lê DNA e `pausas_do_dia` todas as pausas. Código local do horário deve identificar cada desenho contratual diário. `minutos_previstos_do_dia` calcula minutos cronológicos líquidos, com lacunas no modo duração e DNA nulo. A regra noturna existe para pares realizados, mas a duração contratual reduzida precisa de decisão explícita e reutilização dessa matemática. `app/escala/alimentacao.py:248–308`, `app/escala/models.py:1365–1473`, `app/escala/utils.py:2428–2519`, `app/ponto/calculador/regras.py:66–91`.
- **05** `Batida` armazena origem operacional, tipo, instante, justificativa, retratação, pergunta de origem e canal. O/I/P/X/T fiscais não estão materializados. E/S e numeração devem ler os pares e papéis já julgados, incluindo virada de data e sobras. `app/ponto/models.py:12–82`, `app/ponto/turnos.py:45,1191–1224,1993–2014,3170–3239`, `app/ponto/juiz_batida.py:225–340`. A pré-assinalação financeira cria janela apenas para pausa fixa, sem marca real nem ata alterada, e o modo duração não fornece relógio. `app/ponto/motor_calculo_v2.py:2194–2256`, `app/ponto/juiz_batida.py:136–187`.
- **07** Falta decidida sai da ausência aprovada que desconta, com cobertura por dia e minutos do dia pago. Furo geométrico tem campo separado. DSR atualmente contador semanal, sem data designada; folga compensatória e feriado em folga existem como tipos, sem prova de ligação compensatória a feriado específico. Banco de horas é saldo semanal acumulado no mês e linha de ajuste sem data, insuficiente para movimentos diários. `app/ponto/models.py:298–369,470–473,670–770`, `app/ponto/turnos.py:2733–2781,3056–3070`, `app/ponto/motor_calculo_v2.py:3031–3121,3910–3942`, `app/ponto/precedencia.py:453–505`.
- **08** Nome Hasner WK aparece no glossário. PDF já usa commit do deploy abreviado em oito caracteres, candidato a versão fiscal. Identidade, CNPJ e email fiscal do desenvolvedor não verificados. `app/templates/core/glossario.html:145`, `app/relatorios/utils_audit.py:11–19`, `app/relatorios/pdf_base.py:72–77`.
- **99** Contar registros efetivamente serializados, operação do leiaute. O gerador não existe conforme `app/docs/BACKLOG.md:2938`.

## 31/12 18:53 · sessao 0be5793e813e · - · - · origem=Ronald (tmux)

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 31/12 18:53 · sessao 758f4bdd8cbe · - · - · origem=Ronald (tmux)

AFD:

- Tipo 1: CNPJ e razão social de `Empresa.cnpj` e `Empresa.razao_social`, respectivamente. INPI, CNPJ do desenvolvedor e CNO/CAEPF [não verificado]. `app/colaboradores/models.py:41-43`.
- Tipo 2: cadastro atual disponível, mas sem histórico completo da identificação do empregador. A trilha existente cobre início da rescisão e corte da competência. `app/colaboradores/services/estrutura.py:64-106`.
- Tipo 5: CPF, nome, criação e última atualização disponíveis em `Colaborador`. Histórico de vínculo registra admissão e desligamento, mas não assegura todas as alterações cadastrais nem CPF do responsável. `app/colaboradores/models.py:321-327,382-383,550-586`; `app/colaboradores/views.py:1461-1470,1571-1575,1611-1616`.
- Tipo 6: eventos REP-P de energia e disponibilidade [não verificado]. Diagnóstico existente apenas consulta contagens e imprime resultado. `app/tenants/management/commands/cron_healthcheck.py:6-28`.
- Tipo 7: `Batida.timestamp`, `colaborador.cpf`, `criado_em`, `canal` fornecem candidatos aos campos. Canal APK corresponde a 01 e PWA a 02, ficando nulo no legado. NSR, hash encadeado e indicador inequívoco on-line/off-line [não verificado]. `app/ponto/models.py:27-30,50-84,111`.
- Tipo 9: constantes e contagens dos registros emitidos, conforme anexo x_2, p. 5.
- PostgreSQL com schemas no SaaS, `BigAutoField`, trava transacional advisory já usada por empresa. `app/config/settings/saas.py:83-94`; `app/config/settings/base.py:106`; `app/ponto/services/he_pendente_lavrado.py:268-283`.
- Fuso `America/Sao_Paulo`, `USE_TZ=True`. Guardar o offset original permanece requisito de desenho [não verificado]. `app/config/settings/base.py:95-97`.

## 31/12 18:53 · sessao d6315e7ac8f5 · - · - · origem=Ronald (tmux)

- L-030 (`app/docs/LEIS.md:78`) exige preservar a batida de chão, mas documenta as três barreiras restantes. L-007 (`:65`) exige escritor único e trilha. L-025 (`:76`) separa apuração e exibição crua. L-002 (`:60`) manda os arquivos lerem a autoridade existente.
- O teto atual é 26 consultas sem pergunta, 62 com três perguntas (`app/ponto/tests/test_selo_chokepoint_escrita.py:110-111`). A cobrança do teto e de sua justificativa está em `:344-355`.
- PostgreSQL com schemas de tenant (`app/config/settings/saas.py:83-95`) já comporta trava transacional por chave (`app/core/services/carga_semanal.py:35-40`). Proponho contador próprio por estabelecimento. A linha Empresa já disputa trava com entregas e revisões (`app/folha/export.py:662-683`).
- Numeração síncrona com lock curto custa três operações de dados estimadas, mais transação [não verificado]. Captura imutável seguida de rotina única custa um INSERT estimado, mas a legalidade do NSR posterior depende de `[falta a portaria]`. Sequence pode produzir lacunas e não resolve o hash anterior [não verificado].
- Provar concorrência, rollback, recuperação, preservação de toques descartados, isolamento entre estabelecimentos e teto de consultas. Há precedente de teste concorrente em `app/ponto/tests/test_f4e_ordem_batida.py:176,332,399`.
- Falha do livro exige isolamento da batida, alerta e recuperação durável. O precedente post-commit existente (`app/ponto/services/fechamento.py:2425-2438`) é insuficiente sozinho para capturar toques descartados antes da gravação.

## 31/12 18:52 · sessao 75dda50e6763 · - · - · origem=Ronald (tmux)

- PWA e aplicativo nativo são clientes distintos. A PWA usa `/api/ponto/bater/`, mostra confirmação, mensagem da API e horário, ou informa armazenamento local para sincronização posterior. O aplicativo nativo possui código em outro repositório, portanto sua mensagem exata pós-batida é [não verificado]. `app/templates/ponto/bater_ponto_v2.html:157-185,376-423`, `app/docs/BACKLOG.md:2680`.
- Android 35+ recebe menu e última batida do servidor, permitindo acrescentar uma página de comprovantes com visualização e extração das últimas 48 horas, sem recompilar pela arquitetura vigente. `app/api/painel_do_app.py:1-6,23-26,42-73`, `app/api/views_core.py:373`, `app/api/views.py:394`.
- Já existe passagem autenticada para WebView e entrega PDF por `attachment`. Android 35+ recebe botão PDF, enquanto Android 34 e iOS usam visualizador PDF.js e link temporário para download em navegador. `app/api/views.py:3022-3056`, `app/holerite/views.py:1254-1277,1396-1412`, `app/templates/holerite/ver.html:35-56,161-176,206-250`.
- Alterações na confirmação nativa imediatamente após bater exigem verificar o código do aplicativo. Distribuição, download efetivo nos aparelhos e aceitação do novo menu [não verificado]. Teste servidor existente em `app/core/tests/test_app_35.py:45-53`.
- Comprovante PAdES disponível após cada marcação e extração de pelo menos 48 horas, conforme anexo fornecido `x_3_perguntas_oficiais.txt`, perguntas 30 e 40.

## 31/12 18:40 · sessao f3397939fd27 · SMOKE-CONTAS-SETORES-INTERMITENTE · construtor · origem=Code

RESUMO: achado | proximo: Code validar RED e 12 rodadas | onde: app/core/tests/test_smoke_contas_setores.py:179

**S-1 — Pontos identificados**

Todos em `app/core/tests/test_smoke_contas_setores.py`:

- `gravando` — converter (`:219`), vincular e buscar (`:224–228`), desfazer (`:230`), criar (`:232`) e arrastar (`:243–245`).
- `continua` — `gravar` (`:255`), chamadas de gravação e busca (`:257–266`), redefinir (`:270–274`), reabrir gaveta (`:279`) e exigir (`:286`).

**S-2.** A espera central verifica `listaParada` por padrão (`:177–186`), inclusive na entrada de `gravar` (`:255`).

**S-3.** Preservada a troca de gaveta antes da liberação da resposta atrasada (`:288–295`).

**S-4.** Console, conferências e prazo preservados (`:178–180`, `:325–335`).

**Teto verificado:** 6 inserções, 5 remoções, um arquivo de teste, zero linhas de produto. [nao verificado]

**Mutante RED:** restaurar `if (f()) return` (`:179`) e retirar a espera inicial de `gravar` (`:255`). O aborto deve voltar a ser detectado pela conferência do console (`:325`). [nao verificado]

`git diff --check` e análise sintática Python passaram. As 12 rodadas aguardam certificação. [nao verificado]

## 31/12 18:28 · sessao 769210a6b45d · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: sessão conferir mutantes e suíte, depois opus final | onde: app/templates/core/_drawer_generico.html:15

**Os dois casos fecharam na leitura estática.**

- **A — Ausência lenta → GPS:** o GPS incrementa o contador e a resposta atrasada perde autorização para trocar o conteúdo. `app/static/js/geo-colab-map.js:35`, `app/templates/core/_drawer_generico.html:28-36`.
- **GPS → ausência:** a abertura comum substitui o conteúdo e assume o contador. O callback antigo do mapa conserva um risco preexistente de erro nos botões. `app/static/js/geo-colab-map.js:52-78`, `app/templates/core/_drawer_generico.html:14-36`.
- **Ausência → fechar → GPS:** o fechamento aposenta a resposta pendente e o GPS substitui o conteúdo. `app/templates/core/_drawer_generico.html:96-101`, `app/static/js/geo-colab-map.js:35-49`.
- **B — Folha → ficha → ausência:** conserva o link externo como origem. Esc, X e fundo convergem no fechamento que devolve o foco. `app/templates/folha/_retrato_lista.html:60-62`, `app/templates/core/_drawer_generico.html:3-7,16,41,96-115`.
- **Conversa → ausência:** o link navega para a lista pelo registro e a abertura automática foca a linha correspondente. `app/templates/chamados/detalhe_local.html:214`, `app/chamados/views.py:1763`, `app/templates/ponto/ausencias.html:191-206`.

**Outras gavetas**

- Ficha, conversa, Vincular, Folha e Raio-X conservam o contador comum. O retorno adicional de foco exige um painel de ausência. `app/templates/core/_drawer_generico.html:14-18,103-108`.
- As duas cascas que carregam GPS incluem a declaração de `numeroAberturaDrawer`. `app/templates/base.html:88,406`, `app/templates/base_app.html:80,154`.

**Teto refeito pelo x_1**

- Produto **57/57** = CSS 20 + GPS 1 + drawer 16 + lista 3 + painel 43 − 26 realocações literais. `app/static/css/hasner-ponto.css:407-426`, `app/static/js/geo-colab-map.js:35`, `app/templates/core/_drawer_generico.html:15-108`, `app/templates/ponto/ausencias.html:119-206`, `app/templates/ponto/partials/painel_ausencia.html:23-321`.
- Teste **144/144** = 141 + 3 inserções. `app/ponto/tests/test_smoke_gaveta_ausencia.py:141`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:223-229`.

**Proibido**

- No diff fornecido, nenhuma alteração em conta, gravação de ponto, folha, célula, exportação, login, migration, hook, wrapper, CLAUDE.md ou B3. `x_1_peca.patch` e `x_4_aval.txt:12`. Conferência independente contra o commit-base, sem `.git` [nao verificado]. [nao verificado]
- Teste existente reforçado e asserções anteriores preservadas na volta. `app/ponto/tests/test_drawer_ausencia_no_molde.py:223-229`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:41-98`.
- A volta corresponde aos dois casos autorizados. Opus final e APROVA-DIFF continuam pendentes [nao verificado].

**Fila 4**

1. Tab real e foco após POST. `app/ponto/tests/test_smoke_gaveta_ausencia.py:78,98`.
2. Caminho natural pela Gestão da Folha no aplicativo. `app/templates/folha/_gestao_lista.html:36`.
3. Callback preexistente dos arquivados. `app/templates/chamados/partials/_meus_arquivados.html:59-62`.
4. Provar GPS → ausência com carregamento pendente e fechamento pela Folha usando X e fundo com cliques reais. `app/static/js/geo-colab-map.js:52-78`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:42-73`.

Resultados da pista e comportamento em produção [nao verificado].

## 31/12 18:23 · sessao f2b4a6fd9097 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão conferir RED, mutantes e suíte | onde: app/templates/core/_drawer_generico.html:15

**Diff entregue na cópia, sem commit.** [nao verificado]

- **V-1** — GPS aposenta especificamente a abertura da ausência. Endereços com e sem `somente_decisao=1` e `app=1` conferidos estaticamente. `app/ponto/urls.py:77`, `app/templates/core/_drawer_generico.html:15`, `app/static/js/geo-colab-map.js:35`.
- **V-2** — A moldura conserva a origem externa do foco durante a abertura pela ficha. `app/templates/core/_drawer_generico.html:16,41,106`.
- **V-3** — GET real retido até a abertura do GPS, com conferência posterior de título, conteúdo e moldura. `app/ponto/tests/test_smoke_gaveta_ausencia.py:55`.
- **V-4** — Esc pela Folha exige retorno do foco ao link original. `app/ponto/tests/test_smoke_gaveta_ausencia.py:42`.
- **V-5** — Conferências anteriores preservadas no diff. `app/ponto/tests/test_smoke_gaveta_ausencia.py:74`.

**Teto conferido por `git diff --numstat HEAD`**

| | Acréscimo líquido | Total | Teto |
|---|---:|---:|---:|
| Produto | 4 − 2 = 2 | 57 | 57 |
| Teste | 25 − 1 = 24 | 144 | 144 | [nao verificado]

**Quatro defeitos para plantar**

1. **A — perder a identificação da ausência.** Em `app/templates/core/_drawer_generico.html:15`, trocar `window.aberturaDrawerDeAusencia = /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');` por `window.aberturaDrawerDeAusencia = false;`. RED esperado em `GPS após resposta atrasada`, teste linha 71.
2. **A — suprimir a aposentadoria.** Em `app/static/js/geo-colab-map.js:35`, excluir `if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;`. Mesmo RED esperado, teste linha 71.
3. **B — sobrescrever a origem externa.** Em `app/templates/core/_drawer_generico.html:16`, retirar `if (!document.activeElement.closest('#drawer-geral'))`. RED esperado em `fechamento e foco Folha`, teste linha 50.
4. **B — perder a origem conservada.** Em `app/templates/core/_drawer_generico.html:41`, trocar `painelAusencia.origemFoco = document.getElementById('drawer-geral').origemFoco;` por `painelAusencia.origemFoco = document.activeElement;`. Mesmo RED esperado, teste linha 50.

**Conferência:** `git diff --check` passou. RED, mutantes, navegador e suíte aguardam execução pela sessão [nao verificado]. Node indisponível para validação sintática do JavaScript [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 18:19 · sessao be38cc898e27 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir a volta unica da gaveta | onde: x_1_aval.txt:4 [nao verificado]

**(1) Segue.** Os tetos 57/144, os dois casos e a saída (b), inclusive na leitura final, estão expressamente autorizados. A gaveta já consome sua volta extra do (4). `x_1_aval.txt:4`

- Obs. 1. A cura nomeada toca arquivos compartilhados. Interpreto a autorização específica como válida para esses dois casos. `x_3_laco_da_gaveta.md:21-31`
- Obs. 2. Continua obrigatório o clique do Ronald nas duas cascas antes do pouso. Para dispensá-lo, falta palavra expressa dele. `app/docs/LEIS.md:101`

**(2) Segue.** A classificação temporária está dentro do corte. `x_1_aval.txt:5,11`
- Obs. 3. Na dúvida, executar o passo a passo no navegador.

**(3) Segue.** O destino é o BACKLOG da mesma obra. `x_1_aval.txt:6`
- Obs. 4. Se já houver volta aberta pelo (2), incluir o achado nela. Registrar a triagem como descartada e sem bloqueio para o LACO. `x_1_aval.txt:6`

**(4) Segue.** A volta adicional de 20/30 está autorizada uma vez por peça. `x_1_aval.txt:7,11`
- Obs. 5. Nas duas saídas, avisar o que ficou de fora e passar a vaga à peça seguinte. `x_1_aval.txt:7`

**(5) Segue.** Preservadas as decisões reservadas ao Ronald e as portas vigentes do B3. `CLAUDE.md:193-196`, `.claude/skills/paradas-e-avais/SKILL.md:20-36`

**(6) Segue.** Prazo até 03/01 às 21h, sem incorporação permanente. `x_1_aval.txt:9`
- Obs. 6. O aviso de 04/01 deve discriminar voltas, paradas, fila, defeitos posteriores e turnos no intervalo definido, pela conta das acordadas de 30/12. `x_1_aval.txt:9`

**Rito:** compatível com os portões vigentes. `app/docs/LEIS.md:133-135`
- Obs. 7. Incluir o RED primeiro e a volta intermediária antes do verificador. `CLAUDE.md:19-20,150-154`
- Obs. 8. Base `5b049ff69a`, estado do c68, classificação dos dois testes dos Uniformes e conteúdo da opção (b) da Central [nao verificado].

## 31/12 18:16 · sessao 550649f1a018 · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: encerrar pela opção (b) do aval | onde: app/inteligencia/metricas.py:47

**BLOQUEIOS**

1. **Período antigo pode ser sobrescrito.** Em 02/02, grave a janela 03/01–01/02 com duas contas. Em 03/02, o expurgo elimina a tentativa de 03/01. Recalcule com início em 04/01 e o mesmo fim. A guarda aceita, mas a gravação substitui o snapshot anterior pelo resultado de uma conta, pois `data_ini` não integra a chave do snapshot. app/core/credenciais.py:96–102, app/inteligencia/calculadores.py:362, app/inteligencia/metricas.py:47–56.

2. **Corrida na virada do dia.** Um cálculo passa pela guarda antes da meia-noite. Outra execução expurga as tentativas depois da meia-noite, antes de o primeiro cálculo executar seu SELECT. O primeiro prossegue e publica o número incompleto. Falta sincronização entre guarda, leitura e gravação. app/inteligencia/calculadores.py:362–369, app/core/credenciais.py:100–102, app/inteligencia/metricas.py:42–56.

**DEMAIS CONFERÊNCIAS**

- Período antigo com datas originais é recusado, inclusive fechado. O comando informa a falha e continua as outras métricas. app/inteligencia/management/commands/calcular_metricas.py:45–64.
- O dia exatamente no corte é aceito. Cálculo e expurgo empregam meia-noite local, com fuso configurado em São Paulo. app/core/credenciais.py:96–102, app/inteligencia/calculadores.py:362–367, app/config/settings/base.py:95.
- Busca cumprida para contas ativas e inativas. O ramo acrescentado alcança somente login e troca de senha pelo dono. A FK simples evita multiplicação de linhas. app/core/views.py:725–736, app/core/models.py:359, app/core/tests/test_medida_login.py:70–75.
- A auditoria abrange o schema inteiro, incluindo suas empresas. Isolamento efetivo entre schemas [nao verificado]. app/core/views.py:709–736, app/config/settings/saas.py:34–50.
- Aplicativo cumprido. A asserção exige simultaneamente 401, conta, empresa e resultado `errada`. Sem medição na porta, o `get()` falha. app/core/tests/test_medida_login.py:135.

**PROIBIDOS DO AVAL**

- Recusar entrada: resultado original da autenticação preservado. Falha da medida contida pelo bloco transacional e `engolir`. app/core/signals.py:133–136, app/core/credenciais.py:72–92.
- Guardar senha ou nome digitado: descrição por PK, identificador desconhecido por HMAC, senha ausente da tabela. app/core/views.py:74, app/core/credenciais.py:67–92,587–590.
- Mexer no limite: cálculo apenas simula a espera. app/inteligencia/calculadores.py:374–393.
- Prazo: coleta encerra à meia-noite de 04/02/2027. app/core/credenciais.py:64,76–77.

**TETO E PROVAS**

- 190 linhas de produto e 265 de teste, somadas pelo anexo x_1. Comparação direta contra 88f321421b [nao verificado], pois a cópia não contém Git.
- Placar registra os 17 mutantes anteriores com falha e os novos mutantes também com falha. x_6_placar.txt:38–60 (anexo).

**FILA NOVA**

- Timeout de 300 ms, conforme aval. app/core/credenciais.py:79.
- Conferir os marcadores `certo=NAO` do placar, apesar das falhas registradas nos testes correspondentes. x_6_placar.txt:41,56–59 (anexo). [nao verificado]

## 31/12 18:14 · sessao 2d936ca6e76b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: opção (b), encaminhar a linha à peça 3 | onde: app/chamados/tests/test_contract_filtros_painel.py:29

1. O botão plantado anterior agora é capturado. Ainda escapa `<BUTTON hx-get="?" hx-include="#busca">Filtrar</BUTTON>`, pois a expressão exige início de tag minúsculo. A expressão original capturava esse atributo (`x_1_peca.patch`, versão anterior do teste:37; teste atual:29). [nao verificado]
2. Os quatro disparadores estão confirmados no cenário ensaiado. Nenhum quinto nesse cenário. `app/chamados/tests/test_contract_filtros_painel.py:41`, `x_6_placar.txt:2`.
3. Prova correta, vermelha com o botão plantado e verde após a cura. `x_6_placar.txt:1-2`. [nao verificado]
4. O patch substitui exclusivamente uma linha de teste, preservando a contagem declarada de 188/74. Comparação independente dos totais [nao verificado]. `x_2_so_a_volta.patch:9-10`. [nao verificado]

O aval autoriza seguir pela opção (b). `x_4_aval.txt:6`.

## 31/12 18:11 · sessao fbef231f85f0 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code | onde: app/ponto/registro_batida.py:374

- **J-1:** `@transaction.atomic` incondicional aplicado. [nao verificado]
- **J-2:** Uma linha em branco retirada da própria função. Retornos preservados. `app/ponto/registro_batida.py:374–395`.
- **J-3:** Varredor executado com rc 0, `VIOLACAO=0`, 99 de 99 travas cobertas. `bin/atomicidade_da_porta.py:97`.

**RED:** `VIOLACAO=1` confirmado antes da alteração. Mutante consiste em retirar o decorador da linha 374.

**Teto conferido** por `git diff --numstat 6a41a8ed76`.

- Produto: **370/370**
- Testes: **290/290** [nao verificado]

Diff restrito a `app/ponto/registro_batida.py:374`, com uma inclusão e uma remoção. Entregue sem commit.

## 31/12 18:05 · sessao 51efd1fcc72b · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: dois bloqueios | proximo: pedir | onde: app/templates/core/_drawer_generico.html:34

**1. Mesma classe**

- A — **Sim.** Antes, “Resposta atrasada sobre GPS”. Agora, “Continua sem aposentar o GET anterior”. `x_2:5`, `x_1:5`.
- B — **Sim.** Antes, “Teclado incompleto”. Agora, “foco permanece no painel recolhido”. Mesma classe de foco, agora no fechamento. `x_2:7`, `x_1:7`.

**2. Produção**

- A — O código de produção já permite sobrescrever o mapa. A peça acrescenta a troca do título, a moldura da ausência **e o roubo do foco**. Ocorrência real em produção [nao verificado]. `x_5`, `app/templates/core/_drawer_generico.html:34-41`.
- B — Em produção, o link destruído deixa o foco no documento, normalmente no `body`. A peça passa a deixar o foco dentro da gaveta recolhida. Comportamento observado em navegador de produção [nao verificado]. `app/templates/core/_drawer_generico.html:25,39-41,95-107`.

**3. Classificação**

- A — Regressão e descumprimento do item (2) do aval. O defeito antigo de concorrência foi agravado. `x_3:7`, `CLAUDE.md:166-174`.
- B — Regressão introduzida pela gestão nova do foco. O fechamento por teclado fica incompleto. `x_3:6,20`, `CLAUDE.md:166-171`.
- O aval permite proteger o GPS da abertura atrasada da ausência, pois cita expressamente esse caso. A aposentadoria indiscriminada de outras gavetas ampliaria o escopo. `x_3:7,19`, `app/docs/LEIS.md:62`.

**4. Cura**

A — Aposentar especificamente a abertura da ausência. Duas linhas adicionais de produto, nos respectivos lugares.

- Após `_drawer_generico.html:14` — `window.aberturaDrawerDeAusencia = /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');`
- Após `geo-colab-map.js:34` — `if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;`

Prova proposta de A (+19 linhas de teste) com o GET real, entrega atrasada, abertura direta do GPS e conferência da moldura após a resposta. `app/ponto/tests/test_smoke_gaveta_ausencia.py:49-58`. Execução [nao verificado].

B — Guardar a origem externa da primeira abertura, conservando-a quando a ficha chama a ausência. Duas substituições de linhas já acrescentadas.

- `_drawer_generico.html:15` — `if (!document.activeElement.closest('#drawer-geral')) document.getElementById('drawer-geral').origemFoco = document.activeElement;`
- `_drawer_generico.html:40` — `painelAusencia.origemFoco = document.getElementById('drawer-geral').origemFoco;`

Produto +0. Teste +5 para focar a origem, abrir a ficha, focar Decidir ausência, fechar com Esc e conferir o retorno à origem. `app/ponto/tests/test_smoke_gaveta_ausencia.py:41-45`.

**5. Decisão**

- **A — (iii) Pedir +2 linhas de produto e +19 de teste.** `x_3:17`. [nao verificado]
- **B — (iii) Pedir +0 de produto e +5 de teste.** `x_3:17`. [nao verificado]
- Um único pedido ao dono, para **57 linhas de produto, 144 de teste e uma volta comum**. O aval atual está esgotado e manda devolver o excesso ao dono. `x_3:17`, `x_4:18-26`. [nao verificado]

DECIDIDO PELA LEI seção 7b, PRINCÍPIO e ENTRADA-DE-OBRA (5), combinado com o teto literal do aval. `CLAUDE.md:166-174,277-281`, `x_3:17`.

PERGUNTAS DE LEI: 0

## 31/12 18:04 · sessao 5f2eff690b43 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir mutantes | onde: app/ponto/tests/test_intervalo_admin.py:67

**INTERVALO-PELO-ADMIN construído na cópia.** Entrega sem commit, pendente de certificação. [nao verificado]

### Teto

| | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 370 | 370 |
| Testes | 290 | 290 | [nao verificado]

Contagem por `git diff --numstat HEAD`, somados os arquivos novos. Há também 13 linhas removidas do produto. Verificação estática de sintaxe Python, comprimento das linhas adicionadas e `git diff --check` concluída.

### Decisões I-1 a I-18

| Decisão | Implementação |
|---|---|
| I-1 | Escrita conjunta e repetição idempotente. `app/ponto/registro_batida.py:342`, `app/ponto/services/intervalo_admin.py:175` |
| I-2 | Proveniência e confirmação vigente pela auditoria. `app/ponto/services/intervalo_admin.py:35` |
| I-3 | Auditoria estrita dentro da transação. `app/ponto/registro_batida.py:354` |
| I-4 | Permissão, motivo e ordem das travas. `app/ponto/services/intervalo_admin.py:147`, `:165` |
| I-5 | Guardas de pausa paga, duração, competência e pagamento. `app/ponto/services/intervalo_admin.py:55`, `:62`, `:80`, `:170` |
| I-6 | Recusa de múltiplas duplas com encaminhamento ao DP. `app/ponto/services/intervalo_admin.py:137`, `:184` |
| I-7 | Ensaio pelo histórico do juiz e comparação dos dias vizinhos. `app/ponto/services/intervalo_admin.py:70`, `:75`, `:111` |
| I-8 | Sinais após gravação conjunta e exigência de lavra completa. `app/ponto/registro_batida.py:353`, `app/ponto/services/intervalo_admin.py:157`, `app/ponto/services/fechamento.py:2368` |
| I-9 | Desfazer pela mesma porta e pelas mesmas guardas. `app/ponto/services/intervalo_admin.py:165` |
| I-10 | Invalidação centralizada nas alterações e exclusões. `app/ponto/registro_batida.py:374`, `:437`, `:513` |
| I-11 | Conferência independente do outbox, com transação por par e recuperação de falhas. `app/ponto/services/intervalo_admin.py:197`, `:229`, `app/chamados/management/commands/consumir_eventos_celula.py:33` |
| I-12 | Pauta DP idempotente em competência paga. `app/ponto/services/intervalo_admin.py:211` |
| I-13 | Chamado de esclarecimento do dia pela porta existente. `app/ponto/services/intervalo_admin.py:221` |
| I-14 | Oferta em lote, confirmação e desfazer no partial compartilhado. `app/colaboradores/services/calendario.py:870`, `:1099`, `app/templates/colaboradores/partials/_calendario_grade.html:142` |
| I-15 | Aviso à Resolver pelo POST. `app/ponto/views.py:3538` |
| I-16 | Motor e juiz do turno preservados. `git diff --numstat HEAD` |
| I-17 | Transações incondicionais e importação local do modelo de chamados conforme A16. `app/ponto/services/intervalo_admin.py:196`, `app/core/tests/test_contract_direcao_a16.py:123` |
| I-18 | Casos escritos nos três arquivos de testes. Execução e mordida dos mutantes [nao verificado]. | [nao verificado]

### Módulo escolhido para I-13

`disputa_supervisao_manual`, cujo catálogo prevê **Esclarecimento de um dia**, de supervisão. Sem pergunta viva, o verbo é `decidir`. Sua premissa de fechamento automático exige a subcategoria `orfao_14h`, distinta da usada nesta obra.

`app/chamados/catalogo/modulos.py:146`, `app/chamados/catalogo/natureza.py:44`, `app/chamados/catalogo/premissa.py:51`.

O módulo `par_relampago` acusa vãos de até dez minutos. O cluster pode ser encerrado pelo próprio cartório quando perde sua assinatura. `app/ponto/management/commands/detectar_par_relampago.py:11`, `app/ponto/services/cluster_espurio.py:55`.

### Doze mutantes para o Code plantar

Os testes indicados são os destinados a morrer com cada mutante. Resultado efetivo [nao verificado]. [nao verificado]

| Defeito | Trecho literal → troca | Teste | [nao verificado]
|---|---|---|
| 1. Gravar uma ponta | `pk__in=dados['pks']` → `pk=dados['pks'][0]` | `test_origem_par_repetir_desfazer`, `test_noturno_dia_da_entrada_e_vizinho` |
| 2. Eliminar idempotência | `if bool(log) != desfazer:` → `if False:` | `test_origem_par_repetir_desfazer` |
| 3. Desconsiderar as guardas de duração | Corpo de `validar_duracao` → `return ''` | `test_limites_da_pausa_devida` |
| 4. Aceitar competência 11 | `< (2026, 12)` → `< (2026, 11)` | `test_competencia_11_e_permissao` |
| 5. Ignorar pagamento | `if paga:` e `if competencia_ja_paga(*chave):` → `if False:` | `test_entregas_recusam_as_duas_acoes`, `test_entrega_entre_batida_e_passada` |
| 6. Omitir invalidação | `if _derrubar_intervalo(gravada, acao, ator or getattr(request, 'user', None)):` → `if False:` | `test_alteracao_de_qualquer_ponta_e_foto` |
| 7. Recusar jornada aberta | Guarda de abertura do ensaio → `or turnos[-1].aberto` | `test_termina_em_entrada_e_conserva_pendencia` |
| 8. Aceitar dupla ambígua | `if len(pares) != 1 or ...` → `if not pares or ...` | `test_duas_duplas_e_marca_de_trabalhou` |
| 9. Suprimir trilha | Apagar chamada `evento(acao, MODELO, colab.pk, ...)` | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry` |
| 10. Aceitar lavra incompleta | `if (colab.empresa_id, colab.pk, *competencia_do_fato(colab, dia)) not in completas:` → `if False:` | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry` |
| 11. Retirar conferência periódica | `conferir()` no consumidor → `pass` | `test_passada_celular_e_manual_entram_na_resolver` |
| 12. Descartar alimentação em lote | Em `vigentes`, `if trilhas is None:` → `if True:` e acrescentar `list(qs)` antes da consulta final | `test_passada_sem_conflito_ate_duas_consultas`, `test_oferta_e_desfazer_mesma_saida_e_custo_do_mes` |

Sítios dos mutantes: `app/ponto/registro_batida.py:353`, `:354`, `:438`, `app/ponto/services/intervalo_admin.py:35`, `:55`, `:62`, `:111`, `:160`, `:175`, `:184`, `:211`, `app/chamados/management/commands/consumir_eventos_celula.py:34`.

### Pendências para certificação

- Resultado integrado do caso col990, variante noturna, dinheiro, vizinhos, pendências, REDs e mutantes [nao verificado].
- Custos SQL efetivos do calendário, consumidor e batida de chão [nao verificado].
- Acrescentei a trava de entrega também nos caminhos existentes de inversão, recusa de geofence e regularização externa. Há custo adicional de trava por lote de regularização externa, inclusive quando o lote só insere batidas. A conformidade desse custo com I-11 precisa ser conferida. `app/ponto/services/flip_batida.py:24`, `app/chamados/services/acoes_chamado.py:389`, `app/chamados/services/fio.py:1026`, `app/chamados/services/regularizacao_ext.py:106`.

O teto de adições está integralmente ocupado.

**PERGUNTAS DE LEI: 0**

## 31/12 17:59 · sessao fae02d9c10cc · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED | onde: app/chamados/tests/test_contract_filtros_painel.py:29

```python
        disparos = [t for t in re.findall(r'<[a-z][^<]*>', self._html()) if 'hx-include=' in t or (re.search(r'hx-(get|post)=', t) and re.search(rf'hx-target="#lista-chamados"|hx-\w+="{reverse("chamados:painel_gestao")}[?"]', t))]
```

- Diff: uma linha substituída, conforme o teto (`:29`).
- Contagem exigida: quatro disparadores (`:41`).
- Prova isolada: botão plantado detectado, com sete filtros faltantes (`:29-35`).
- Mutante: remover `'hx-include=' in t or` faz o quinto botão escapar (`:29`).

Teste com página renderizada [nao verificado]. [nao verificado]

## 31/12 17:59 · sessao def2acd5e27c · UNIFORMES · leitura · origem=Code

RESUMO: duas lacunas de teste guardado, com provas executadas verdes | proximo: seguir | onde: CLAUDE.md:166-174 [nao verificado]

**1. MESMA CLASSE? SIM.**

- Anterior: “Prova dos 60 pedidos perdida” e “Prova de compatibilidade retirada”. (x_2_leitura_anterior.md:5-6)
- Nova: “A prova dos 60 pedidos continua ausente” e “A prova do endereço legado continua ausente”. (x_1_leitura_nova.md:5-6)

**2. Os itens (2) e (6) estão cumpridos e provados? SIM.**

- Item (2): abertos sem paginação no servidor e fora do paginador do navegador. A suíte conserva a conferência de 502 pedidos, ordem, agrupamento e consultas constantes. (views_uniformes.py:101-108; lista.html:17; hasner-table.js:360-365; test_uniformes.py:254-286) [nao verificado]
- Item (6): o endereço legado é adaptado, e o contexto segue pelas pílulas e gavetas. A suíte conserva a conferência do Referer, formulário, filtros e Separar. (respostas.py:32-48; views_uniformes.py:33-36,77-90; lista.html:5-11,23-26; test_uniformes.py:353-369; test_smoke_uniformes_pessoa.py:36-46) [nao verificado]
- Os 21 testes antigos passaram sobre o produto de hoje. O placar atual registra 251 testes verdes e três mutantes detectados. (x_4_prova_executada.txt:1-11; x_5_placar_de_hoje.txt:1-4) [nao verificado]
- Ficam sem teste guardado a visibilidade dos 60 pedidos, a travessia da posição 50, a soma dos rowspan, a autoria nesse cenário e a propagação específica de `next=/` pelas pílulas e gaveta. (x_1_leitura_nova.md:5-6) [nao verificado]

**3. Risco hoje?** Nenhum erro demonstrado por essas ausências. Uma alteração futura poderia voltar a cortar blocos ou perder a origem legada sem ser detectada. (hasner-table.js:287-304; respostas.py:38-48; x_4_prova_executada.txt:1-11). Ocorrência em produção [nao verificado].

**4. DECISÃO (i).** Sobe como está, com os dois testes na fila `UNIFORMES-P2-FILA`. (app/docs/BACKLOG.md:3593; CLAUDE.md:166-174)

O impacto informado é de quatro colaboradores, zero minutos e nenhuma competência, com abertura expressamente autorizada pelo dono. (x_3_aval.txt:3)

Teto respeitado segundo os anexos, 54/70 e 120/120. (x_1_leitura_nova.md:14). Fotos, preservação dos nove pedidos reais e demais portões do comboio [nao verificado].

**DECIDIDO PELA LEI 7b, PRINCIPIO**, CLAUDE.md:162-178. Os dois achados seguem para a fila, satisfeitos os demais portões de pouso. [nao verificado]

PERGUNTAS DE LEI: 0

_2672 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
