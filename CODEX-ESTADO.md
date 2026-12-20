# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:29** · publicado em **20/12/2026 15:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 20/12 15:21 · sessao 545eb4c4f214 · - · - · origem=Ronald (tmux)

Entreguei ao agente principal as portas de cadastro, vínculo, comandos e serviços públicos com respectivas referências.

As inversões confirmadas incluem:

- **Vínculo → Empresa → Colaborador**, na regeneração quando existe cobrança viva, contra **Colaborador → Vínculo** no desligamento. `vinculo.py:313,358`, `ponto/portas/celula.py:267-280`, `desligamento.py:158,232`.
- **Vínculo → CelulaDia → Colaborador**, na recusa do aceite de escala. `chamados/services/acoes_chamado.py:142-155`, `vinculo.py:1056-1062`.
- **Colaborador → Empresa**, no comando `normalizar_identificadores.py:106-112`, contra **Empresa → Colaborador**, em `ponto/portas/celula.py:277-279`.
- **Posto → Colaborador → Disputa → Chamado → Pergunta**, pela revalidação disparada após salvar posto em transação. `estrutura.py:66-78`, `signals.py:71-82`, `chamados/models.py:2516-2525`.

A coexistência efetiva dessas transações em produção, a distribuição dos bloqueios e os prejuízos financeiros são [nao verificado]. A leitura não alterou arquivos.

## 20/12 15:21 · sessao 6aacef5b482a · - · - · origem=Ronald (tmux)

Escopo de `app/escala/` entregue ao agente principal, incluindo os escritores de folgas, templates, vínculos automáticos, réguas, propostas e feriados, com as referências das travas transitivas.

Inversões estruturais verificadas:

- Plano de Folgas adquire Empresa → Colaborador → Vínculo, enquanto a materialização da foto pode adquirir Vínculo → Empresa → Colaborador quando há cobrança viva. `app/escala/views_plano_folgas.py:119-124`, `app/escala/folgas.py:173-176`, `app/ponto/portas/celula.py:267-279`.
- A regeneração futura adquire CelulaDia antes de eventual trava de Colaborador pela renovação do contexto de chamado órfão. A edição humana adquire Colaborador antes de CelulaDia. `app/ponto/services/cadastro_futuro.py:30-33`, `app/ponto/management/commands/gerar_celulas.py:252-264`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-541`, `app/ponto/portas/celula.py:727-737`. A existência de cobrança futura que satisfaça esse caminho em produção é [nao verificado].

A simultaneidade efetiva, incidência de bloqueios por porta e consequências financeiras em produção são [nao verificado].

Nenhuma escrita realizada. Inventário das janelas lidas e arquivos pendentes enviado ao agente principal.

## 20/12 15:21 · sessao bde2294316ca · - · - · origem=Ronald (tmux)

13/12 — 45 laudos examinados. Classificação pela evidência do anexo x_2, cuja numeração original está [nao verificado].

- 16 laudos com causa transacional ou concorrente demonstrada.
- 15 defeitos distintos, sendo 9 de ordem invertida, 3 de efeito fora da transação e 3 de atomicidade.
- 8 defeitos exigem ordenação entre entidades. O nono exige ordenar colaboradores por PK.
- 4 defeitos potencialmente evitáveis por veto de `exigir_colaboradores_travados`, 10 que a guarda não resolve e 1 insuficientemente documentado.
- 12 laudos de menção ou outro defeito, 14 de infraestrutura e 3 com evidência insuficiente.

O inventário individual, referências, deduplicação e ressalvas sobre as versões foram encaminhados ao agente principal.

## 20/12 15:21 · sessao f249f16122f8 · - · - · origem=Ronald (tmux)

Folha concluída em leitura. As portas com travas de entidades do escopo e suas dependências foram encaminhadas ao agente principal.

- A geração do TXT adquire Empresa e depois escreve FechamentoMensal. A decisão de aprovação e os dados cadastrais são lidos antes do UPDATE do mensal (`app/folha/views.py:145-243`, `app/folha/export.py:612-618`, `app/ponto/services/fechamento.py:1621-1630`).
- O pré-fechamento escreve Pauta antes de ContadorPauta, ordem inversa à do agrupador de recusas dos chamados (`app/folha/management/commands/pre_fechamento.py:85-113`, `app/pautas/services.py:278-299,390-395`, `app/chamados/services/fecho_runtime.py:130-142`). O conflito efetivo sobre uma mesma linha de Pauta e sua ocorrência em produção são [nao verificado].
- O código também contém escritores indiretos com FK para Empresa, incluindo integração, rubricas, exportação e retrato (`app/folha/models.py:50-54,77,233,343-345`).

Dados de bloqueios e dinheiro efetivamente afetado por cada porta em produção permanecem [nao verificado].

## 20/12 15:20 · sessao 34161990c5ca · - · - · origem=Ronald (tmux)

Classificação de 17 a 14/12: **58 laudos**, sendo 18 com causa demonstrável de concorrência ou fronteira transacional, 17 de infraestrutura e 23 com mera menção, defeito de outra natureza ou evidência insuficiente [nao verificado].

Identifiquei 19 defeitos nos 18 laudos, antes da deduplicação com os laudos de 13/12. Distribuição:

- Ordem invertida: 4.
- Cadastro ou estado anterior à trava: 4.
- Efeito fora da transação: 2.
- Trava ausente: 5.
- Outra causa concorrente ou transacional: 4.

A guarda poderia impedir um caso de escrita sem Colaborador travado. Nos outros 18, sua utilização isolada não assegura a cura. A guarda verifica o conjunto registrado na transação, conforme `app/chamados/services/trava_do_colaborador.py:92-100`. Doze defeitos envolvem ordem entre entidades ou proteção compartilhada.

Confirmações relevantes no hash:

- Invalidação do fechamento e previsto continua com corrida entre consulta da guarda e `UPDATE`. `app/ponto/services/fechamento.py:2007-2079`.
- Os ciclos do admin de Justificativa são específicos da candidata. O admin atual é somente leitura. `app/ponto/admin.py:19-23`, `app/core/admin.py:59-66`.
- Passivo validado continua adquirindo Colaborador antes da REGEN, cujo regenerador pode pedir Empresa. `app/chamados/services/passivo_validado.py:430-449`, `:544-551`, `app/ponto/portas/celula.py:272-278`.
- O espelho de férias agora adquire os donos. `app/ponto/services/ausencia.py:1618-1622`.
- Aprovação, reabertura e restauração do fechamento continuam sem adquirir a trava de Empresa nas próprias portas. `app/ponto/services/fechamento.py:1621-1676`, `:1738-1751`.

Inventário individual e referências enviados ao agente principal. Nenhuma escrita ou consulta à produção executada.

## 20/12 15:17 · sessao 3d0b048bb129 · O38 · construtor · origem=Code

RESUMO: achado 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/chamados/services/validacao.py:1262

## Entrega

D1–D8 implementadas nos nove arquivos autorizados. A checagem de sintaxe dos sete arquivos Python passou, assim como `git diff --check`. [nao verificado]

Suíte, execução dos REDs, morte dos mutantes e comportamento em produção [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| D1 | Retorno por PK em `desfechos`, incluindo o par. A chave adicional `validacoes` transporta a identidade do ato de validação. `app/chamados/services/validacao.py:711,834,905,985` |
| D2 | Agrupamento pelo dono do erro e pela tradução da causa própria. Erros sem dono continuam contabilizados. `app/chamados/services/validacao.py:994` |
| D3 | Mensagem própria e erros das irmãs disponíveis separadamente para os agregadores. Detalhe e fio recebem também o aviso nos retornos recusados. `app/chamados/services/acoes_disputa.py:34` |
| D4 | Seleção original conservada e releitura final sob trava. A composta, C6 e L-130 determinam o recibo, incluindo a exclusão da validação desfeita ou substituída por outro ato. `app/chamados/views_cobrar.py:209,239` |
| D5 | Contagem compartilhada com o inline. Irmã validada pelo par entra na contagem. `avisos` é opcional e tem três leitores. `app/chamados/services/validacao.py:1262,1339,1373`, `app/chamados/views_cobrar.py:306`, `app/templates/chamados/partials/_lote_preview.html:10`, `app/core/views_ia.py:206` |
| D6 | Um toast apresenta contagem, avisos consolidados e motivos próprios. `app/templates/chamados/partials/_lista_chamados.html:170` |
| D7 | A reprovação informa que a materialização foi desfeita, formulação válida para criação e reaproveitamento. `app/chamados/services/materializacao.py:609` |
| D8 | Conferência por porta abaixo. |

Para distinguir outro ato realizado no mesmo instante, utilizei a PK da linha devolvida pelo escritor e a fonte SQL existente da validação vigente. A decisão sobre a permanência da validação continua sendo da composta. `app/chamados/services/validacao.py:184,1248,1262`, `app/chamados/models.py:4182,5150`.

### Compatibilidade D6

- **Página da base com recibo novo:** apresenta a contagem corrigida e os avisos consolidados pelo handler já carregado. `app/templates/chamados/partials/_lista_chamados.html:156,168`.
- **Página nova com recibo antigo:** apresenta contagem e motivos disponíveis. Uma entrada sem `desfecho` recebe aviso amarelo. Há controle específico desse comportamento em `app/chamados/tests/test_validar_diz_o_desfecho.py:538`.
- Coexistência efetiva durante publicação e comportamento de páginas de versões anteriores à base [nao verificado].

### D7 — leitores da frase

O catálogo traduz tanto a frase antiga quanto a nova pelo ramo `OUTRO`, preservando o texto original. A busca textual encontrou as asserções existentes pelo prefixo `o juiz pos-plantio reprovou`, que foi conservado. `app/chamados/catalogo/recusa.py:95`, `app/chamados/tests/test_validar_diz_o_desfecho.py:579`.

O cartão, o modal e o explicador apresentam o motivo persistido. O padrão de `flip_auto` procura a identificação da batida vizinha. `app/templates/chamados/partials/_card_atendimento.html:197`, `app/templates/chamados/partials/modal_fio.html:238`, `app/chamados/services/explicador.py:120`, `app/ponto/services/flip_auto.py:139`.

A existência de registros históricos com essa frase em produção [nao verificado].

### D8 — releitura sob trava

| Porta | Conferência |
|---|---|
| Validação individual, detalhe e fio | A pergunta e a irmã são reconferidas sob a trava do plantio. `app/chamados/services/validacao.py:775`, `app/chamados/services/materializacao.py:2372` |
| Aceite de folga | Executado dentro da trava da validação individual. O caminho de declaração reconfere a admissão na escrita. `app/chamados/services/validacao.py:561,601`, `app/ponto/services/declarar_dia.py:160` |
| Par | Carimbo da irmã e materialização dentro do savepoint, sob o escopo de trava confirmado. `app/chamados/services/validacao.py:690,859` |
| Inline | Reeleição da disputa e reconferência da pergunta antes da ação. A autorização de área continua na entrada da porta. `app/chamados/views_cobrar.py:157,222,226` |
| Lote JSON, prévia e IA | Releitura da pergunta, validação vigente e classe A sob a trava do colaborador. `app/chamados/services/validacao.py:1332`, `app/chamados/views_cobrar.py:299,427`, `app/core/views_ia.py:181` |
| Recusa da materialização | O materializador rele a pergunta sob a trava existente e o escritor reconfere os campos da recusa antes do save. `app/chamados/services/materializacao.py:2506,1926,1932` |

## RED-CERTO

Motivos esperados das falhas sobre a BASE. Resultados efetivos [nao verificado].

| Teste | Falha esperada sobre a BASE | [nao verificado]
|---|---|
| T1 — `test_RED_o38_inline_conta_as_duas_metades_do_par` | Duas batidas e duas validações, porém `validadas=1`. `app/chamados/tests/test_bug_par_projetado.py:164` |
| T2 — `test_RED_o38_lote_conta_as_duas_metades_na_classe_a` | A segunda metade fica fora da contagem. O teste exige classe A real para ambas antes do POST. `app/chamados/tests/test_bug_par_projetado.py:173` |
| T3 — `test_RED_o38_inline_reune_a_mesma_irma_no_recibo_e_toast` | A mesma dona e sua causa aparecem repetidas no recibo e no JavaScript real. `app/chamados/tests/test_validar_diz_o_desfecho.py:387` |
| T4 — `test_RED_o38_inline_rele_a_validacao_desfeita_entre_itens` | Contagem e lista acumuladas conservam a âncora reaberta. O segundo subcaso exige distinguir outro ato no mesmo instante. `app/chamados/tests/test_validar_diz_o_desfecho.py:406` |
| T5 — `test_RED_o38_cada_irma_tem_a_propria_causa_em_todas_as_cascas` | Causa da primeira irmã atribuída à segunda ou avisos ausentes. Exercita inline, lote JSON, prévia, chat, detalhe e fio. `app/chamados/tests/test_validar_diz_o_desfecho.py:473` |
| T5 — agrupamento | A BASE aplica a primeira causa ao conjunto inteiro. `app/chamados/tests/test_validar_diz_o_desfecho.py:524` |
| T6 — `test_RED_o38_controle_sem_irma_preserva_recibos_e_textos` | O controle do serviço encontra `desfechos` ausente. Os demais subcasos exigem os recibos e textos anteriores. `app/chamados/tests/test_validar_diz_o_desfecho.py:538` |
| T7 — `test_RED_o38_reprovacao_descreve_o_ato_criado_ou_reaproveitado` | A frase antiga presume criação. Exercita os dois caminhos com reprovação forçada do juiz. `app/chamados/tests/test_validar_diz_o_desfecho.py:579` |

A fixture do par possui marcos S às 01:00 e E às 02:00, com batidas preexistentes às 18:30 e 06:30. A janela de conflito do lote é de 60 minutos. T2 exige que o classificador real confirme as duas referências. `app/chamados/tests/test_bug_par_projetado.py:69,77,88,177`, `app/chamados/services/validacao.py:1412,1490`. Admissibilidade executada [nao verificado].

As asserções de listas vazias do teste que motivou a parada anterior foram preservadas e acompanhadas de uma asserção do novo aviso. `app/chamados/tests/test_validar_diz_o_desfecho.py:203`.

## Mutantes propostos

Patches independentes, sobre a cura, aplicáveis a partir da raiz da cópia. Execução [nao verificado].

**M1 — T1.** Apaga a atribuição da validação à metade indireta. `app/chamados/services/validacao.py:714`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -713,3 +713,3 @@
     if validacoes is not None and ato_irma is not None:
-        validacoes[q.pk] = ato_irma
+        pass
     return q
```

**M1b — D1, mapa do par.** Retira do mapa o desfecho da outra metade, cobrado em `app/chamados/tests/test_bug_par_projetado.py:149`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -711,3 +711,3 @@
     if desfechos is not None:
-        desfechos.update(resultado.desfechos)
+        desfechos[perg.pk] = resultado.desfechos[perg.pk]
     if validacoes is not None and ato_irma is not None:
```

**M2 — T2.** Faz o lote perder a metade validada pelo par ao encontrar sua validação vigente. `app/chamados/services/validacao.py:1341`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1339,6 +1339,7 @@
                 # A segunda metade do par já pode ter sido validada por este
                 # clique. A leitura final decide de quem é o ato vigente.
                 motivos_recusa[ref] = 'Ja validada.'
+                recibos.pop(ref, None)
                 continue
             if classe_do_lote(perg)[0] != LOTE_A:
                 motivos_recusa[ref] = _motivo_fora_de_a()
```

**M3 — T3.** Elimina a deduplicação pelo dono. `app/chamados/services/validacao.py:1003`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1002,4 +1002,2 @@
         dono = dono_do_erro(erro)
-        if dono is not None and dono in donos:
-            continue
         donos.add(dono)
```

**M4 — T4.** Conserva no recibo o ato cuja validação foi desfeita. `app/chamados/services/validacao.py:1271`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1270,3 +1270,3 @@
         vigente = DecisaoPergunta.composta(perg).validada_em
-        if vigente is not None and (ato is None or ato == (perg.ato_validacao_do_recibo, vigente)):
+        if True:
             ficou[perg.pk] = (desfecho, motivo)
```

**M4b — T4, outro ato.** Apaga a conferência de autoria do ato vigente. `app/chamados/services/validacao.py:1271`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1270,3 +1270,3 @@
         vigente = DecisaoPergunta.composta(perg).validada_em
-        if vigente is not None and (ato is None or ato == (perg.ato_validacao_do_recibo, vigente)):
+        if vigente is not None:
             ficou[perg.pk] = (desfecho, motivo)
```

**M5 — T5.** Volta a traduzir todas as irmãs pela primeira causa. `app/chamados/services/validacao.py:1006`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1005,3 +1005,3 @@
         donos.add(dono)
-        cod, txt, acao = traduzir_recusa(erro)
+        cod, txt, acao = traduzir_recusa(irmas[0])
         chave = (cod, txt, acao)
```

**M5b — T5, principal recusada.** Oculta as irmãs no detalhe e no fio. `app/chamados/services/acoes_disputa.py:35`.

```diff
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -34,3 +34,3 @@
     def responder(tipo, msg):
-        irmas = aviso_das_irmas(r.get('irmas'))
+        irmas = aviso_das_irmas(r.get('irmas')) if r.get('ok') else ''
         resposta = resp('aviso' if irmas and tipo == 'sucesso' else tipo, msg + irmas)
```

**M5c — T5, recibo do lote.** Suprime a chave opcional de avisos. `app/chamados/services/validacao.py:1373`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1371,4 +1371,2 @@
     aviso = aviso_das_irmas(irmas)
-    if aviso:
-        resultado['avisos'] = [aviso]
     return resultado
```

**M5d — T5, JSON.** Apaga a apresentação dos avisos no JSON. `app/chamados/views_cobrar.py:306`.

```diff
--- a/app/chamados/views_cobrar.py
+++ b/app/chamados/views_cobrar.py
@@ -304,4 +304,2 @@
               'recusados': r['recusados'], 'nao_gravados': r['nao_gravados']}
-    if r.get('avisos'):
-        recibo['avisos'] = r['avisos']
     return JsonResponse(recibo)
```

**M5e — T5, prévia.** Apaga os avisos da tela. `app/templates/chamados/partials/_lote_preview.html:10`.

```diff
--- a/app/templates/chamados/partials/_lote_preview.html
+++ b/app/templates/chamados/partials/_lote_preview.html
@@ -8,4 +8,3 @@
   <ul style="margin:0 0 8px 16px;padding:0;font-size:12px;">{% for x in resultado.recusados %}<li>#{{ x.ref }} — {{ x.motivo }}</li>{% endfor %}</ul>{% endif %}
-  {% if resultado.nao_gravados %}<div style="color:#92400e;font-size:12px;">Validadas sem gravar o ponto ({{ resultado.nao_gravados|length }}): <ul>{% for x in resultado.nao_gravados %}<li>#{{ x.ref }} — {{ x.motivo }}</li>{% endfor %}</ul></div>{% endif %}{% if resultado.avisos %}
-  <ul style="color:#92400e;margin:0 0 8px 16px;padding:0;font-size:12px;">{% for aviso in resultado.avisos %}<li>{{ aviso }}</li>{% endfor %}</ul>{% endif %}
+  {% if resultado.nao_gravados %}<div style="color:#92400e;font-size:12px;">Validadas sem gravar o ponto ({{ resultado.nao_gravados|length }}): <ul>{% for x in resultado.nao_gravados %}<li>#{{ x.ref }} — {{ x.motivo }}</li>{% endfor %}</ul></div>{% endif %}
 </div>
```

**M5f — T5, IA.** Suprime os avisos da resposta ao usuário. `app/core/views_ia.py:206`.

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -205,3 +205,2 @@
         return ' '.join(r['erros'])
-    partes.extend(aviso.strip() for aviso in r.get('avisos', []))
     partes.append('A lista atualizada esta em Chamados > Validar.')
```

**M6 — T6.** Apaga o mapa do retorno individual de sucesso. `app/chamados/services/validacao.py:986`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -985,3 +985,3 @@
                  'msg': msg, 'erros': [], 'irmas': irmas,
-                 'desfechos': desfechos, 'validacoes': validacoes}
+                 'validacoes': validacoes}
     if reusos:
```

**M7 — T7.** Restaura a frase que presume criação. `app/chamados/services/materializacao.py:609`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -608,4 +608,4 @@
     if not juiz_ok:
-        return ('o juiz pos-plantio reprovou a materializacao '
-                '(_pergunta_materializada_de_fato) e o ato foi desfeito no rollback')
+        return ('o juiz pos-plantio reprovou a batida criada '
+                '(_pergunta_materializada_de_fato) e ela foi desfeita no rollback')
     return 'causa nao determinada'
```

## Ressalvas para a certificação

- Os mutantes históricos `lote_entrada` e `lote_releitura` possuem âncoras textuais da implementação anterior. Os novos sítios de conferência estão em `app/chamados/services/validacao.py:1314,1262`. A reaplicação daqueles mutantes históricos depende de conferência pelo Code. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:33,36`.
- Houve sobreposições de leitura durante a inspeção de trechos truncados de `app/chamados/services/validacao.py:795`.
- A reconferência do caso original 25092 e a medida completa de impacto em produção permanecem [nao verificado].

**Construção entregue. Certificação pendente do Code e do opus verificador.**

## 20/12 15:16 · sessao 3955cc6717e0 · MAPA-TRAVAS · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval V2 e despachar a leitura pela ORDEM VIVA | onde: CLAUDE.md:233-238 [nao verificado]

## 1. DIVERGÊNCIAS — zero

As três divergências do x_2 foram integralmente corrigidas.

| Divergência anterior | Correção no V2 | Conferência |
|---|---|---|
| Unidade da medida e percentuais | “As menções textuais a trava/transação subiram de 17/66 (25,8%) [...] para 322/553 (58,2%)” | **CURADA.** Ambos os agregados conferem pela soma dos dados de x_3. A classificação causal fica para a leitura. `CLAUDE.md:28-29`, x_1 e x_3. |
| Impacto insuficiente | “Impacto real em colaboradores e dias, incluindo eventual dinheiro errado exportado, aplicando o critério da ENTRADA-DE-OBRA” | **CURADA.** Incorpora o critério de menos de dez colaboradores e ausência de dinheiro errado exportado. `CLAUDE.md:233-238`, x_1. |
| Inventário restrito | “Inventariar todos os escritores envolvidos na ordem global registrada, incluindo chamados, colaboradores, escala, ponto e folha” | **CURADA.** Abrange o escopo registrado, inclusive o ciclo Colaborador × CelulaDia. `app/docs/BACKLOG.md:2215`, x_4 `BACKLOG.md:2216`. |

## 2. Alcance da guarda

**Continua NOTA**, conforme x_2. A guarda cobre portas de chamados, comprovadamente `DecisaoPergunta.registrar`, `DisputaSupervisao.remover_motivo` e a escrita em lote de perguntas. `app/chamados/models.py:5322-5329,2501,4093-4095`.

Também alcança indiretamente portas de ponto. A frase do V2 permanece verdadeira, sem afirmação de exclusividade. `app/ponto/services/veredito_celula.py:261,371`, `app/chamados/services/trava_do_colaborador.py:112,148`.

## 3. Compatibilidade do V2

Nenhuma nova divergência identificada nos seguintes confrontos.

- **Registro vivo:** preserva a sequência leitura → contrato → cura e a dependência da P4-SYNC-FERIADO. x_4 `BACKLOG.md:2215-2216`.
- **ContadorPauta:** inclusão compatível com a ordem global registrada. x_4 `BACKLOG.md:908`.
- **Lei escrita:** a eventual pergunta de lei depende de lacuna demonstrada e corte de Ronald. O V2 autoriza expressamente sua formulação. `CLAUDE.md:193-203`, `app/docs/LEIS.md:140`, x_1.
- **ENTRADA-DE-OBRA:** a saída exigida incorpora também a quarta pergunta vigente e o critério de estratificação. `app/docs/CORTES.md:751,854-859`.
- **ORDEM VIVA:** o despacho respeita as vagas disponíveis e a precedência reservada. `app/docs/BACKLOG.md:8-9,2024`, `app/docs/CORTES.md:830-831,870`.

## 4. PRONTO e PROIBIDO

**PRONTO cumprível pelo rito de leitura.** O wrapper permite receber sondas e anexos raspados e publicar a resposta em logs, mantendo o Codex em leitura. `.claude/skills/codex-e-agentes/SKILL.md:16-21`, `bin/codex_pergunta.sh:940-956,1158-1172`.

A classificação causal, a distribuição por porta, o impacto real e a suficiência dos dados históricos para essas medidas permanecem [nao verificado]. São resultados exigidos da futura leitura.

**PROIBIDO conforme.** Preserva a batida de chão, a zona inviolável e o motor. `CLAUDE.md:118-121`. Permanece a NOTA do x_2 sobre a implementação parcial da L-030. `app/docs/LEIS.md:78`.

**Veredito: VERDE.** As três correções exigidas foram incorporadas. Nenhuma divergência impeditiva remanescente no aval V2. x_1, x_2, x_3 e x_4. [nao verificado]

_5724 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
