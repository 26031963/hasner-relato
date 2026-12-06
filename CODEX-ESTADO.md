# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 21:46** · publicado em **05/12/2026 21:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 21:46 · sessao 62fc914b3c30 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: verde 0 | proximo: abrir construtor no leitor gravado e nos testes | onde: app/docs/BACKLOG.md:1220
leis lidas: LEI-AKITA 1/2/4 (CLAUDE.md:11), LEI-SO-QUANDO-NOVA (CLAUDE.md:180), L-011/L-020/L-073/L-085/L-087/L-092/L-110/L-111/L-123 (app/docs/LEIS.md:69,71,100,117,119,125,136,137,144), ORFAS #6 (app/ponto/turnos.py:1987), cortes de dia, par, vínculo e QUATRO-PRAZOS (app/docs/CORTES.md:62,63,434,435,436), RAIAS 1 (.claude/skills/raias-e-pouso/SKILL.md:36).

**1. Citações do anexo, antiga → atual**

- `app/ponto/turnos.py:66→73, :230→237, :731→714, :768→751, :1086→1071, :1177→1162` — mesmo sentido nas referências de teto e turno longo. `:1434→1440` — envelope de 26 h passou à constante em `app/ponto/turnos.py:390`, com o mesmo valor.
- `app/ponto/turnos.py:1868→1874` — mudou o sentido da carga. O leitor delega ao histórico apurável e recorta os turnos julgados por `data_turno`. O `pad` agora integra a carga e a apresentação em `app/ponto/turnos.py:3019,3026,3056,3080`.
- `app/ponto/turnos.py:2013→1971, :2019→1977, :2023→1981, :2024→1982, :2029→1987, :2032→1990, :2037→1995, :2040→1998, :2043→2001, :2071→2029, :2132→2090, :2135→2093` — mesmo sentido para expiração e motivações do dia.
- `app/ponto/turnos.py:2252→2219, :2315→2282` — mesma janela de três dias e mesma delegação ao juiz, com mudanças no pareador que pode produzir os candidatos (`app/ponto/turnos.py:1292,1315,1810`). `:2941→2908` — ganhou `*, batidas=None` para filtrar lote em memória. A consulta mantém pendentes de DP, exclui retratadas e usa limites inclusivos (`app/ponto/turnos.py:2911,2930,2935`).
- `app/ponto/nucleo.py:47→47–51` — passou a aceitar os turnos já julgados pelo signal e a recortá-los por dia. `:55→59` — mesma gravação do fim previsto, calculado pela escala da `data_turno` (`app/ponto/nucleo.py:31,37,40`, `app/ponto/signals.py:27,30`).
- Mesmas linhas e sentido em `app/ponto/selecao_periodo.py:144,145,164,173,209,251,256,269,270,278,281,284,287,288,290` e `app/core/views.py:206,827,831,1167,1184,1212`. O JSON `em_turno` segue no leitor gravado. O JavaScript `app/templates/core/dashboard2.html:171→179` segue usando `feed_html` (`app/templates/core/dashboard2.html:181`).
- Mesmas linhas e sentido nos alertas e na ausência: `app/config/crons.py:362`, `app/ponto/management/commands/processar_alertas_turno.py:100,109,118`, `app/ponto/management/commands/processar_alertas_avancados.py:71,72`, `app/ponto/management/commands/detectar_ausencias.py:313`.
- Outras referências de código deslocadas, com o mesmo sentido no trecho citado: `app/ponto/motor_calculo_v2.py:2291→2344, :2387→2440, :3243→3331`, `app/ponto/calculador/alimentacao.py:290→307`, `app/core/juizes.py:1471→1474`, `app/escala/alimentacao.py:273→281, :289→297`.
- Na trilha documental, `app/docs/BACKLOG.md:1216→1220`, `app/docs/CORTES.md:433→434, :434→435` e `CLAUDE.md:122→123, :157→154, :183→180–183`. A espera antiga foi de `app/docs/RELATO.md:451→1385` e foi cumprida pelo merge `0747ffc92` (`app/docs/RELATO.md:66`). ORFAS-FOLHA-E-ALARME também consta como pousada (`app/docs/RELATO.md:1232,19663`).

**2. Cópia e autoridade**

- A cópia existe. Entre registros gravados abertos com entrada, o leitor mantém o mais recente que passa pelos dois limites: entrada real + jornada + margem e, quando presente, fim gravado + margem. A jornada vem da escala ativa, com reserva de 24 h (`app/ponto/selecao_periodo.py:256,269–292`).
- `expiracao_da_aberta(turno, tipo_escala=None, margem_horas=4)` manteve assinatura, prazo e fonte desde o anexo, inclusive após o merge da DIA. Lê o template vivo em `janela_turno_de(tipo_escala, turno.data_turno)`, sem `ec`. Devolve `None` sem escala ou fim. A borda é inclusiva. O fim congelado via `ec` entra no juízo de encerramento do dia (`app/ponto/turnos.py:1981–2001,2029–2035,2088–2096`, `app/ponto/selecao_periodo.py:151`).

**3. Matriz (e), gravado → autoridade para a mesma candidata**

- A matriz temporal se confirmou em memória com as funções da cópia e dublês de ORM. Às 20:00 e 21:00, conta → conta. Às 21:00:01, fora → fora. No noturno 19–07, às 11:00 D+1 conta → conta e às 11:00:01 sai em ambos (`app/ponto/selecao_periodo.py:164–169,288–290`, `app/ponto/turnos.py:1982,1998–2001`, `app/chamados/tests/test_orfas_pelo_evento.py:412`).
- Vence só pela entrada às 20:30, fora → conta até 21:00. Vence só pelo fim gravado às 20:30, fora → conta. Vence só pelo juiz às 21:30, com fim gravado às 18:00 ou nulo, conta → fora (`app/ponto/selecao_periodo.py:287–291`, `app/ponto/turnos.py:1982,1998–2001`).
- Sem escala ou fim, no exemplo de 29 h, fora → viva enquanto candidata, com `expira=None`. Sem célula, com vínculo vigente e fim, vale o prazo normal (`app/ponto/selecao_periodo.py:269,287–291`, `app/ponto/turnos.py:1982,1995–2000`, `app/escala/alimentacao.py:297`).
- O RED estrutural segue devido. O selo de propriedade morde a troca de margem. Os regex atuais cobrem última batida e `hi`/`hf`. O BACKLOG pede guarda AST para a cópia inline, inclusive se ela produzir o mesmo valor (`app/chamados/tests/test_orfas_pelo_evento.py:428`, `app/core/juizes.py:1474–1480`, `app/docs/BACKLOG.md:1220`). Impacto em produção [nao verificado].

**4. Interseção com obras em voo**

- Pelo `git worktree list`, diff desde a base comum e status dos quatro caminhos, a interseção viva é `app/ponto/turnos.py`: RAZÃO-DA-SOBRA `…-183024` na carga histórica e UI-RESCISÃO `…-210800` no turno ao vivo e na carga. [RAZÃO](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/turnos.py:3010) · [UI-RESCISÃO](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:2282) · `app/docs/RELATO.md:223,225`.
- Zero interseção nos outros três caminhos: `app/ponto/selecao_periodo.py:256`, `app/ponto/tests/test_colabs_em_turno_stored.py:46`, `app/ponto/tests/test_contract_juiz_turno.py:37`. E4B, O66, INVENTÁRIO, CRON, CUSTO tf2 e a recomposição da SMOKE deram zero nos quatro (`app/docs/RELATO.md:64,139,219,221,222,226,237`). DIA e E4C do anexo já pousaram (`app/docs/RELATO.md:66,1571`).
- A abertura em paralelo cabe no leitor e nos selos. Escrita em `turnos.py` depende da raia pelo critério de arquivo em comum (`app/docs/BACKLOG.md:1220`, `.claude/skills/raias-e-pouso/SKILL.md:36`).

**5. Perguntas de lei — 0**

- A LEI-AKITA manda o leitor consultar a autoridade. ORFAS #6 responde prazo, borda e ausência de fim. O corte do vínculo responde quem vale na `data_turno`. Alimentar o juiz a partir das candidatas gravadas e escrever a guarda são decisões técnicas (`CLAUDE.md:11–21`, `app/ponto/turnos.py:1981–2001`, `app/docs/CORTES.md:434`, `.claude/skills/paradas-e-avais/SKILL.md:35`).
- L-020 não responde porque rege o DNA da célula. L-073 não responde porque prescreve instante ou fato encerrado, sem fixar a margem. L-085/L-087 e o corte do cálculo por par não respondem porque regem dia, papel e geometria da batida. O corte de dia encerrado rege o veredito composto (`app/docs/LEIS.md:71,100,117,119`, `app/docs/CORTES.md:62,63`, `app/ponto/turnos.py:2088–2096`).
- QUATRO-PRAZOS não responde porque rege idade desde a entrada e lembretes. L-092 não responde porque rege competência exportada. L-110 dá o gabarito pela regra. L-011/L-111/L-123 regem registro, retirada de duplicação e padrão. Padrão da cura: fonte única, com zero juízes novos (`app/docs/CORTES.md:435,436`, `app/docs/LEIS.md:69,125,136,137,144`, `app/docs/GLOSSARIO.md:11`, `app/docs/BACKLOG.md:1220`).

## 05/12 21:45 · sessao 183f456bc080 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

A cura da classe A ficou no cartório. Após a demissão, sem batida apurável posterior e com a competência elegível pela K9, o dia sem protestos lavra `concorde` pela porta existente. [cartorio.py:1358](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1358) · [cartorio.py:1940](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1940)

Na sonda em memória, o HEAD lavrou `furo` e o O66 contou **1**. Com a cura, lavrou `concorde` e o O66 contou **0**. Os três controles conservaram o resultado do HEAD. O mutante que troca `data > demissao_sem_batidas` por `False` restaurou `furo` e O66 **1**, além de `cobrado` no caso com fio vivo. [r.md:11](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:11) · [r.md:23](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:23)

O teste de integração e o recorte `chamados ponto escala colaboradores` pararam no import de `django.core`. O RED-CERTO ORM e o placar de produção seguem [nao verificado]. O relatório traz os comandos para o Code, as quatro chamadas de produção a `classificar_dia` e os leitores da lavra. [r.md:29](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:29) · [r.md:44](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:44) [nao verificado]

Diff e [msg_c74.txt](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/msg_c74.txt:1) ficaram na cópia, com o índice vazio e o HEAD em `2779507b4`. [nao verificado]

## 05/12 21:41 · sessao 558b6c2008d6 · RAZAO-DA-SOBRA · construtor · origem=Code

**c37 verde no caso dirigido.** Fixei `turno_aberto_de` em `None` no teste existente. O código mostrou a direção inversa à frase do brief. Com a sobra vinculada, o calendário recebe `em_aberto=False`. Com o mapa vazio, recebe `True`. [Teste](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:543) · [Regra do veto](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/juiz_dia_aberto.py:19) [nao verificado]

**RED local, rc 1.** Troquei em memória `sobras_por_data=sobras_por_data` por `sobras_por_data={}` na chamada ao resumo do espelho. O teste falhou com `(0, 0, 0, True) != (0, 0, 0, False)` e a mensagem “escritor, tela, PDF e calendário devem vetar a mesma entrada”. Retirei o mutante e rodei o caso novamente com sucesso. O arquivo de produção ficou intacto. [Ponto da mutação](/home/ronald/wt-codex-razao-da-sobra-183024/app/colaboradores/services/calendario.py:699) · [Evidência local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:6) [nao verificado]

O módulo executou 33 testes, com 31 aprovados e dois erros de importação de `django.template` também reproduzidos na base. Suite inteira e certificações do Code e do opus [nao verificado]. [Resultado local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:7) [nao verificado]

Entreguei [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:1) e [msg_c37.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c37.txt:1) fora do índice, sem commit. [nao verificado]

## 05/12 21:36 · sessao a9c16c7c8c60 · RAZAO-DA-SOBRA · construtor · origem=Code

Reapliquei a c36 nos dois conflitos. O censo ficou em **89 e 72 asserções**, com a asserção do OS6 incluída. O calendário voltou a publicar a razão da sobra por PK e a ler os dias em aberto e os recortes de HE pelo espelho. A validação do OS6 usa o mesmo `agora` do calendário. [Censo](/home/ronald/wt-codex-razao-da-sobra-183024/app/chamados/tests/test_e4c_f5_duble_conforme.py:18) · [Calendário](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:9)

Nas provas locais, falharam por asserção os mutantes que restauram as contagens 87 e 66, retiram a véspera da carga, descartam os recortes de HE, trocam o PK pelo minuto, passam sobras vazias ao espelho ou fixam `validada_em=None`. O teste existente do veto deixou sobreviver o mutante das sobras vazias. A prova dirigida detectou a regressão ao retirar do dublê a jornada em curso. [RED e mutantes](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:15) [nao verificado]

O recorte OS6 terminou com 84 testes e 4 pulados. O recorte ampliado teve 3 erros de importação por falta de Django. Suite inteira e certificação final [nao verificado]. [Resultado local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:22) [nao verificado]

O índice está vazio. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:1) · [msg_c36.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c36.txt:1)

## 05/12 21:32 · sessao 2994b9a4e0c7 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 1 | proximo: selar a célula 147016 como RED do cartório com o O66 como testemunha | onde: app/ponto/services/cartorio.py:1506  
leis lidas: LEI-AKITA 1 e 2 (`CLAUDE.md:11–16`), O66-CURA-0512-1945 (`app/docs/PROMPTS.md:3550`), GRADE-E-O66-LEI-0512-2045 item 2 (`app/docs/PROMPTS.md:3551`), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (`app/docs/PROMPTS.md:2219`, `app/docs/PROMPTS.md:2222`).

### 1. Quem lavra e onde nasce o `furo`

**O cartório lavra, via `cartorio`.** O comando `processar_cartorio --apply` é uma entrada configurada. O julgamento por evento converge em `julgar_colab` pela entrada `julgar_celula`. O gatilho, o instante e o código de protesto da lavra efetiva da 147016 são **[nao verificado]** no recorte fornecido. `app/config/crons.py:616` · `app/ponto/management/commands/processar_cartorio.py:36–51` · `app/ponto/management/commands/processar_cartorio.py:59–65` · `app/ponto/signals.py:97–105` · `app/ponto/services/cartorio.py:2116–2119` · `app/ponto/services/cartorio.py:1912` · `c72_r.md:1`

1. `julgar_colab` chama `_julgar_colab_corpo`, que monta a grade prevista e entrega o dia, as batidas casadas ou órfãs e os insumos de cadastro a `classificar_dia`. A grade pode aceitar uma geradora cuja vigência cobre a data. No classificador, `data_demissao` só restringe o insumo de cadastro do ramo em que a consulta já retornou **sem vínculo**. Quando a geradora ainda cobre o dia, o cartório pode julgá-lo com previsto de trabalho, embora o leitor devolva `fora_vinculo`. `app/ponto/services/cartorio.py:1017` · `app/ponto/services/cartorio.py:1172–1178` · `app/ponto/services/cartorio.py:1201–1210` · `app/ponto/services/cartorio.py:1454–1461` · `app/ponto/services/cartorio.py:1506–1517` · `app/escala/utils.py:1353–1362` · `app/escala/alimentacao.py:283–298` · `app/ponto/supra_juiz.py:194–214` · `app/escala/services/leitor_celula.py:385–393`
2. `classificar_dia` abre o ramo de furo quando o dia é de cobrança, tem previsto, está encerrado e está sem batida, cobertura integral ou fio vivo. Pode devolver `FURO_SEM_COBRANCA` ou `FURO_COM_COBRANCA_MORTA`, conforme o histórico de chamados. Para `cobrado`, o próprio cartório escolhe `_vd='cobrado'` quando saem zero protestos e sobra fio vivo de chamado que ainda protesta. As duas decisões ocorrem antes da consulta a `esta_desligado`, que hoje barra a **emissão**. `app/ponto/supra_juiz.py:317–329` · `app/ponto/supra_juiz.py:373–385` · `app/ponto/services/cartorio.py:1419–1424` · `app/ponto/services/cartorio.py:1497–1502` · `app/ponto/services/cartorio.py:1521–1546` · `app/ponto/services/cartorio.py:1803–1804`
3. `_julgar_colab_corpo` chama `CelulaDia.lavrar_veredito`, que delega à porta P13. A porta usa o veredito explícito ou deriva `furo` dos códigos pelo mapa do modelo. Ela atribui o valor e devolve os campos para `carimbar` persistir no mesmo save. `app/ponto/services/cartorio.py:1906–1917` · `app/escala/models.py:1832–1841` · `app/ponto/portas/celula.py:1024–1038` · `app/escala/models.py:1622–1643` · `app/ponto/portas/celula.py:1122–1123` · `app/ponto/portas/celula.py:1144–1152` · `app/ponto/services/cartorio.py:1934–1935` · `app/ponto/portas/celula.py:1253–1255` · `app/ponto/portas/celula.py:1011–1019`

### 2. Onde é a cura

A cura é **no julgamento que alimenta a lavra**, em `_julgar_colab_corpo` na chamada a `classificar_dia`, antes do ramo sem batida e da escolha de `cobrado`. O cartório deve aplicar a lei já decidida com `esta_desligado`, a data da demissão e o fato do dia, e lavrar pela P13. O O66 é a testemunha: seleciona `furo` e `cobrado` gravados na janela e, na linha 105, conta os que ficaram sem rota. Para as 22 células A, a tarefa já devolve `fora_vinculo` com `instancias=[]`. `CLAUDE.md:11–16` · `app/docs/PROMPTS.md:3550–3551` · `app/colaboradores/services/desligamento.py:25–39` · `app/ponto/services/cartorio.py:1506–1554` · `app/chamados/services/furo_sem_canal.py:41` · `app/chamados/services/furo_sem_canal.py:82–110` · `app/chamados/services/tarefa_do_dia.py:224–229` · `c72_r.md:35–37`

Para o RED começar com uma célula já lavrada, a entrada precisa efetivamente rejulgá-la. O cartório pula impressão igual por padrão. O aval restringe a cura às competências cujo gravado pode ser tocado. `app/ponto/services/cartorio.py:1433–1450` · `app/docs/PROMPTS.md:3550`

### 3. Quem mais lê

| Superfície | Leitura no código |
|---|---|
| Tela do espelho e calendário | Leem `status_dia` e `status_rotulo`, campos lavrados junto do veredito. `furo` e `cobrado` podem produzir `irregular`. A exibição concreta da 147016 é **[nao verificado]**. `app/ponto/views.py:203` · `app/ponto/services/espelho.py:168–175` · `app/colaboradores/services/calendario.py:755–761` · `app/ponto/status_dia.py:68` · `app/ponto/status_dia.py:147–160` · `app/ponto/status_dia.py:286–290` |
| PDF do espelho | Imprime `palavra_dia`, saída de `dia_decidido.do_dia`. A leitura da grade pela célula entrega `fora_vinculo` para A e só transporta `cel.veredito` no ramo dentro do vínculo. O conteúdo de um PDF da 147016 é **[nao verificado]**. `app/relatorios/pdf_espelho.py:322–326` · `app/relatorios/pdf_espelho.py:615–616` · `app/ponto/services/espelho.py:308–325` · `app/escala/services/leitor_celula.py:389–424` |
| TXT mensal e informativo da rescisão | O TXT usa `classificar_export`, cuja retenção lê `VEREDITOS_ACUSAM`. Para A, a rescisão sai antes desse crivo, a retenção por célula retorna vazia para desligados e o informativo do DP corta a janela na demissão. `app/folha/export.py:54–60` · `app/folha/export.py:819–833` · `app/folha/export.py:974–979` · `app/folha/export.py:1086–1091` · `app/folha/export.py:1328–1351` · `app/folha/export.py:1383–1392` · `app/folha/export.py:1426–1430` |
| Chamado e pergunta | `pergunta_viva` e `q_vivas` consomem `VEREDITOS_ACUSAM`, que inclui `furo` e `cobrado`. O reconciliador lê o veredito ao testar se a célula absolve o chamado. A resposta tardia também o lê antes de tentar reabrir. O vigia de fio lê células apontadas por chamados vivos. Quais desses caminhos alcançaram a 147016 é **[nao verificado]**. `app/escala/models.py:1780–1781` · `app/chamados/juizes.py:1617–1621` · `app/chamados/models.py:4045–4051` · `app/chamados/reconciliador.py:1161–1174` · `app/chamados/services/resposta_tardia.py:37–48` · `app/chamados/services/vigia_fio.py:319–325` · `app/chamados/services/vigia_fio.py:363–365` |

Outros leitores diretos de `furo` são o vigia de furos sem cobrança, o de furos vetados e a lista de afastados, cujos filtros excluem A. O rejulgamento da régua também seleciona `furo` no intervalo do vínculo. A seleção efetiva da 147016 por essa última porta é **[nao verificado]**. `app/ponto/services/furos_sem_cobranca.py:59–63` · `app/ponto/services/furos_vetados.py:64–66` · `app/escala/services/cadastro_realidade.py:669–685` · `app/escala/regua_defesa.py:680–696`

### 4. Arquivos do caminho no HEAD para cotejo com E4B

- `app/escala/models.py:1832`
- `app/chamados/juizes.py:501` · `app/chamados/juizes.py:1675`
- `app/ponto/management/commands/processar_cartorio.py:65`
- `app/ponto/management/commands/detectar_ausencias.py:571`

### 5. RED pela regra

**147016, col970, dia posterior à demissão, zero batidas depois da demissão.** Pela porta existente do cartório, o resultado esperado é **`concorde`**, o veredito já previsto para zero protestos e sem cobrança exigível. `fora_vinculo` é a razão do leitor. O RED exige que a célula saia de `alvo`: **O66 da 147016 = 0**, contra a contribuição atual de **1**. Aplicado à classe A inteira, o esperado é **22 → 0**. Os **75** pares B/C são o saldo aritmético do recorte se só A sair. O alvo global do aval é **O66 = 0** nas empresas 2, 3 e 4, competências 11 e 12. `c72_r.md:1` · `c72_r.md:10–16` · `c72_r.md:35–37` · `app/docs/PROMPTS.md:3550–3551` · `app/escala/models.py:1635–1642` · `app/escala/services/leitor_celula.py:389–393` · `app/chamados/services/furo_sem_canal.py:41` · `app/chamados/services/furo_sem_canal.py:82–110`

## 05/12 21:31 · sessao a3efbb1b789b · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte chamados core escala ponto na imagem de teste | onde: app/manage.py:11  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), JUIZ-FECHADA (`bin/codex_pergunta.sh:293`), E4B-CONTRATO-UNICO-0512-1930 (`app/docs/PROMPTS.md:3549`), O168/FIO-DUP (`app/docs/JUIZES.md:118`), estampa como chave de memo (`app/docs/PROMPTS.md:3062`) e varredura como vigia (`.claude/skills/crons-e-tabuleiro/SKILL.md:14`).

A c25 está na cópia. A mensagem para a porta `--encadeia` contém `OBRA` e `LEI-AKITA`, com `padrao=Single Writer Principle`. [msg_c25.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/msg_c25.txt:8) · `bin/codex_pergunta.sh:618`.

| Grupo da triagem | Cura e teste | [nao verificado]
|---|---|
| UTC e Ruff | O vigia usa o alias do Django para `.now()`, mantém `datetime.timezone.utc` no carimbo e vincula o colaborador no callback. Carimbo e Ruff **[nao verificado]**. `app/chamados/management/commands/reconciliar_chamados.py:48`, `:90`, `:131`, `app/chamados/tests/test_selo_universo_reconciliador.py:86`, `app/core/tests/test_contract_esmeril.py:22`. |
| Contrato CSF e dublês | Os dois testes usam `motivo_dia_encerrado`. O teste de restauração passou em memória. O teste da segunda passada isola a conversa e exige as duas datas em ordem. Os testes Django ficam **[nao verificado]**. `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:124`, `app/chamados/tests/test_o261e_f1_codex_v5.py:165`. |
| Cerca e C8/C9 | O fantasma retido chega ao resolver cercado. C8/C9 voltam a `transicionar_com_pauta` com o ato `reconciliar`. Os testes da cerca e `PRESERVA_fio_dup` ficam **[nao verificado]**. `app/ponto/management/commands/reconciliar_fantasmas.py:284`, `:292`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:408`, `app/ponto/services/cartorio.py:1748`, `:1765`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:463`. |
| 36424, col246, célula 136215 | A fixture serializa a entrada relida. Sob a cerca S128, a lavra aprovada pelo CSF permite baixar a pergunta ancorada sem resposta antes do fecho. O teste em memória passou. A classe ORM exige baixa, trilha única e reprocessamento e fica **[nao verificado]**. `app/ponto/tests/test_o_outbox_celula.py:856`, `:935`, `app/chamados/reconciliador.py:607`, `:651`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1186`. |
| Estampa, C12 e D2 | O seletor do memo está em `chamados/juizes.py`. O selo da estampa passou por AST. Os 55 mutantes de sítio C12 falharam no subteste correspondente, os seis de runtime falharam por valor e os dois D2 atingiram as asserções previstas. `app/chamados/juizes.py:1255`, `app/chamados/tests/test_estampa_nao_decide.py:121`, `app/chamados/tests/e4b_c12_verificar.py:236`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:458`. |
| Diagrama e mapa | Os dois arquivos foram regenerados e conferidos pelo gerador em modo isolado. Como `django.core` está indisponível, o MAPA reutilizou o censo de URLs da cópia. O comando Django e o selo completo ficam **[nao verificado]**. `app/docs/ARQUITETURA.mmd:191`, `app/docs/MAPA.md:185`, `:241`, `app/core/management/commands/gerar_diagrama.py:911`, `app/core/tests/test_selo_diagrama_do_codigo.py:42`, `app/manage.py:11`. |

**RED-CERTO local.** Os dois testes novos passaram na cópia e falharam por valor com os corpos da base e com os respectivos mutantes em memória. `app/ponto/tests/test_e4b_c5_sem_banco.py:1186`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20`.

- **Baixa S128.** O mutante pula `_fechar_pela_lavra_csf` e segue pelo fecho comum. O chamado fica `aberto`, com recusa `pergunta_viva_na_competencia_aberta`, onde o teste exige `resolvido`. `app/chamados/tests/e4b_c7_mutantes.py:116`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1106`.
- **Memo.** O mutante devolve `consulta['memo']` diretamente. Ao mudar a aquisição da trava, o teste recebe `[30]` onde exige `[31]`. `app/chamados/juizes.py:1255`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:36`.
- **D2.** Um mutante retira a rejeição de `_porm`. O outro insere rejeição local no fecho CSF. Ambos atingiram a asserção que delimita os fechos com rejeição. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:470`, `:482`.

O ensaio local sem banco passou **100 testes**. Os oito mutantes C7 focados falharam por valor. A execução integral do C7 ainda tem nove âncoras textuais ausentes já no hash de entrada. A certificação na imagem e qualquer efeito em produção ficam **[nao verificado]**. `app/chamados/tests/test_e4b_c12_selo.py:21`, `app/chamados/tests/e4b_c7_mutantes.py:273`, `bin/suite.sh:26`, `CLAUDE.md:245`.

## 05/12 21:31 · sessao dca6b1d33adf · INVENTARIO-GERADOR · construtor · origem=Code

**Volta c14 verde nos selos locais.** A rodada simulada publicou as 65 linhas da bateria com nascente, frase e lei lidas das etiquetas. `lista.md` e `espinha_v0.md` foram reconstruídos byte a byte dos respectivos JSONs. Os cinco bloqueios da c13 estão rastreados no relato. [r.md](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/r.md:4) [nao verificado]

Os casos sem frase e sem lei falharam antes da cura porque a base devolvia rc 0. Com a cura, ambos recusam a etiqueta e indicam a linha. Os quatro mutantes abaixo fizeram o selo sair com rc 1. [RED-CERTO](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/r.md:20)

- **m1** Emite a frase vazia. [bin/gerar_inventario.py:272](/home/ronald/wt-codex-inventario-gerador-211854/bin/gerar_inventario.py:272)
- **m2** Emite a lei vazia. [bin/gerar_inventario.py:272](/home/ronald/wt-codex-inventario-gerador-211854/bin/gerar_inventario.py:272)
- **m3** Remove a comparação dos bytes do Markdown com a projeção do JSON e deixa passar o título adulterado com hash recalculado. [bin/tests/test_grade_publicada.py:911](/home/ronald/wt-codex-inventario-gerador-211854/bin/tests/test_grade_publicada.py:911)
- **m3b** Acrescenta uma quebra de linha só ao `lista.md` e provoca a retenção por divergência. [bin/tests/test_grade_publicada.py:927](/home/ronald/wt-codex-inventario-gerador-211854/bin/tests/test_grade_publicada.py:927)

`test_inventario_gerador.sh`, `test_placar_grade.sh` e `test_grade_publicada.py` inteiros saíram com rc 0. Ruff teve zero achados nos Python tocados. [Conferências](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/r.md:31) · [msg_c14.txt](/home/ronald/wt-codex-inventario-gerador-211854/app/msg_c14.txt:1)

Certificação pelo Code, laudo do opus e publicação em produção [nao verificado].

## 05/12 21:29 · sessao 91a20101f979 · UI-RESCISAO · construtor · origem=Code

Acrescentei um teste que injeta `hoje=06/10` às 00:05 de 07/10 em São Paulo, com uma única entrada às 00:01. O teste espera `None`. [test_rescisao.py](/home/ronald/wt-codex-ui-rescisao-210800/app/folha/tests/test_rescisao.py:412) [nao verificado]

Em memória, o teste passou com HEAD e falhou com `AssertionError` no `assertIsNone` quando m1 recalculou o dia e retornou um turno aberto. O hunk reconstruído está no relatório e foi usado só em memória. A execução no Django e a correspondência textual com o hunk original de c1z5 ficam [nao verificado]. [r.md](/home/ronald/wt-codex-ui-rescisao-210800/app/r.md:8) [nao verificado]

O commit ficou pendente pela vedação a `git commit` no brief. A mensagem com `padrao=Clock Injection` e o relatório estão fora do índice. [msg_c1z6.txt](/home/ronald/wt-codex-ui-rescisao-210800/app/msg_c1z6.txt:7) [nao verificado]

## 05/12 21:25 · sessao d73911daa131 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 1 | proximo: usar a célula 147016 como RED da cura de A pela porta existente | onde: app/chamados/services/furo_sem_canal.py:105  
leis lidas: O66-CURA-0512-1945 (`app/docs/PROMPTS.md:3550`), GRADE-E-O66-LEI-0512-2045 item 2 (`app/docs/PROMPTS.md:3551`), LEI-DESLIGADO-NAO-TRAVA (`app/docs/PROMPTS.md:2219`) e DESLIGAR-LIQUIDA-TUDO (`app/docs/PROMPTS.md:2222`).

`sonda.jsonl` designa o bloco JSON fornecido, com `borda` na linha 1, seguindo a convenção de `c71_r.md:4`.

## 1. Classes por empresa e competência

| Comp. | Empresa | A | B | C | Total da sonda = O66 | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 11/2026 | 2 | 15 | 0 | 37 | 52 | `sonda.jsonl:2–53`, `sonda.jsonl:80` |
| 11/2026 | 3 | 0 | 0 | 5 | 5 | `sonda.jsonl:54–58`, `sonda.jsonl:80` |
| 11/2026 | 4 | 0 | 20 | 1 | 21 | `sonda.jsonl:59–80` |
| 12/2026 | 2 | 7 | 0 | 2 | 9 | `sonda.jsonl:81–89`, `sonda.jsonl:100` |
| 12/2026 | 3 | 0 | 0 | 0 | 0 | `sonda.jsonl:100` |
| 12/2026 | 4 | 0 | 10 | 0 | 10 | `sonda.jsonl:90–100` |
| **Total** | | **22** | **30** | **45** | **97** | `sonda.jsonl:2–100` |

**Os 41 pares pendentes da c71 fecham todos em C.** São 35 da empresa 2, 5 da empresa 3 e 1 da empresa 4, todos na comp. 11. Desses, 22 são anteriores à admissão e 19 são do próprio dia da demissão. `c71_r.md:23–29`, `c71_r.md:33–34` · `sonda.jsonl:2–59`

## 2. Dentro de C

Dos **45 pares**, **22** têm `antes_admissao=true`, **20** têm `dia_da_demissao=true` e **25** têm `esta_desligado=false`. Os 22 anteriores à admissão já estão dentro dos 25 não desligados. Os outros três não desligados são `133670`, `148396` e `154650`. `sonda.jsonl:2–20`, `sonda.jsonl:36–59`, `sonda.jsonl:81–82`

| Célula | Classe C no recorte | Veredito e razão | Fonte |
|---:|---|---|---|
| 135376 | Desligado, no próprio dia da demissão | `furo`, `fora_vinculo` | `sonda.jsonl:9` |
| 133670 | Não desligado, após a admissão | `furo`, razão vazia | `sonda.jsonl:10` |
| 148396 | Não desligado, após a admissão | `furo`, razão vazia | `sonda.jsonl:81` |
| 154650 | Não desligado, após a admissão, no dia da sonda | `cobrado`, razão vazia | `sonda.jsonl:1`, `sonda.jsonl:82` |

**`154650` é da janela de competência aberta do próprio dia.** A data da célula é o `hoje` local da sonda, 05/12/2026, e ela entra na comp. 12 com `rota=null`. Se a janela **do turno** ainda estava aberta às 21:22:55, isso fica **[nao verificado]**. O juiz de encerramento usa o turno vivo e o fim previsto. `sonda.jsonl:1`, `sonda.jsonl:82` · `app/chamados/services/furo_sem_canal.py:59–72` · `app/ponto/turnos.py:2079–2096`

## 3. Onde A passa

**A está contida em `fora_vinculo`.** Os 22 pares A, todos do PK `970`, já recebem essa razão e têm `rota=null`. No numerador raspado, a mesma razão aparece também nos 30 B e em 42 C. O leitor marca `fora_vinculo` para dia posterior à demissão, e a tarefa recebe essa saída e retorna sem instâncias exigíveis. `sonda.jsonl:2–99` · `app/escala/services/leitor_celula.py:385–393` · `app/chamados/services/tarefa_do_dia.py:224–229`, `app/chamados/services/tarefa_do_dia.py:725–733`

**A linha que deixa passar é `app/chamados/services/furo_sem_canal.py:105`.** A célula entra em `alvo` pela janela e pelo veredito lavrado `furo` ou `cobrado`. Só uma rota publicada entra em `rota`. A linha 105 conta todo alvo ausente de `rota`, inclusive os 22 A com `fora_vinculo`. A própria ausência de rota mantém esses pares no numerador enquanto o veredito lavrado os mantiver em `alvo`. `app/chamados/services/furo_sem_canal.py:41`, `app/chamados/services/furo_sem_canal.py:82–105` · `sonda.jsonl:21–35`, `sonda.jsonl:83–89`

## 05/12 21:22 · sessao 2e22ca23dddc · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 2 | proximo: obter os 75 PKs faltantes do c68/11 e os insumos de classificação dos 41 pares pendentes | onde: app/chamados/services/furo_sem_canal.py:105, app/docs/PROMPTS.md:3551  
leis lidas: O66-CURA-0512-1945 e GRADE-E-O66-LEI-0512-2045 item 2 (app/docs/PROMPTS.md:3550–3551), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (app/docs/PROMPTS.md:2219, :2222).

`sonda.jsonl` referencia o trecho JSON fornecido, com `borda` na linha 1. As linhas dos dois anexos são contadas a partir de `RESUMO`.

## 1. Diferença c68 → c71

**A 9ª célula da emp. 2 na comp. 12 é `154650`.** Ela integrava o c68, ficou fora na c70 com `veredito=null` e está de volta no numerador da c71. A causa da mudança de veredito está [nao verificado]. `c68_r.md:55` · `dossie_r.md:48` · `sonda.jsonl:82`

| Célula | Colaborador | Dia | Veredito agora | Razão | Rota | `no_numerador` agora | Fonte |
|---:|---:|---|---|---|---|---|---|
| 154650 | 719 | 05/12/2026 | `cobrado` | `""` | `null` | `true` | `sonda.jsonl:82` |

- **Comp. 12.** Entradas `∅`, saídas `∅` nas três empresas. Na emp. 2, os nove PKs são `147016`, `147018`, `147020`, `147022`, `147024`, `147026`, `147028`, `148396` e `154650`. A emp. 3 tem zero nas duas fotos. Os dez PKs da emp. 4 coincidem. `c68_r.md:13–14`, `:20`, `:34–36`, `:55` · `sonda.jsonl:81–100`
- **Comp. 11.** Os totais seguem em **52 / 5 / 21** nas emps. 2 / 3 / 4. Dos 78 pares, o anexo c68 identifica três por PK nessa competência, todos presentes agora: `135376`, `133670` e `140949`. Para fechar a diferença, faltam os **75 PKs históricos restantes** (49 da emp. 2, 5 da emp. 3 e 21 da emp. 4). Entradas e saídas desse trecho [nao verificado]. `c68_r.md:30–33`, `:39`, `:53` · `sonda.jsonl:2–80`

## 2. Classes pelo aval de 20:45

O item 2 usa `esta_desligado` e exige que o dia da célula seja posterior à demissão. **A** é desligado sem batida apurável desde o início civil do dia seguinte à demissão, sem teto de competência. O dia é inexigível e entra na cura. **B** satisfaz o mesmo corte e tem ao menos uma batida apurável posterior, com encaminhamento ao DP. **C** reúne os demais casos, inclusive o próprio dia da demissão. `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25` · `app/ponto/turnos.py:2908`, `:2933–2939` · `dossie_r.md:28`, `:45`

| Comp. | Empresa | A | B | C | Classe [nao verificado] | Total | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| 11 | 2 | 15 | 0 | 2 | 35 | 52 | `sonda.jsonl:2–53` · `app/docs/PROMPTS.md:3551` · `c68_r.md:39` |
| 11 | 3 | 0 | 0 | 0 | 5 | 5 | `sonda.jsonl:54–58` |
| 11 | 4 | 0 | 20 | 0 | 1 | 21 | `sonda.jsonl:59–79`, `:101` · `app/docs/PROMPTS.md:3551` |
| 12 | 2 | 7 | 0 | 2 | 0 | 9 | `sonda.jsonl:81–89` · `app/docs/PROMPTS.md:3551` |
| 12 | 3 | 0 | 0 | 0 | 0 | 0 | `sonda.jsonl:100` |
| 12 | 4 | 0 | 10 | 0 | 0 | 10 | `sonda.jsonl:90–99`, `:102` · `app/docs/PROMPTS.md:3551` |
| **Total** | | **22** | **30** | **4** | **41** | **97** | `sonda.jsonl:2–102` |

- **A, col970.** Na 11, `126998` a `127026` de 2 em 2. Na 12, `147016` a `147028` de 2 em 2. O aval registra zero batidas depois de 18/10/2026. `sonda.jsonl:21–35`, `:83–89` · `c68_r.md:13` · `app/docs/PROMPTS.md:3551`
- **B, col510.** Todas as 20 células dele na 11 e as 10 na 12. O aval registra **237** batidas posteriores à demissão de 06/02/2026. A c70 mediu **236** apuráveis em 63 dias civis. A causa da diferença está [nao verificado]. `sonda.jsonl:60–79`, `:90–99`, `:101–102` · `app/docs/PROMPTS.md:3551` · `dossie_r.md:44`
- **C.** `135376` cai no próprio dia da demissão segundo o c68. Para `133670`, `148396` e `154650`, a razão vazia permite excluir o corte pós-demissão pelo código da cópia: todo dia posterior à demissão sai da tarefa com `fora_vinculo`. O rótulo B de `148396` no c68 descrevia o caso O317 da pergunta `65287`. `c68_r.md:20`, `:39` · `sonda.jsonl:9–10`, `:81–82` · `app/escala/services/leitor_celula.py:385–393` · `app/chamados/services/tarefa_do_dia.py:224–229`, `:725–733`
- **Demais 41 pares, todos na comp. 11.** A razão `fora_vinculo` também cobre pré-admissão e o próprio dia da demissão. Para fechar as classes faltam, por colaborador, `esta_desligado`, `data_demissao` e, quando o dia for posterior, a existência de batida apurável após o corte. A c70 publicou **15/0/37**, **0/0/5** e **0/20/1** em A/B/C para as emps. 2/3/4. A correspondência desses agregados com os 41 PKs pendentes da c71 está [nao verificado]. `sonda.jsonl:2–79` · `app/escala/services/leitor_celula.py:385–393` · `dossie_r.md:32` · `app/docs/RELATO.md:194`

## 3. TXT vigente do col510

A sonda encontrou **0 exportações vigentes** da emp. 4 nas duas competências. A exclusão das horas do col510 de um TXT vigente está [nao verificado]. Os campos de rubricas e datas vieram `null` nas duas leituras. `sonda.jsonl:101–102` · `app/folha/export.py:693–699`

| Comp. | `txt_vigente` | `exportacao_id` | `leitura_limpa` | `matricula_presente` | `rubricas_valor_cru` | `datas_falta` | Fonte |
|---|---|---|---|---|---|---|---|
| 11/2026 | `false` | `null` | `false` | `false` | `null` | `null` | `sonda.jsonl:101` |
| 12/2026 | `false` | `null` | `false` | `false` | `null` | `null` | `sonda.jsonl:102` |

## 05/12 21:12 · sessao b7c76b2ed1d8 · UI-RESCISAO · construtor · origem=Code

Mutante combinado c1z5 instalado, com as assinaturas preservadas. O relatório ficou fora do índice, em [bin/r.md](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:1).

- **m1** ignora `hoje` e usa a consulta antiga do turno vivo. A asserção deve receber duas marcas onde espera uma. O teste do dia injetado usa uma data que coincide com o recálculo, por isso falta um caso com datas divergentes. [turnos.py:2218](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:2218) · [r.md:7](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:7) [nao verificado]
- **m2** agrupa o cru pela data civil. A saída das 07h deve aparecer em 25/10, onde o teste espera que ela pertença a 24/10. [turnos.py:3020](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:3020) · [teste:102](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:102) [nao verificado]
- **m3** ignora `batidas_exibicao`. Isolado, deve fazer a marca retratada sumir da exibição. No combinado, m2 mascara essa falha. [turnos.py:3044](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:3044) · [r.md:19](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:19)

Sintaxe, assinaturas e censo AST conferidos em memória. RED Django [nao verificado]. [r.md:24](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:24)

## 05/12 21:09 · sessao 1ebcb872b596 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 51 | proximo: c25 corrigir o vigia e destravar o RED 36424 | onde: app/chamados/management/commands/reconciliar_chamados.py:48  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), JUIZ-FECHADA e inventário (`bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:293`), E4B-CONTRATO-UNICO-0512-1930 (`app/docs/PROMPTS.md:3549`), O168/FIO-DUP (`app/docs/JUIZES.md:118`), estampa só como chave de memo (`app/docs/PROMPTS.md:3062`) e cron de varredura como vigia (`.claude/skills/crons-e-tabuleiro/SKILL.md:11`).

O anexo fecha em **27 erros e 24 falhas**, sem casos sobrando. Os 15 erros de UTC caem no mesmo carimbo do vigia. Os sete erros de `test_supra_juiz_executor` pertencem ao grupo `turno_encerrado`. O recibo informa 15.454 testes. A reprodução da suíte e qualquer efeito em produção ficam **[nao verificado]**. `app/chamados/management/commands/reconciliar_chamados.py:131`, `app/ponto/tests/test_supra_juiz_executor.py:63`.

**Git.** `git log --oneline d7b42e7ce..1992f7a41` retorna um commit, `1992f7a41 E4B: recompoe a obra sobre a main d7b42e7ce (base velha derrubava o RED no selo de host)`. O diff tem 55 arquivos, +3.742/−420 linhas. Consultei só os objetos desses hashes no repositório local e conferi os 4.897 blobs rastreados do HEAD contra os bytes da cópia, sem divergências. `git log` e `git diff --shortstat d7b42e7ce..1992f7a41`.

## Erros

| Grupo | Linha que derruba e atribuição | Cura na origem para c25 |
|---|---|---|
| **15 `timezone.utc`** | **Defeito da obra.** A base usava `datetime.timezone` no carimbo. A obra importou `django.utils.timezone` com o mesmo nome dentro de `handle`, para chamar `.now()`. O import local sombreia o da biblioteca padrão e derruba o carimbo. O pin Django é idêntico na base. `d7b42e7ce:app/chamados/management/commands/reconciliar_chamados.py:31` e `:117`, `app/chamados/management/commands/reconciliar_chamados.py:48`, `:78` e `:131`, `app/requirements.txt:13`. | Em `app/chamados/management/commands/reconciliar_chamados.py:48`, dê um alias ao timezone Django para `.now()` e deixe o carimbo usar `datetime.timezone.utc`. |
| **8 `turno_encerrado`** | **Migração incompleta de testes da obra.** A base expunha `pode_executar_csf(ch)`. O HEAD exige célula, instante e janelas e aceita `motivo_dia_encerrado`. Os dois arquivos de teste foram editados no diff e passaram um kwarg que a assinatura rejeita. Chamadores de produção já usam o contrato novo. `d7b42e7ce:app/ponto/supra_juiz.py:579`, `app/ponto/supra_juiz.py:622` e `:723`, `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`, `app/ponto/management/commands/supra_juiz.py:218`. | Migre os dois testes para `motivo_dia_encerrado=lambda d: None`, que representa dia encerrado. `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`, `app/ponto/supra_juiz.py:622`. |
| **1 `ImportError`** | **Dublê incompatível com a obra.** `perguntas_que_seguram_csf` existe nos dois hashes. O cartório passou a importá-la, e o dublê inalterado de `ponto.supra_juiz` só fornece `classificar_dia`. `d7b42e7ce:app/ponto/supra_juiz.py:561`, `d7b42e7ce:app/ponto/services/cartorio.py:990`, `app/ponto/supra_juiz.py:701`, `app/ponto/services/cartorio.py:985`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:134`. | Complete o dublê e preserve o `RuntimeError` deliberado e a asserção de restauração do colaborador. `app/chamados/tests/test_e4b_c4_tranca_memoria.py:134`, `:138` e `:148`. |
| **1 `SimpleNamespace` sem `colaborador_id`** | **Dublê incompatível com a obra.** A base entregava o fecho diretamente. O cartório passou a ler a conversa em lote antes do fecho, e essa leitura exige `colaborador_id` no dublê inalterado do teste de ordenação. `d7b42e7ce:app/ponto/services/cartorio.py:1035`, `app/ponto/services/cartorio.py:1027`, `app/ponto/supra_juiz.py:713`, `app/chamados/tests/test_o261e_f1_codex_v5.py:170`. | No teste de ordenação, isole a consulta da conversa com retorno `[]` e exija as duas datas na segunda passada, na ordem esperada. `app/chamados/tests/test_o261e_f1_codex_v5.py:179` e `:184`. |
| **2 `IndexError`, C12** | **Selo de forma desatualizado pela obra.** O verificador compara o texto literal e indexa uma lista vazia. S17 é o primeiro, pois a chamada ganhou `agora=`. Também perderam a identidade S33/S34/S35/S37/S38/S42/S44, por kwargs ou delegação. O censo estático da base localizou 55/55 sítios na porta, com zero violações. `app/chamados/tests/e4b_c12_verificar.py:84` e `:151`, `app/chamados/tests/e4b_c12_sitios.json:132`, `:263`, `:337` e `:353`, `app/chamados/services/silencio_ausencia.py:105`, `app/ponto/services/cartorio.py:1197`. | Atualize `e4b_c12_sitios.json`, `e4b_c12_verificar.py` e `e4b_c12_ast.py` em `app/chamados/tests/`, preservando IDs, base congelada e mutantes. Resolva também S36 pela entrada pública `retratar` e as cinco âncoras de `_gravar_estado` deslocadas. `app/chamados/tests/e4b_c12_ast.py:14`, `:24` e `:247`, `app/ponto/services/cartorio.py:1200`. |

## Falhas

| Grupo | Linha que derruba e atribuição | Cura na origem para c25 |
|---|---|---|
| **9 cerca de retratação** | **Defeito da obra.** O `continue` novo em `reconciliar_fantasmas` pula o caminho cercado do caso retido pelo BUG 31. O caso funcional encontra zero trilhas onde espera uma. O controle e sete mutantes repetem o mesmo desvio. O arquivo de teste é idêntico na base. `app/ponto/management/commands/reconciliar_fantasmas.py:276` e `:285`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:270`, `:408`, `:594` e `:624`. | Em `reconciliar_fantasmas.py`, mantenha a retenção do chamado e encaminhe o caso retido ao resolver já cercado, que registra a recusa e devolve o motivo usado pelo contador. `app/ponto/management/commands/reconciliar_fantasmas.py:292`, `app/chamados/services/disputa_emissao.py:2020`. |
| **4 `PRESERVA_fio_dup`** | **Defeito da obra.** O helper novo intercepta C8/C9 antes da porta que a base chamava diretamente. Somem as tentativas e a trilha do pai de disputa, e a ausência que deveria fechar fica viva. Os quatro testes são idênticos na base. `d7b42e7ce:app/ponto/services/cartorio.py:1707` e `:1722`, `app/ponto/services/cartorio.py:1193`, `:1752` e `:1769`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:472`, `:486`, `:519` e `:544`. | Em `app/ponto/services/cartorio.py:1752` e `:1769`, devolva C8/C9 à porta `transicionar_com_pauta(..., ato=...reconciliar)`. O gate O168 do pai registra a recusa, e o CSF conserva sua própria guarda. `app/chamados/models.py:727`, `app/ponto/supra_juiz.py:630`. |
| **5 outbox 36424** | **Pré-condição da fixture nova da obra, exposta por comparação herdada.** Quatro casos param em `_premissa_viva=False` e um em `turno_do_chamado_aberto=None`, todos antes do consumo. A fixture serializa a entrada recém-criada em hora local. A comparação, idêntica na base, corta o offset e compara a hora de parede com a entrada relida. Isso explica a divergência local/UTC sob a configuração de CI. Os valores efetivamente retornados no job ficam **[nao verificado]**. `app/ponto/tests/test_o_outbox_celula.py:808`, `:851`, `:861`, `:907`, `:956` e `:985`, `app/chamados/reconciliador.py:146` e `:287`, `app/config/settings/base.py:94`, `app/config/settings/ci.py:8`. | Em `app/ponto/tests/test_o_outbox_celula.py:851`, serialize a entrada relida do banco, mantendo o turno aberto e a premissa viva. Em seguida, prove a baixa real, a trilha única e o reprocessamento pelas asserções já escritas. `app/ponto/tests/test_o_outbox_celula.py:915`, `:926` e `:964`. |
| **2 fechos D2** | **Selo de forma desatualizado pela obra.** A base contou seis chamadas e esperava seis. O HEAD espera cinco caminhos e encontra só duas chamadas literais, pois quatro sítios passaram pelo helper e o antigo `_rec` passou ao CSF. O mutante recebe `2 != 5` antes de chegar à asserção que deveria mordê-lo. `d7b42e7ce:app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:459`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:425`, `:460`, `:473` e `:495`, `app/ponto/services/cartorio.py:1193` e `:1208`. | Em `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:425`, reconheça os cinco caminhos na forma final do cartório. Preserve a rejeição local exclusiva de `_fech` e `_porm` e exija que ambos os mutantes sejam executados. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:420`, `:463`, `:470` e `:483`. |
| **2 diagrama e mapa** | **Gerados desatualizados pela obra.** Recompus o MMD em memória. O da base bate integralmente. O HEAD sobe de sete para nove chamadores da S128, com cartório e lastro. O MAPA conserva a pergunta da base, alterada no registro do HEAD. A paridade integral do MAPA na base fica **[nao verificado]**. Caem a igualdade inicial e a igualdade depois de restaurar o mutante. `app/docs/ARQUITETURA.mmd:191`, `:197`, `app/ponto/services/cartorio.py:1200`, `app/ponto/services/lastro.py:414`, `app/docs/MAPA.md:185`, `app/core/juizes.py:316`, `app/core/tests/test_selo_diagrama_do_codigo.py:46` e `:98`. | Regere `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md` na cópia isolada da c25 com `manage.py gerar_diagrama`, depois de estabilizar código e selos. O atalho de host aponta para `saas_core`. `app/core/management/commands/gerar_diagrama.py:911` e `:931`, `bin/gerar_diagrama.py:15`. |
| **1 estampa** | **Selo arquitetural violado pela obra.** O teste inalterado exige que só `chamados/juizes.py` chame a estampa bruta. O HEAD acrescenta um leitor em `supra_juiz.py`, que usa a estampa como chave do memo. `app/chamados/tests/test_estampa_nao_decide.py:151`, `app/chamados/juizes.py:1225`, `app/ponto/supra_juiz.py:717`. | Encapsule a seleção do memo em `app/chamados/juizes.py:1225` e consuma-a de `app/ponto/supra_juiz.py:709` após a trava. Mantenha o selo de exclusividade e cubra a função que seleciona o memo. `app/chamados/tests/test_estampa_nao_decide.py:35` e `:83`. |
| **1 Ruff** | **Selo de higiene que detecta código novo defeituoso.** `F401/F811` vêm do mesmo sombreamento do UTC. `B023` vem do callback novo que captura `ch` do laço. Os três diagnósticos apontam para o comando alterado. `app/core/tests/test_contract_esmeril.py:22`, `app/chamados/management/commands/reconciliar_chamados.py:31`, `:48` e `:90`. | No mesmo patch do UTC, vincule `ch.colaborador_id` ao criar o callback. A correção fica no comando. `app/chamados/management/commands/reconciliar_chamados.py:80` e `:90`. |

**Escopo das curas.** Todos os alvos propostos ficam em `app/`. Nenhum toca a pétrea, a lista fechada, `crons.py` ou um pacote `models/`. O gerador lê `crons.py` como entrada. A volta dispensa `try/except` novo. `CLAUDE.md:239`, `bin/codex_pergunta.sh:283` e `:293`, `app/core/management/commands/gerar_diagrama.py:161` e `:931`.

## Uma volta c25

1. **Primeiro, liberar os testes que param antes da regra.** Corrigir UTC/Ruff juntos, migrar o kwarg e os dois dublês, e acertar a fixture 36424. Rodar a classe 36424 assim que a pré-condição passar. A baixa da pergunta ancorada ainda está **[nao verificado]**. O trajeto estático mostra por que ela é a próxima prova: `cobranca_indevida` ainda conta como acusação no C6, e S128 tenta fechar o chamado antes de resolver as perguntas. Se a recusa aparecer, cure no ato cercado de `app/chamados/reconciliador.py`, usando a lavra aprovada pelo CSF para a pergunta ancorada sem resposta e preservando a guarda geral. `app/escala/models.py:1780`, `app/chamados/juizes.py:1618`, `app/chamados/models.py:446`, `app/chamados/reconciliador.py:595`, `:609`, `:619` e `:1683`, `app/ponto/tests/test_o_outbox_celula.py:964`.
2. **Depois, corrigir o comportamento.** Resolver cerca, C8/C9 e encapsulamento da estampa. Ajustar C12 e D2 sobre a forma final dos fechos, e regenerar os dois documentos por último. `app/ponto/management/commands/reconciliar_fantasmas.py:278`, `app/ponto/services/cartorio.py:1752` e `:1769`, `app/ponto/supra_juiz.py:717`, `app/chamados/tests/e4b_c12_verificar.py:84`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:458`, `app/core/management/commands/gerar_diagrama.py:931`.
3. **Provar no recorte focado e repetir `--only "chamados core escala ponto"` na mesma imagem.** O focado deve rodar os mutantes C12/D2 e os controles de preservação. Os testes do diagrama escrevem temporariamente nos gerados, então essa prova pertence à cópia isolada da c25. Zero erros e zero falhas no recorte ficam **[nao verificado]** até a execução. `bin/suite.sh:25`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:470`, `app/core/tests/test_selo_diagrama_do_codigo.py:49` e `:85`.

**Labels do RED focado**

- **Vigia e esmeril** — `chamados.tests.test_selo_universo_reconciliador.UniversoDoCronTest.test_MORDE_carimbo_utc_do_instante_da_emissao` e `core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero`. `app/chamados/tests/test_selo_universo_reconciliador.py:101`, `app/core/tests/test_contract_esmeril.py:22`.
- **Contrato CSF e dublês** — `ponto.tests.test_supra_juiz_executor.ExecutorCsfTest`, `chamados.tests.test_o168_pai_com_conversa_no_gate.PaiComConversaNoGateTest.test_RED_dia_trancado_CSF_e_retratacao_dao_a_MESMA_resposta`, `chamados.tests.test_e4b_c4_tranca_memoria.TrancaMemoriaTest.test_RED_julgamento_publica_e_restaura_colaborador_tambem_no_erro` e `chamados.tests.test_o261e_f1_codex_v5.V5Achado5SegundaPassadaEmOrdemTest`. `app/ponto/tests/test_supra_juiz_executor.py:51`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:317`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:124`, `app/chamados/tests/test_o261e_f1_codex_v5.py:164`.
- **Comportamento** — `ponto.tests.test_o_outbox_celula.CobrancaIndevida36424Test`, `chamados.tests.test_e4c_b2_cerca_retratar.CercaRetratarTest.test_r_retencao_nao_contorna`, `chamados.tests.test_e4c_b2_cerca_retratar.CercaMordeTest`, `ponto.tests.test_fechar3_troca_escala_gate.TrocaDeEscalaNaoPrendeOChamadoTest` e `ponto.tests.test_e4b_c12_conversa.ConversaEmCobrancaTest`. `app/ponto/tests/test_o_outbox_celula.py:808`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:408` e `:562`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:463`, `app/ponto/tests/test_e4b_c12_conversa.py:149` e `:215`.
- **Selos** — `chamados.tests.test_e4b_c12_selo.SeloEscritorUnicoTest`, `chamados.tests.test_e4b_c12_base_sitio_mudou.BaseDaIdentidadeATodoSitioTest`, `ponto.tests.test_dst_l2_jz1_rejeita_justificativa.SeloD2FechosNomeadosTest`, `chamados.tests.test_estampa_nao_decide` e `core.tests.test_selo_diagrama_do_codigo.DiagramaSaiDoCodigoTest`. `app/chamados/tests/test_e4b_c12_selo.py:21`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:414`, `app/chamados/tests/test_estampa_nao_decide.py:121`, `app/core/tests/test_selo_diagrama_do_codigo.py:42`.

## 05/12 21:08 · sessao 5ed03196efe8 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: nomear a celula faltante da comp 12 emp 2 e provar a relavra de 147016 pelo O66 | onde: app/chamados/services/furo_sem_canal.py:105, app/ponto/services/cartorio.py:1506
leis lidas: O66-CURA-0512-1945 e GRADE-E-O66-LEI-0512-2045 item 2 (app/docs/PROMPTS.md:3550 e :3551), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (app/docs/PROMPTS.md:2219 e :2222), L-002, L-020, L-021, L-061, L-085, L-090, L-092, L-099, L-113, L-117, L-121 e L-124 (app/docs/LEIS.md:60, :71, :72, :95, :117, :123, :125, :122, :155, :138, :142 e :145), PARADA e LEI-SO-QUANDO-NOVA-2611 (CLAUDE.md:170 e :180), DINHEIRO itens 1 e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20 e :30).

## 1. Mapa

- **Emissão já consulta o juiz.** O cartório lê `esta_desligado(c)` nos portões de furo e furo parcial, depois da classificação. **O julgamento normal ainda carece desse insumo.** Com geradora vigente, o carregador devolve os insumos de vínculo sem aplicar a demissão. Se havia trabalho previsto, o turno encerrou e faltou batida, `classificar_dia` pode devolver `FURO_SEM_COBRANCA`, que a lavra traduz em `furo`. `app/escala/alimentacao.py:281` · `app/ponto/supra_juiz.py:194, :206, :326, :380` · `app/ponto/services/cartorio.py:1506, :1803, :1869, :1912` · `app/escala/models.py:1622`
- **Travessia do beco.** O cartório monta a grade de julgamento com batidas apuráveis e grava o veredito. O O66 seleciona a célula pelo veredito gravado. Na outra ponta, `grade_da_celula` põe o dia posterior à demissão em `fora_vinculo`, e a tarefa sai sem instâncias. A carga ainda consulta a ação DP de retenção. Se a porta publicada ficar sem `rota`, a célula entra no numerador. `app/ponto/services/cartorio.py:1201, :1934` · `app/escala/services/leitor_celula.py:385` · `app/chamados/services/tarefa_do_dia.py:224, :779, :879` · `app/chamados/services/furo_sem_canal.py:82, :96, :105`
- **Uso estático.** `classificar_dia` tem **4 chamadas diretas de produção**: cartório normal, ramo `nunca_bateu`, emissor retroativo e placar do comando `supra_juiz`. O emissor retroativo usa o código para abrir chamado. O comando `supra_juiz` usa a classificação para o placar e a lavra para decidir a retratação. `_julgar_colab_corpo` tem **3 chamadas diretas**, todas em `julgar_colab`: passada inicial, segunda passada forçada dos reconciliados e releitura pós-emissão por impressão. O lote e o avulso convergem em `julgar_colab`. O cron do lote está declarado às 06:27, por empresa. Volume real de chamadas [nao verificado]. `app/ponto/services/cartorio.py:1017, :1050, :1108, :1301, :1506, :2117` · `app/ponto/management/commands/emitir_furo_retroativo.py:101, :154` · `app/ponto/management/commands/supra_juiz.py:223, :246` · `app/ponto/management/commands/processar_cartorio.py:65` · `app/ponto/signals.py:97` · `app/config/crons.py:616`

## 2. Censo de escrita, leitura e impressão

| Sitio | Caminho |
|---|---|
| **Escritor do veredito** | `CelulaDia.lavrar_veredito` delega à porta. O cartório normal deriva `furo` pelos códigos ou promove a `cobrado` quando há fio vivo que ainda protesta. As três passadas usam a mesma lavra. O administrativo chama a porta com `via='admin'`, que prevalece. `nunca_bateu` tem entrada própria na mesma porta. O completador de status reapresenta a palavra vigente. A limpeza de futura regenerada pode anular o julgamento automático pela porta. `app/escala/models.py:1832` · `app/ponto/services/cartorio.py:954, :1324, :1545, :1912` · `app/ponto/services/veredito_celula.py:527` · `app/ponto/portas/celula.py:1024, :1144, :1178, :1219` |
| **Quem relavra** | Lote e avulso chegam ao mesmo corpo. Sinais de batida, ausência e justificativa acionam o avulso. Vigia de hora, toque manual e relavras dirigidas reutilizam a entrada existente. O `supra_juiz` e o emissor retroativo escrevem no fio pelos caminhos próprios. `app/ponto/management/commands/processar_cartorio.py:59` · `app/ponto/services/cartorio.py:2117` · `app/ponto/signals.py:105, :158, :170, :188` · `app/ponto/services/vigia_de_hora.py:183` · `app/chamados/services/cobrar_dia.py:41` · `app/ponto/services/furos_sem_cobranca.py:128` · `app/ponto/management/commands/supra_juiz.py:246, :257` · `app/ponto/management/commands/emitir_furo_retroativo.py:151` |
| **Quem lê a lavra** | O66 lê o par literal `furo`/`cobrado`. Furos sem cobrança, vetados, defesa da régua e diagnóstico cadastral consultam `furo`. Fábrica, gates e reconciliador do fio, vigia do fio e folha leem o conjunto `VEREDITOS_ACUSAM`, que contém ambos. O comando `supra_juiz` lê veredito e protestos. A grade transporta o gravado, a decisão do dia o expõe, e o relatório de furos lê o status lavrado e a ata. `app/chamados/services/furo_sem_canal.py:41, :82` · `app/ponto/services/furos_sem_cobranca.py:61` · `app/ponto/services/furos_vetados.py:64` · `app/escala/regua_defesa.py:691` · `app/escala/services/cadastro_realidade.py:684` · `app/escala/models.py:1780` · `app/chamados/services/fabrica_da_celula.py:120` · `app/chamados/juizes.py:1618` · `app/chamados/reconciliador.py:1170` · `app/chamados/services/vigia_fio.py:365` · `app/folha/export.py:1426` · `app/folha/portas_retencao.py:77` · `app/ponto/management/commands/supra_juiz.py:164` · `app/escala/services/leitor_celula.py:424` · `app/ponto/services/veredito_celula.py:87` · `app/relatorios/furos.py:129` |
| **Quem lê antes do save** | Premissa e ressuscitação leem a projeção do ato via `celula_deste_julgamento`. O cartório calcula essa projeção com a mesma função da lavra. A fábrica roda após o julgamento dos dias do ato. `app/chamados/juizes.py:471` · `app/ponto/services/cartorio.py:1058, :1550` |
| **Quem imprime e quem pula** | Os ramos normal e `nunca_bateu` chamam `impressao_insumos`; `carimbar` persiste `impressao` e `julgada_em`. O hash reúne batidas da janela curta, cobertura, chamados, DNA e os insumos condicionais de veto, teto, versão, turno em curso, fio, parcial, isenção e adesão. Ambos pulam com carimbo, veredito e impressão iguais quando `forcar=False`. No normal, um veredito anterior `nunca_bateu` força a passagem pela fila. O completador usa a igualdade para completar apenas status. `app/ponto/services/cartorio.py:491, :511, :519, :529, :544, :552, :557, :570, :1288, :1295, :1392, :1433, :1444` · `app/ponto/portas/celula.py:1235` |

## 3. Leis herdadas

- **Desligamento.** A LEI-DESLIGADO-NAO-TRAVA tira o desligado da retenção por célula e encaminha os dias sem decisão ao informativo da rescisão. DESLIGAR-LIQUIDA-TUDO rege a cascata do desligamento. A porta atual grava situação e demissão, fecha vínculos elegíveis e trata o fio. A guarda de vigência preserva vínculo cujo início é posterior ao fim pedido, com recusa de cadastro. O item 2 resolve a exigibilidade mesmo quando sobra geradora vigente. `app/docs/BACKLOG.md:732, :733, :1495` · `app/folha/export.py:1330, :1339` · `app/colaboradores/services/desligamento.py:148, :167, :207` · `app/colaboradores/services/vinculo.py:858` · `app/docs/PROMPTS.md:3551`
- **Célula soberana e escritor único.** Dia e marcos são dado com DNA irretroativo. Reescrita por cadastro tem porta própria e trilha em `regenerada_em`, `regeneracoes` e `dna_anterior`. A relavra O66 usa a projeção de julgamento da mesma célula, preservando esses campos. L-002/L-061 mandam os consumidores lerem a lavra, e L-121/L-124 dão o caminho para reconstrução dirigida em competência aberta. `app/docs/LEIS.md:60, :71, :95, :142, :145` · `app/ponto/portas/celula.py:263, :308` · `app/ponto/services/cartorio.py:971`
- **Batidas e competência.** `batidas_apuraveis` inclui as pendentes de DP e exclui as retratadas. A `GUARDA_COMPETENCIA` tem a linha 09/2026 e protege o gravado mensal quando há entrega. Para a célula, K9 consulta TXT vigente ou holerite publicado do colaborador. A O66 tem veto expresso ao gravado de exportada, inclusive fora da guarda mensal. O lote genérico do cartório seleciona todo o passado do colaborador, por isso a relavra dirigida precisa aplicar o recorte de competência na entrada. `app/ponto/turnos.py:2908, :2933` · `app/ponto/services/fechamento.py:38, :700` · `app/folha/export.py:702, :723` · `app/docs/LEIS.md:156` · `app/docs/PROMPTS.md:3550` · `app/ponto/management/commands/processar_cartorio.py:49, :61`

## 4. Contrato de entrada e escala

A unidade é **uma célula por colaborador e dia**, identificada pelo PK. A classe A exige `esta_desligado(colab)`, `data_demissao` preenchida, `celula.data > data_demissao` e zero `batidas_apuraveis` **desde a meia-noite civil local do dia seguinte, inclusive, sem teto de competência**. A data civil corta a consulta de existência. O dia-turno continua sendo a unidade da apuração. **B** satisfaz as mesmas condições cadastrais e tem ao menos uma batida apurável posterior, com linha para o DP. **C** reúne os demais casos e fica fora da cura. Universo de aplicação: empresas 2/3/4, competências 11/12 de 2026 pela janela de cada empresa, competência sem exportação vigente e célula elegível pela guarda K9. `app/colaboradores/services/desligamento.py:25` · `app/ponto/turnos.py:2908, :2933` · `app/docs/LEIS.md:117, :123` · `app/ponto/janelas.py:65` · `app/folha/export.py:661, :702` · `app/docs/PROMPTS.md:3550, :3551`

| Comp. | Emp. 2 A/B/C | Emp. 3 A/B/C | Emp. 4 A/B/C | Sombra c70 / base c68 |
|---|---:|---:|---:|---|
| 11 | 15/0/37 | 0/0/5 | 0/20/1 | **78/78**. Anexo raspado `JSON:43–49` · `app/docs/RELATO.md:189` |
| 12 | 7/0/1 | 0/0/0 | 0/10/0 | **18/19**. Anexo raspado `JSON:100–103` · `app/docs/RELATO.md:189` |

São **22 células A identificadas**. Mantidos os demais resultados da mesma foto, retirar A deixa **63** na comp. 11 e **11** nas 18 observadas da comp. 12. O zero nas seis combinações segue como aceite geral do aval. O efeito da cura A no contador real e a elegibilidade de cada célula no momento do apply ficam [nao verificado]. Anexo raspado `JSON:43–49, :100–103` · `app/chamados/services/furo_sem_canal.py:105` · `app/docs/PROMPTS.md:3550, :3551` · `app/folha/export.py:702`

**Encaixe técnico.** Ler a condição uma vez por colaborador na rodada, aplicá-la por célula elegível do ramo normal e usá-la antes da comparação de impressão. O mesmo insumo precisa chegar ao portão do furo sem batida e à promoção a `cobrado`. O hash precisa acusar também a retirada da condição A, inclusive quando a batida está fora da janela curta do dia. Preservar os demais protestos, a decisão humana e os outros chamadores do classificador. Para o passivo, usar a porta existente com recorte explícito e preservar o contexto de turno da lista julgada. `app/ponto/services/cartorio.py:977, :1392, :1433, :1444, :1506, :1545` · `app/ponto/supra_juiz.py:326, :346` · `app/ponto/portas/celula.py:1024` · `app/docs/PROMPTS.md:3550, :3551`

## 5. Matriz de transições

| RED | Antes → aceite |
|---|---|
| **RED-147016-A** | Col970, emp. 2, dia 21/11/2026, comp. 12. A sombra mostrou `furo`, classe A, `no_denominador=true`, `no_numerador=true`. Após relavra, o dia é inexigível. Na célula com apenas `FURO_SEM_COBRANCA` e sem fio, a derivação existente dá `concorde`, e ambos os indicadores devem dar `false`. Pós-cura [nao verificado]. Anexo raspado `JSON:82–88, :104–110` · `app/docs/RELATO.md:189` · `app/escala/models.py:1635` · `app/chamados/services/furo_sem_canal.py:82, :105` |
| **RED-510-B-COBRADO** | Uma célula do col510 montada com `cobrado` e fio que protesta deve continuar `cobrado`, com encaminhamento ao DP e zero efeito da cura A. O anexo mediu 236 batidas apuráveis em 63 dias civis, com 20/10 células B nas comps. 11/12. O aval registra 237. A causa da diferença e o veredito literal de cada PK B ficam [nao verificado]. A prévia raspada tem zero linhas e horas exportáveis para 510 nas duas comps. TXT vigente em produção [nao verificado]. Anexo raspado `JSON:59–60, :114–115` · `app/docs/PROMPTS.md:3551` · `app/ponto/services/cartorio.py:1545` · `app/ponto/services/fechamento.py:550` · `app/folha/export.py:54, :974` |
| **RED-DIA-DA-DEMISSÃO** | Com `celula.data == data_demissao`, a O66 conserva a decisão da base, com ou sem batida no próprio dia. A nova condição só vale a partir do dia seguinte. `app/docs/PROMPTS.md:3551` · `app/ponto/supra_juiz.py:206` |
| **RED-A-VIRA-B** | Relavrar uma A já carimbada após entrar a primeira batida apurável posterior, inclusive fora de `dia±1`. A impressão deve divergir sem `forcar`, e o dia volta à regra ordinária, com destino DP. Provar também B→A ao retratar a última batida posterior, se o colaborador seguir no ramo normal. O sinal de batida revisita os dias associados e suas vésperas. A revisita de uma célula mais antiga precisa ser provada no lote ou na relavra dirigida. `app/ponto/services/cartorio.py:1242, :1392, :1433, :1444` · `app/ponto/signals.py:120, :158` · `app/ponto/management/commands/processar_cartorio.py:61` · `app/ponto/turnos.py:2933` · `app/docs/PROMPTS.md:3551` |
| **RED-09-FOTO** | Diante de uma candidata A na 09/2026 entregue, preservar a foto da célula, a impressão e o gravado financeiro. Provar hash antes/depois. Resultado da prova [nao verificado]. `app/docs/PROMPTS.md:3550` · `app/ponto/services/fechamento.py:38` · `app/folha/export.py:702` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` |
| **RED-154650-NULO** | Na c70, `veredito=null`, classe `null`, `no_denominador=false`, `no_numerador=false`. Preservar esse controle fora do censo. O c68 registrava `cobrado`. A causa da diferença entre as fotos está [nao verificado]. Anexo raspado `JSON:111` · `app/docs/RELATO.md:169` · `app/chamados/services/furo_sem_canal.py:41, :82, :105` |

## 6. Padrão

**`projecao reconstruivel / CQRS`**, com **`Single Writer Principle`**. A cura muda o insumo da projeção de julgamento e reconstrói a lavra pela porta existente. O contador lê o resultado persistido. `app/docs/PLANO-PADROES.md:57` · `app/docs/GLOSSARIO.md:12` · `app/docs/LEIS.md:142` · `app/ponto/services/cartorio.py:1550, :1912` · `app/chamados/services/furo_sem_canal.py:82`

## 7. Arquivos tocados × obras em voo

- **`app/ponto/services/cartorio.py` e `app/ponto/supra_juiz.py` são os sítios propostos.** A interseção com a **E4B-SCA-25-COBRANCA-INDEVIDA** está documentada nos dois arquivos. A E4B mexe em chamadas a `classificar_dia`, no insumo `cobrancas_vivas` e no caminho da lavra de cobrança indevida. A O66 mexe na entrada normal do mesmo classificador, na impressão e no candidato a `cobrado`. É conflito de arquivo e de contrato de julgamento. A leitura pode seguir, e a construção deve ser serializada com a E4B pela regra de arquivo em comum. `app/ponto/services/cartorio.py:1433, :1506, :1545` · `app/ponto/supra_juiz.py:326` · `app/docs/RELATO.md:33, :96, :139, :143, :166, :207` · `app/docs/PROMPTS.md:3549` · `.claude/skills/raias-e-pouso/SKILL.md:36`
- **Outras interseções documentadas.** [nome]-NA-IMPRESSAO tem sítio previsto no mesmo hash de julgamento. O RELATO também registra `cartorio.py` em comum com RAZAO-DA-SOBRA e anota o pouso da c33. O Git local devolveu `not a git repository`. Confirmação do hash por `HEAD`, histórico recente, conflito textual de merge e conjunto completo de diffs em voo [nao verificado]. `app/docs/BACKLOG.md:2814` · `app/docs/RELATO.md:133, :1577, :19551`

## 8. A célula faltante da comp. 12, emp. 2

A c70 fecha **8 = 7 A + 0 B + 1 C** com `fecha=true`, pois compara as classes com o numerador **da própria rodada**. O canônico deu 18, com zero fora das empresas do recorte. A divergência está entre o **9 do c68** e o **8 do c70**, sem evidência de descarte posterior na classificação A/B/C. Para sair, o PK deixa de satisfazer a seleção `furo`/`cobrado` na janela da empresa ativa, ou ganha `rota` e cai no filtro da linha 105. `nao_sei` é contado à parte. PK, classe e critério que de fato mudou [nao verificado]. Anexo raspado `JSON:100–103` · `app/docs/RELATO.md:189` · `app/chamados/services/furo_sem_canal.py:64, :82, :96, :105`

Na próxima sonda, capturar **todos os PKs do numerador** por empresa e competência pela porta real e fazer a diferença com a lista completa do c68. Para o PK que sair, emitir `celula`, `colaborador`, `dia`, `veredito`, janela, `no_denominador`, `rota`, `razao` e `no_numerador` em cada foto disponível. O retorno público trunca a amostra a 20. Com apenas o total antigo, a sonda atual pode nomear o estado de um candidato conhecido, e a identidade histórica da nona célula segue [nao verificado]. `app/chamados/services/furo_sem_canal.py:82, :96, :105, :120` · `app/chamados/services/tarefa_do_dia.py:224, :879`

## 9. Perguntas de lei

**0 = abre no quesito lei.** A pergunta anterior, demissão ou vigência da geradora, foi respondida pelo item 2. Na triagem registrada, L-002/L-061 **nao responde porque** fixa a autoridade que o consumidor lê, L-020 **nao responde porque** rege a reescrita do DNA, L-021 **nao responde porque** rege a validade da vigência e L-099 **nao responde porque** atribui o dono do erro. O corte de 20:45 resolve a precedência para a O66: demissão lida pelo juiz, A inexigível, B no DP. A identidade da célula faltante é evidência pendente. A forma da impressão e o encaixe da relavra são definições técnicas. `app/docs/RELATO.md:3, :177` · `app/docs/LEIS.md:60, :71, :72, :95, :122` · `app/docs/PROMPTS.md:3551` · `CLAUDE.md:174, :180`

## 10. Reversão

Antes do apply em competência não exportada, guardar por **PK da célula, colaborador, empresa, data e competência** a foto dos 13 campos de `CAMPOS_DO_JULGAMENTO`, preservando `null` e os JSONs integrais. `app/ponto/portas/celula.py:1162` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20`

- **Lavra:** `veredito`, `veredito_via`, `veredito_em`, `protestos`, `ata`, `status_dia`, `status_rotulo`. A `ata` inclui a chave `precedencia` quando o avulso a carimba. `app/ponto/portas/celula.py:1144, :1166, :1259` · `app/ponto/services/cartorio.py:2125`
- **Carimbo de insumos:** `julgada_em`, `impressao`, `ausencia_id` como valor da FK `ausencia`, `tem_entrada`, `tem_saida`, `insumos_em`. A impressão anterior integra a reversão do estado de fila. `app/ponto/portas/celula.py:1166, :1170, :1244` · `app/ponto/services/cartorio.py:1444`

O aval desta obra põe **reversão antes**. O registro deve cobrir as células efetivamente alcançadas e a prova deve comparar o hash da exportada e medir a frota depois. A porta pode emitir `EventoCelula` ao salvar a ata ou o veredito, e o cartório pode alcançar a fábrica e o fio. Efeitos fora da célula e delta financeiro da O66 [nao verificado]. Opus final na sequência de mão única. `app/docs/RELATO.md:145, :151` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` · `app/ponto/portas/celula.py:998, :1011` · `app/ponto/services/cartorio.py:1058` · `CLAUDE.md:156, :160`

## 05/12 21:07 · sessao ce7d8ef637bd · - · - · origem=Ronald (tmux)

- **C12, 2 erros da obra no selo.** O manifesto exige igualdade literal e indexa a lista vazia em `app/chamados/tests/e4b_c12_verificar.py:84–92`, chamado em `:151`. S17 é o primeiro, seguido de S33, S34, S35, S37, S38, S42 e S44. A base tem 55/55 sítios na porta e zero violações no mesmo censo estático. No HEAD, a correção do manifesto também revela S36 sem porta por resolução equivocada do alias em `app/chamados/tests/e4b_c12_ast.py:14`, além de cinco âncoras de `_gravar_estado` deslocadas uma linha em `:24–28`. Cura em `e4b_c12_sitios.json`, `e4b_c12_verificar.py` e `e4b_c12_ast.py`, preservando IDs, base congelada e mutantes e seguindo o helper interno até a porta. Prova em `chamados.tests.test_e4b_c12_selo` e `chamados.tests.test_e4b_c12_base_sitio_mudou`. `app/chamados/tests/test_e4b_c12_selo.py:21–32`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19–59`.

- **D2, 2 falhas da obra no selo.** A extração AST deu 6 chamadas e mapa completo na base, 2 chamadas físicas e mapa apenas de `_fech` no HEAD. Quatro sítios lógicos passam pelo mesmo helper, e o CSF trocou `_rec` por `_fechar_csf`. O selo falha em `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:460`, e o mutante em `:495` recebe esse erro antes de acusar o desvio que introduziu. O mutante de ausência em `_porm` pula em `:473`. Cura no próprio teste, contando os cinco caminhos lógicos, mantendo a exclusividade da rejeição em `_fech` e `_porm` e executando ambos os mutantes. Faça depois de estabilizar FIO-DUP, pois restaurar tentativas ali pode mudar a forma do selo. Prova em `ponto.tests.test_dst_l2_jz1_rejeita_justificativa.SeloD2FechosNomeadosTest`. `app/ponto/services/cartorio.py:1193–1208`, `:1638`, `:1664`, `:1752`, `:1769`.

- **Estampa, 1 falha da obra no selo arquitetural.** A base só usa a estampa bruta em produção por `chamados/juizes.py`; o HEAD acrescenta `app/ponto/supra_juiz.py:717` como chave de memo, rompendo a exclusividade em `app/chamados/tests/test_estampa_nao_decide.py:151`. Encapsule a seleção do memo em `app/chamados/juizes.py`, usando o accessor existente `:1225–1236`, e consuma a seleção em `app/ponto/supra_juiz.py` após a trava. Preserve a exclusividade de módulo e a regra de que a estampa só escolhe o cache. Prove com `chamados.tests.test_estampa_nao_decide` e o teste de conversa em lote. `app/ponto/supra_juiz.py:709–720`, `app/chamados/tests/test_estampa_nao_decide.py:192–234`.

- **Diagrama, 2 falhas da obra nos gerados.** O AST do próprio gerador dá S128 com 7 leitores na base, igual ao arquivo, e 9 no HEAD, pelos novos chamadores de Cartório e Lastro. O texto da pergunta em MAPA também coincide com a base e ficou obsoleto no HEAD. A paridade integral do gerador na base fica `[nao verificado]`. Regere só `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md`, depois da cura de código, pelo `manage.py gerar_diagrama` no ambiente de teste isolado da c25. Prove com `core.tests.test_selo_diagrama_do_codigo.DiagramaSaiDoCodigoTest`, cujos mutantes escrevem temporariamente nos dois arquivos. `app/docs/ARQUITETURA.mmd:191`, `app/docs/MAPA.md:185`, `app/ponto/services/cartorio.py:1200`, `app/ponto/services/lastro.py:414`, `app/core/juizes.py:316`, `app/core/management/commands/gerar_diagrama.py:911–934`, `app/core/tests/test_selo_diagrama_do_codigo.py:44–60`, `:85–98`.

Os alvos acima ficam fora da pétrea e de `crons.py` e `models/`. `CLAUDE.md:239–248`, `bin/codex_pergunta.sh:283–302`.

## 05/12 21:06 · sessao 7f9d5713d058 · - · - · origem=Ronald (tmux)

- **Cerca, 9 falhas da obra.** O `continue` novo em `app/ponto/management/commands/reconciliar_fantasmas.py:276-279` pula o fallback cercado de `:285-298` e perde a trilha. O teste inalterado cai em `app/chamados/tests/test_e4c_b2_cerca_retratar.py:270`. O controle e os sete mutantes reproduzem o mesmo desvio em `:594,624`. Cura no comando, encaminhando o caso retido ao resolver cercado, cuja porta já registra e devolve a recusa em `app/chamados/services/disputa_emissao.py:2020-2033`.
- **FIO-DUP, 4 falhas da obra.** O helper novo interrompe C8/C9 antes de chamar a porta em `app/ponto/services/cartorio.py:1193-1197,1752,1769`. A base chamava a porta em `d7b42e7ce:app/ponto/services/cartorio.py:1707,1722`. O teste inalterado exige fechamento da ausência e tentativa registrada para o pai de disputa em `app/ponto/tests/test_fechar3_troca_escala_gate.py:472,486,519,544`. Cura no cartório, restaurando a passagem de C8/C9 pela porta. A guarda O168 e sua trilha pertencem ao pai de disputa em `app/chamados/models.py:714-745`, conforme `app/docs/JUIZES.md:118`.
- **Outbox 36424, 5 falhas de pré-condição da fixture da obra.** A classe foi introduzida pela obra em `app/ponto/tests/test_o_outbox_celula.py:808`. As cinco falham antes do consumo em `:907,956,985`. A fixture grava o instante da entrada da instância recém-criada em hora local em `:851-861`. A comparação do turno corta os offsets em `app/chamados/reconciliador.py:146-155`, idêntica na base. A diferença de representação local para UTC explica o `None` e seus quatro desdobramentos, com os valores efetivamente lidos [nao verificado]. Cura imediata na fixture, recarregando a entrada persistida antes da serialização. Em seguida, provar a baixa ancorada em `app/ponto/tests/test_o_outbox_celula.py:964-978`. O C6 atualmente preserva a pergunta de célula acusadora (`app/chamados/juizes.py:1618-1622`) e o S128 pode recusar a transição (`app/chamados/models.py:413-420,446-458`). Esse resultado após a correção da fixture está [nao verificado].

Os REDs diretamente correspondentes são `chamados.tests.test_e4c_b2_cerca_retratar`, `ponto.tests.test_fechar3_troca_escala_gate.TrocaDeEscalaNaoPrendeOChamadoTest` e `ponto.tests.test_o_outbox_celula.CobrancaIndevida36424Test`. Os arquivos de cura imediata ficam fora da pétrea, de `crons.py` e de `models/`, conforme `bin/codex_pergunta.sh:275-303,895`.

## 05/12 21:05 · sessao 66b698079419 · - · - · origem=Ronald (tmux)

- **8 TypeErrors, obra.** A base chamava `pode_executar_csf(ch)`. O HEAD exige célula, instante e janelas, e usa `motivo_dia_encerrado` com `None` para turno encerrado. Só os dois testes ainda passam `turno_encerrado`. Migrar ambos para `motivo_dia_encerrado=lambda d: None`, preservando os sete casos do executor e a comparação com a retratação para pai e destino. `d7b42e7ce:app/ponto/supra_juiz.py:579`, `app/ponto/supra_juiz.py:622`, `app/ponto/supra_juiz.py:723`, `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`.
- **1 ImportError, obra.** `julgar_colab` ganhou o import de uma função que já existia na base. O teste sem banco substitui o módulo por um dublê que só expõe `classificar_dia`. Completar o dublê mantendo a exceção deliberada do corpo e a asserção de restauração do colaborador. `d7b42e7ce:app/ponto/supra_juiz.py:561`, `d7b42e7ce:app/ponto/services/cartorio.py:990`, `app/ponto/services/cartorio.py:985`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:134`.
- **1 SimpleNamespace, obra.** A base fechava diretamente. O HEAD lê a conversa em lote antes do fecho, e o dublê de ordenação ficou sem `colaborador_id`. Isolar `ponto.supra_juiz.perguntas_que_seguram_csf` no teste, devolvendo `[]`, e exigir a segunda passada com as duas datas esperadas em ordem. `d7b42e7ce:app/ponto/services/cartorio.py:1035`, `app/ponto/services/cartorio.py:1027`, `app/ponto/supra_juiz.py:713`, `app/chamados/tests/test_o261e_f1_codex_v5.py:170`, `app/chamados/tests/test_o261e_f1_codex_v5.py:179`.
- **15 erros UTC e 1 falha Ruff, obra.** A base usava `datetime.timezone.utc`. O novo import Django local em `handle` o sombreia e explica `F401/F811`; o `lambda` introduzido no laço explica `B023`. No comando, dar nome distinto ao timezone Django usado para `.now()` e vincular `ch.colaborador_id` na criação do callback. `d7b42e7ce:app/chamados/management/commands/reconciliar_chamados.py:31`, `d7b42e7ce:app/chamados/management/commands/reconciliar_chamados.py:117`, `app/chamados/management/commands/reconciliar_chamados.py:48`, `app/chamados/management/commands/reconciliar_chamados.py:78`, `app/chamados/management/commands/reconciliar_chamados.py:90`, `app/chamados/management/commands/reconciliar_chamados.py:131`.

As curas acima ficam em testes ou no comando de gerenciamento, fora da pétrea, de `crons.py` e de `models/`. A volta de documentação tem uma restrição separada para o papel Codex construtor, pois o wrapper também veda caminhos fora de `app/` e `bin/`. `CLAUDE.md:226`, `CLAUDE.md:239`, `bin/codex_pergunta.sh:293`, `bin/codex_pergunta.sh:895`.

## 05/12 20:59 · sessao 6fb6d6965ed9 · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessão registrar somente a deleção no índice e no commit | onde: app/r.md:1  
leis lidas: LEI-AKITA 5 e selo de conduta (CLAUDE.md:22, CLAUDE.md:58), RED-CERTO (CLAUDE.md:224, CLAUDE.md:245), L-126 (app/docs/LEIS.md:147), WRAPPER-JA-2811-1840 (app/docs/PROMPTS.md:3265).

Removi `app/r.md` da cópia. O Git mostrou apenas essa deleção, sem alterações preparadas no índice, e `git diff --check` passou. O arquivo ainda consta no índice da base porque `git rm` e o commit escreveriam em `.git`, fora da permissão desta volta. (app/r.md:1, CLAUDE.md:226)

O `git ls-tree` confirmou a ausência em `main`. O `git grep` encontrou zero leitores de `app/r.md` no código de `app/`. As menções encontradas são registros em documentação ou referências a outros relatórios em comentários e docstrings. (app/docs/RELATO.md:88, app/folha/tests/test_retrato_por_que_por_dia.py:1589, app/ponto/tests/test_ramo2b_turno_que_cruza.py:3)

Mensagem para a sessão usar no commit. (CLAUDE.md:58) [nao verificado]

```text
OBRA UI-RESCISAO c1z4

LEI-AKITA: origem=app/r.md (artefato de volta no indice), testemunha=n/a, RED=n/a (remocao de artefato), quem-mais-le=0 leitores (grep r.md em app/), juizes novos=0, padrao=n/a (instrumento)

DELECAO: app/r.md nao existe em main e nenhum codigo o le.
```

RED e mutante não se aplicam à remoção do artefato. O RED Django de `turnos.py` segue com a sessão. (logs/UI-RESCISAO/final/laudo_c1z3.md:7, logs/UI-RESCISAO/final/laudo_c1z3.md:8)

## 05/12 20:59 · sessao 148d3f778158 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 1 | proximo: conciliar a diferenca de 1 celula na comp 12, empresa 2 | onde: app/chamados/services/furo_sem_canal.py:105  
leis lidas: O66-CURA-0512-1945 (`app/docs/PROMPTS.md:3550`), GRADE-E-O66-LEI-0512-2045 item 2 (`app/docs/PROMPTS.md:3551`), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (`app/docs/PROMPTS.md:2219` e `:2222`), H12 (`app/folha/export.py:54`).

### Censo A/B/C

Borda da sombra **2026-12-05T20:56:11.896558-03:00**. As referências `JSON:n` contam a partir do primeiro registro JSON fornecido. A é desligado sem batida apurável após a demissão, com cura pela porta `esta_desligado`. B é desligado com batida apurável após a demissão, caso para o DP. C reúne os demais casos do censo. `JSON:1` · `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25`.

| Comp. | Empresa | A | B | C | Sombra | c68 | Faltam | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 11 | 2 | 15 | 0 | 37 | 52 | 52 | 0 | `JSON:43` |
| 11 | 3 | 0 | 0 | 5 | 5 | 5 | 0 | `JSON:46` |
| 11 | 4 | 0 | 20 | 1 | 21 | 21 | 0 | `JSON:48` |
| **11** | **Total** | **15** | **20** | **43** | **78** | **78** | **0** | `JSON:43–49` |
| 12 | 2 | 7 | 0 | 1 | 8 | 9 | **1** | `JSON:100` |
| 12 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | `JSON:101` |
| 12 | 4 | 0 | 10 | 0 | 10 | 10 | 0 | `JSON:102` |
| **12** | **Total** | **7** | **10** | **1** | **18** | **19** | **1** | `JSON:100–103` |

Na comp. 12, o `fecha=true` da empresa 2 acompanha a soma interna `7 + 0 + 1 = 8`, com `universo=8` e `anexo=9`. O canônico confirma 18 e registra zero sem canal fora do recorte. O PK, a classe e a causa da diferença de uma célula, inclusive possível defasagem da sombra, ficam **[nao verificado]**. `JSON:100–103` · `app/chamados/services/furo_sem_canal.py:105`.

### Controles e TXT

- **RED col970, comp. 12.** As sete células de `147016` a `147028` são classe **A**, com zero batidas apuráveis após a demissão. Todas têm veredito `furo`, `no_denominador=true` e `no_numerador=true` na borda informada. `JSON:82–88` · `JSON:104–110` · `app/chamados/services/furo_sem_canal.py:82` e `:105`.
- **col510, empresa 4.** A sonda mediu **236 batidas apuráveis em 63 dias civis distintos** após **06/02/2026**. Na janela da comp. 11 foram **26 batidas em 7 dias** e, na comp. 12, **0 em 0 dias**. As **20** e **10** células classe B são contagens do O66. O aval registra 237 batidas. A causa da diferença de uma batida fica **[nao verificado]**. `JSON:60` · `JSON:115` · `app/ponto/turnos.py:2908` · `app/docs/PROMPTS.md:3551`.
- **TXT mensal do col510.** Na sombra, ambas as competências retornaram `txt_vigente=false` e `exportacao_id=null`. A prévia tem zero linhas e zero horas exportáveis para o PK nas duas. O universo do fechamento exclui o desligado com demissão anterior ao início da janela, o que explica `sem_fechamento_lido`. Se houvesse fechamento para classificar, `sai_pela_rescisao=true` o excluiria do TXT mensal. O TXT vigente em produção fica **[nao verificado]**. `JSON:59–60` · `JSON:114–115` · `app/ponto/services/fechamento.py:552` e `:676` · `app/folha/export.py:60`, `:821` e `:974`.
- **Controle 154650, comp. 12.** Sem classe (`null`), fora do censo A/B/C. A sonda encontrou a célula com `veredito=null` e ambos os indicadores `false`. O denominador exige `furo` ou `cobrado` na janela, e o numerador é um subconjunto desse denominador. A causa do `veredito=null` fica **[nao verificado]**. `JSON:111` · `app/chamados/services/furo_sem_canal.py:41`, `:82` e `:105`.

A implementação de `sonda.py` e o laudo `c69_ler/r.md` ficaram **[nao verificado]** na cópia.

## 05/12 20:57 · sessao a7a13dce5142 · RAZAO-DA-SOBRA · construtor · origem=Code

O MORDE agora retira somente o PK de B2 que a célula de Y nomeia em D, antes da primeira leitura histórica. Nas duas janelas, o teste comprova que B2 estava presente e saiu, e exige divergência nos turnos de Y. O antigo `mais=` deixou de atingir o histórico quando ele passou a ler `_vinculos`. [Teste](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/tests/test_e4_carga_paridade.py:153) [nao verificado]

- **Regra intacta:** os três testes do módulo passaram no diagnóstico em memória. [Saída](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:35) [nao verificado]
- **Mutante sem B2:** `test_regra` falhou no lote de Y. Nas duas janelas, Y perdeu o intervalo de 00:00–01:00 e a saída das 00:00 fechou o turno. X e Z deram o mesmo resultado na casca e no lote. [Saída](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:47)
- **Contra-mutante com PK errado:** B2 permaneceu na carga e as duas janelas falharam em `assertNotIn`, com «o mutante precisa retirar B2». [Saída](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:102)

O recorte Django parou na importação de `django.test`. A execução com ORM segue [nao verificado]. O diagnóstico usou dublês de Django e dos modelos, com carga, casca e pareador reais. [Registro e roteiro](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:14)

O commit ficou pendente porque o wrapper rejeita mudança de HEAD durante a volta do construtor. O índice está sem alterações. A mensagem para `-F` e o relato estão prontos. [Guarda do wrapper](/home/ronald/wt-codex-razao-da-sobra-183024/bin/codex_pergunta.sh:353) · [msg_c35.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c35.txt:1) · [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:1) [nao verificado]

## 05/12 20:53 · sessao 673dace39957 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: rodar o censo A/B/C e provar a relavra de 147016 com o O66 antes e depois | onde: app/ponto/services/cartorio.py:1506, app/ponto/supra_juiz.py:326  
leis lidas: LEI-DESLIGADO-NAO-TRAVA, DESLIGAR-LIQUIDA-TUDO, GRADE-E-O66-LEI-0512-2045 item 2, O66-CURA-0512-1945, L-002, L-020, L-021, L-061, L-085, L-092, L-099, L-113, L-121 e PARADA item 2. [app/docs/PROMPTS.md:2219] [app/docs/PROMPTS.md:2222] [app/docs/PROMPTS.md:3550] [app/docs/PROMPTS.md:3551] [app/docs/LEIS.md:60] [app/docs/LEIS.md:71] [app/docs/LEIS.md:72] [app/docs/LEIS.md:95] [app/docs/LEIS.md:117] [app/docs/LEIS.md:125] [app/docs/LEIS.md:122] [app/docs/LEIS.md:155] [app/docs/LEIS.md:142] [CLAUDE.md:170]

## 1. Juiz e leitores

`core/juizes.py` declara `colaboradores.services.desligamento.esta_desligado(colaborador=None, *, lote=None, filtro=False, relacao='')`. O predicado é `situacao == 'desligado'` sobre o estado cadastral lido. Por objeto, devolve `bool`. Por mapa de chave para situação, devolve o conjunto de chaves. Por lote de PKs, consulta `Colaborador` e devolve o conjunto de PKs. Por `QuerySet`, devolve o conjunto filtrado como `QuerySet`. `filtro=True` devolve um `Q`, com prefixo `relacao` se fornecido. O universo é o cadastro de colaboradores, inclusive o estado de um objeto em memória. A assinatura não recebe dia. Para aplicar o aval a um dia, a condição é juiz verdadeiro **e** `dia > data_demissao`, com data de demissão preenchida. O próprio dia da demissão fica fora desse recorte. [app/core/juizes.py:280] [app/colaboradores/services/desligamento.py:25] [app/docs/PROMPTS.md:3551]

No caminho direto do O66, `medir` seleciona `furo` e `cobrado` na janela de cada empresa ativa e consulta a porta real de `CargaDaTarefa.tarefa`. A tarefa lê `grade_da_celula`, que toma `fora_vinculo` após a data de demissão pela comparação de datas. O corpo da tarefa sai desse ramo sem instâncias. A carga ainda pode oferecer uma ação DP de retenção a partir da célula, e o O66 só considera que existe canal quando a porta devolve `rota`. Nenhum desses pontos consulta `esta_desligado` diretamente. [app/chamados/services/furo_sem_canal.py:41] [app/chamados/services/furo_sem_canal.py:64] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:96] [app/escala/services/leitor_celula.py:389] [app/chamados/services/tarefa_do_dia.py:224] [app/chamados/services/tarefa_do_dia.py:691] [app/chamados/services/tarefa_do_dia.py:725] [app/chamados/services/tarefa_do_dia.py:779] [app/folha/portas_retencao.py:77]

O cartório já consulta o juiz nas duas guardas de **emissão**, a de furo e a de furo parcial. Na folha, `motivos_retencao_celula` e `informativo_rescisao` já o consultam para decidir se o dia pertence à retenção ou ao informativo da rescisão. [app/ponto/services/cartorio.py:1803] [app/ponto/services/cartorio.py:1869] [app/folha/export.py:1329] [app/folha/export.py:1347]

## 2. Origem, porta da cura e RED

**O furo nasce no julgamento normal do cartório.** `_julgar_colab_corpo` monta a grade de julgamento com as batidas apuráveis. Nessa grade, a geradora ainda responde pelo dia se sua vigência o cobre. O carregador `cadastro_do_dia` só considera a demissão no ramo em que o vínculo é `None`. Com geradora vigente, dia de trabalho previsto, turno encerrado e ausência de batida, o julgamento pode produzir `FURO_SEM_COBRANCA` sem consultar `esta_desligado`. A lavra deriva `furo` desse código e o persiste. A guarda de emissão do desligado atua depois da classificação e deixa o código de furo chegar à lavra. Assim, o O66 recebe uma célula acusadora enquanto a tarefa recebe `fora_vinculo`. [app/ponto/services/cartorio.py:1201] [app/escala/utils.py:1349] [app/escala/utils.py:2138] [app/escala/alimentacao.py:281] [app/ponto/supra_juiz.py:194] [app/ponto/supra_juiz.py:326] [app/ponto/supra_juiz.py:380] [app/ponto/services/cartorio.py:1506] [app/ponto/services/cartorio.py:1803] [app/ponto/services/cartorio.py:1912] [app/escala/models.py:1622] [app/ponto/portas/celula.py:1235]

**Sítio da cura.** No ramo normal de `_julgar_colab_corpo`, alimentar o portão de furo sem batida em `classificar_dia` com a condição do aval, usando o juiz existente, a data estritamente posterior e a inexistência de qualquer `batidas_apuraveis` desde a meia-noite local seguinte à demissão. Usar a mesma condição no caminho que promove a `cobrado` quando há fio vivo, para a classe A também sair desse ramo se ele ocorrer. A projeção do veredito em curso e a persistência seguem pela mesma porta, `julgar_celula` → `CelulaDia.lavrar_veredito` → `ponto.portas.celula.lavrar_veredito`. Para uma célula de cartório cujo único protesto é `FURO_SEM_COBRANCA` e sem fio de cobrança, a saída esperada pela derivação existente é `concorde`. [app/docs/PROMPTS.md:3551] [app/ponto/turnos.py:2908] [app/ponto/supra_juiz.py:326] [app/ponto/services/cartorio.py:1506] [app/ponto/services/cartorio.py:1545] [app/ponto/services/cartorio.py:2082] [app/escala/models.py:1635] [app/escala/models.py:1832] [app/ponto/portas/celula.py:1024]

O escopo é a exigibilidade na lavra normal da classe A em competência aberta, sob a guarda de célula que lê entrega vigente e holerite publicado. A relavra do passivo precisa ser dirigida aos dias elegíveis, pois a impressão igual pode pular a célula. Para o caminho recorrente, o insumo da cura tem de participar da impressão de julgamento, inclusive quando uma batida posterior muda A para B ou uma retratação muda B para A. O aval reserva vínculo e demissão ao DP e preserva batidas, exportadas, o ramo `nunca_bateu`, o julgamento de `discordante` e o residual `cobrar`. [app/folha/export.py:702] [app/ponto/services/cartorio.py:491] [app/ponto/services/cartorio.py:531] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:1242] [app/ponto/supra_juiz.py:513] [app/chamados/services/tarefa_do_dia.py:832] [app/docs/PROMPTS.md:3550] [app/docs/PROMPTS.md:3551] [CLAUDE.md:170] [nao verificado]

**Quem mais lê.** O mesmo corpo do cartório é chamado pelo lote `processar_cartorio` e pelo julgamento avulso que os sinais acionam. `classificar_dia` também é chamado pelo ramo `nunca_bateu`, por `emitir_furo_retroativo` e pelo comando `supra_juiz`. Este último usa a classificação para o placar e lê o veredito lavrado para a escrita. A fábrica de perguntas lê o veredito da célula, e a premissa e a ressuscitação leem a projeção do julgamento em curso. São leitores a conferir no RED junto com o O66. [app/ponto/management/commands/processar_cartorio.py:65] [app/ponto/signals.py:97] [app/ponto/services/cartorio.py:1301] [app/ponto/management/commands/emitir_furo_retroativo.py:101] [app/ponto/management/commands/supra_juiz.py:223] [app/ponto/management/commands/supra_juiz.py:239] [app/chamados/services/fabrica_da_celula.py:120] [app/chamados/juizes.py:471]

**RED de 970.** Usar a célula **147016**, de **21/11/2026**, empresa **2**, na janela real da empresa. O anexo relata geradora **1444** vigente, demissão em **18/10/2026**, `furo` com `FURO_SEM_COBRANCA` e tarefa sem rota para o caso. O aval informa zero batidas após a demissão. **Antes**, exigir `no_denominador=true`, `no_numerador=true` e classe A na captura do `medir` real. **Depois**, exigir `no_denominador=false` e `no_numerador=false` para o mesmo dia, por saída de `furo`/`cobrado` na célula. A sonda imprime os sete IDs do anexo e o controle **154650**, observado na comp. 12 com `cobrado`, sem rota e dentro do numerador. A execução da nova sonda, o resultado pós-cura e o delta financeiro estão [nao verificado]. [app/docs/PROMPTS.md:3551] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:105] [Anexo raspado `dia_alvo_a` e `controle_154650`]

## 3. Base disponível e prova do TXT

| Comp. de 2026 | Sem canal por empresa 2 / 3 / 4 | Sem canal / universo do contador |
|---|---:|---:|
| 11 | 52 / 5 / 21 | 78 / 1.368 |
| 12 | 9 / 0 / 10 | 19 / 893 |

Os totais são os da c68. As classes daquela sonda usavam outros critérios. O A/B/C pedido aqui, o total de batidas **apuráveis** de 510 e a quantidade de dias distintos dessas batidas estão [nao verificado]. O aval informa **237 batidas** após **06/02** para **510**, empresa **4**, e destina o caso ao DP para tratar a readmissão. A sonda conta os dias das marcações em data civil local e lê as horas lavradas no eixo do dia do turno. [Anexo raspado `conferencia_empresa` e `conferencia_competencia`] [app/docs/PROMPTS.md:3551] [app/ponto/turnos.py:2908] [app/ponto/models.py:318] [app/docs/LEIS.md:117]

**TXT mensal de 510.** Com o estado desligado e a demissão em **06/02/2026** informados no aval, o universo do fechamento lido exclui 510 nas duas competências, porque a demissão antecede o início das duas janelas. Se houver fechamento disponível para classificação, `sai_pela_rescisao` dá `fora / rescisao_modulo_proprio` porque a data antecede o fim da janela. Pelas duas portas, a previsão é zero linhas e zero horas de 510 no TXT mensal atual. O anexo informa zero exportações vigentes nos seis pares. O conteúdo de eventual TXT histórico e o que saiu pelo módulo de rescisão estão [nao verificado]. [app/docs/PROMPTS.md:3551] [app/ponto/janelas.py:21] [app/ponto/services/fechamento.py:550] [app/folha/export.py:54] [app/folha/export.py:974] [Anexo raspado `exportacao_guarda`]

A sonda usa `recalcular_fechamento_mes(somente_leitura=True)`, `folha.export.classificar_export` e `folha.export.montar_linhas_export`, a sequência do gerador mensal. Para o arquivo entregue, lê `competencia_entregue(registro=True).conteudo` por `vigia_txt._desmontar`, que chama `folha.export.partes_da_linha`. A data explícita no TXT é de falta. As horas são rubricas mensais, então uma linha mensal presente deixa a atribuição das horas a um dia como `null`. A consulta ao vigente é pela matrícula atual quando ela é válida e única, sem imprimi-la. A sonda foi conferida sintaticamente em memória. Execução com ORM e dados de produção [nao verificado]. [app/folha/views.py:215] [app/folha/views.py:276] [app/ponto/services/fechamento.py:605] [app/ponto/services/fechamento.py:672] [app/folha/export.py:224] [app/folha/export.py:661] [app/folha/models.py:86] [app/folha/services/vigia_txt.py:53] [bin/codex_pergunta.sh:872] [bin/sonda_leitura.sh:235]

```python
import json
import logging
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection
from django.utils import timezone

from chamados.services import furo_sem_canal
from chamados.services import tarefa_do_dia as servico_tarefa
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from colaboradores.services.desligamento import esta_desligado
from escala.models import CelulaDia
from folha import export
from folha.models import EmpresaIntegracao
from folha.services.vigia_txt import _desmontar
from ponto.models import DiaPago
from ponto.services.fechamento import GUARDA_COMPETENCIA, recalcular_fechamento_mes
from ponto.turnos import batidas_apuraveis


ANO = 2026
MESES = (11, 12)
EMPRESAS = (2, 3, 4)
BASE = {11: (52, 5, 21), 12: (9, 0, 10)}
RED_970 = (147016, 147018, 147020, 147022, 147024, 147026, 147028)
CONTROLE_154650 = 154650


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), sort_keys=True))


def numero_dia(dia):
    return int(dia.strftime("%Y%m%d")) if dia is not None else None


@lru_cache(maxsize=None)
def batidas_pos_demissao(cid, demissao):
    # ponto/turnos.py:2908,2933. Eixo civil local, sem teto de competencia.
    inicio = timezone.make_aware(datetime.combine(demissao + timedelta(days=1), time.min))
    instantes = batidas_apuraveis(cid, ini=inicio).values_list("timestamp", flat=True)
    return Counter(timezone.localdate(ts) for ts in instantes.iterator())


def medir_com_tarefas(mes, agora):
    lidas, sem_canal = set(), {}
    porta_real = servico_tarefa.porta_da_tarefa

    def observar(tarefa):
        porta = porta_real(tarefa)
        par = tarefa["colaborador_id"], tarefa["dia_do_turno"]
        if par in lidas:
            raise RuntimeError("O66 repetiu colaborador-dia.")
        lidas.add(par)
        if not (porta or {}).get("rota"):
            sem_canal[par] = tarefa
        return porta

    # chamados/services/furo_sem_canal.py:51,96,105. O import acontece em medir.
    with patch.object(servico_tarefa, "porta_da_tarefa", observar):
        oficial = furo_sem_canal.medir(mes, ANO, agora=agora)
    if (len(lidas), len(sem_canal)) != (oficial.get("universo", 0), oficial["total"]):
        raise RuntimeError("Captura e contador O66 divergiram.")
    return lidas, sem_canal, oficial


def censo(mes, agora, controles):
    lidas, sem_canal, oficial = medir_com_tarefas(mes, agora)
    empresas = dict(Colaborador.objects.filter(pk__in={cid for cid, _ in lidas})
                    .values_list("pk", "empresa_id"))
    cobraveis = Counter(empresas[cid] for cid, _ in lidas)
    tarefas = {par: t for par, t in sem_canal.items() if empresas[par[0]] in EMPRESAS}
    celulas = {}
    if tarefas:
        datas = [dia for _, dia in tarefas]
        celulas = {
            (cel.colaborador_id, cel.data): cel
            for cel in CelulaDia.objects.select_related("colaborador").filter(
                colaborador_id__in={cid for cid, _ in tarefas},
                data__range=(min(datas), max(datas)),
                veredito__in=furo_sem_canal.VEREDITOS_QUE_COBRAM,
            )
            if (cel.colaborador_id, cel.data) in tarefas
        }
    if celulas.keys() != tarefas.keys():
        raise RuntimeError("Celulas do numerador O66 divergiram da captura.")

    classes = {eid: Counter(A=0, B=0, C=0) for eid in EMPRESAS}
    assinaturas = {eid: defaultdict(list) for eid in EMPRESAS}
    dias_b = defaultdict(set)
    por_pk = {}
    for par, cel in sorted(celulas.items(), key=lambda item: item[1].pk):
        col = cel.colaborador
        razao = tarefas[par]["razao"]
        demissao = col.data_demissao
        classe = "C"
        if esta_desligado(col) and demissao is not None and cel.data > demissao:
            batidas = batidas_pos_demissao(col.pk, demissao)
            classe = "B" if batidas else "A"
            if classe == "B":
                dias_b[(col.empresa_id, col.pk)].add(cel.data)
            emitir("item", ano=ANO, competencia=mes, empresa=col.empresa_id,
                   colaborador=col.pk, celula=cel.pk, dia=numero_dia(cel.data),
                   classe=classe, tarefa_razao=razao,
                   batidas_pos_demissao=sum(batidas.values()), dias_pos_demissao=len(batidas),
                   batidas_no_dia_civil=batidas[cel.data],
                   minutos_realizados_ata=(cel.ata or {}).get("minutos_realizados"))
        if classe == "C":
            assinatura = (razao, cel.origem, cel.veredito, tuple(sorted(cel.protestos or ())))
            assinaturas[col.empresa_id][assinatura].append(cel.pk)
        classes[col.empresa_id][classe] += 1
        por_pk[cel.pk] = classe

    universo = Counter(empresas[cid] for cid, _ in tarefas)
    for eid, base in zip(EMPRESAS, BASE[mes]):
        for (razao, origem, veredito, protestos), ids in sorted(assinaturas[eid].items()):
            emitir("assinatura_C", ano=ANO, competencia=mes, empresa=eid, tarefa_razao=razao,
                   origem=origem, veredito=veredito, protestos=protestos, total=len(ids), celulas=ids)
        totals = classes[eid]
        fecha = sum(totals.values()) == universo[eid]
        emitir("conferencia", ano=ANO, competencia=mes, empresa=eid,
               universo=universo[eid], universo_cobravel=cobraveis[eid], anexo=base,
               fecha=fecha, **totals)
        if not fecha:
            raise RuntimeError("A+B+C divergiu do numerador da empresa.")
    emitir("canonico", ano=ANO, competencia=mes, total=oficial["total"],
           universo_cobravel=oficial.get("universo", 0), universo_recorte=len(tarefas),
           sem_canal_fora_do_recorte=oficial["total"] - len(tarefas))

    ids = RED_970 + ((CONTROLE_154650,) if mes == 12 else ())
    for pk in ids:
        cel = controles.get(pk)
        par = (cel.colaborador_id, cel.data) if cel is not None else None
        emitir("controle", ano=ANO, competencia=mes, celula=pk, encontrada=cel is not None,
               colaborador=None if cel is None else cel.colaborador_id,
               veredito=None if cel is None else cel.veredito,
               no_denominador=par in lidas, no_numerador=pk in por_pk, classe=por_pk.get(pk))
    return dias_b


def ler_linhas(linhas, matricula):
    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        return None
    rubricas = {int(rub): valor for (mat, rub), valor in valores.items() if mat == matricula}
    faltas = {int(d) for (mat, _), dias in datas.items() if mat == matricula for d in dias}
    return rubricas, faltas


def ler_dia_no_txt(leitura, dia):
    if leitura is None:
        return None
    rubricas, faltas = leitura
    return dict(data_de_falta=dia in faltas, horas_do_dia=None if rubricas else False)


def diagnosticar_txt(mes, empresa, colabs, dias_b, agora, entregue):
    # folha/views.py:215,220,276. Mesmo leitor e mesmo montador, com escopo de PKs.
    fechamentos = recalcular_fechamento_mes(
        mes, ANO, empresa_id=empresa.pk, colaborador_ids=sorted(colabs),
        somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    )
    itens = {
        item["colaborador_id"]: item
        for item in export.classificar_export(empresa, mes, ANO, fechamentos=list(fechamentos.values()))
    }
    integrado = EmpresaIntegracao.objects.filter(empresa=empresa, sistema="dominio", ativo=True).exists()
    matriculas = Counter((codigo or "").strip().zfill(10) for codigo in
                         Colaborador.objects.filter(empresa=empresa).values_list("codigo_dominio", flat=True))
    inicio, fim = export.janela_competencia(empresa, mes, ANO)
    for cid, col in sorted(colabs.items()):
        item = itens.get(cid)
        previa, vigente = None, None
        codigo = (col.codigo_dominio or "").strip()
        mat = codigo.zfill(10)
        if integrado:
            linhas, _ = export.montar_linhas_export(
                empresa, mes, ANO, itens=[item] if item is not None else [],
                fechamentos=[fechamentos[cid]] if cid in fechamentos else [],
            )
            previa = ler_linhas(linhas, mat)
        if (entregue is not None and (entregue.conteudo or not entregue.total_linhas)
                and codigo_dominio_e_numerico(codigo) and len(mat) == 10 and matriculas[mat] == 1):
            vigente = ler_linhas(entregue.conteudo.splitlines(), mat)

        demissao = col.data_demissao
        pos = batidas_pos_demissao(cid, demissao) if demissao is not None else None
        na_janela = {dia: n for dia, n in (pos or {}).items() if inicio <= dia <= fim}
        dias = set(na_janela) | dias_b.get((empresa.pk, cid), set())
        pagos = {
            linha.data: linha for linha in DiaPago.objects.filter(
                colaborador_id=cid, ano=ANO, mes=mes, tipo=DiaPago.TIPO_DIA,
                versao="motor", data__in=dias,
            )
        }
        emitir("DP_TXT", ano=ANO, competencia=mes, empresa=empresa.pk, colaborador=cid,
               esta_desligado=esta_desligado(col), demissao=numero_dia(demissao),
               batidas_pos_demissao=None if pos is None else sum(pos.values()),
               dias_pos_demissao=None if pos is None else len(pos),
               batidas_civis_na_janela=sum(na_janela.values()), dias_civis_na_janela=len(na_janela),
               dias_O66_B=len(dias_b.get((empresa.pk, cid), ())),
               status_export_lido="sem_fechamento_lido" if item is None else item["status"],
               motivo_export_lido=None i

[truncado em 20000 de 22267 caracteres]

_10774 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
