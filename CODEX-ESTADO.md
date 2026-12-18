# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:24** · publicado em **18/12/2026 17:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:24 · sessao dc9be829bb55 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: registro desatualizado em 36 itens | dono várias obras, principalmente O31 e contratos estruturais | no 20/20 não, para os 242 remanescentes | válidos 105 confirmados | curados, baixados ou conformes 62 | próximo: conciliar registro por pergunta e medir o saldo | onde: app/core/juizes.py:387, app/docs/BACKLOG.md:2970.

## 1. De quem são os 278

Há três origens documentais, com escopos diferentes.

| Dono original | Família | Itens | Fundamento |
|---|---|---:|---|
| O31 — ESTEIRA-RETA-FINAL | Tela e portas | 241 | `app/docs/BACKLOG.md:1489` |
| S6 — feriado/prazo | Feriado/prazo | 13 | `app/docs/TICKETS.md:970` |
| O35, O134 e contratos das famílias estruturais | Ausência, célula, turno, fechamento e batida | 24 | `app/docs/BACKLOG.md:1493,1583,1685` |
| **Total** | | **278** | `app/docs/BACKLOG.md:2970` |

A O31 manda expressamente executar tela **por pergunta**, agrupando os sítios que podem passar a ler a mesma autoridade. Em 26/09, FABRICANTE-DESLIGADO devolveu essa atribuição à sessão. Em dezembro, LIMPEZA-1 retirou o fabricante do código. `app/docs/BACKLOG.md:1489,3324`; `app/docs/TICKETS.md:611`; `app/docs/PROMPTS.md:33`.

A divisão pelos portões originais confirma essa origem.

| Família | Livre | Smoke | Dinheiro | Corte | Total |
|---|---:|---:|---:|---:|---:|
| Tela | 80 | 37 | 0 | 0 | 117 |
| Portas | 124 | 0 | 0 | 0 | 124 |
| Ausência/ferias | 0 | 0 | 0 | 1 | 1 |
| Célula/precedência | 0 | 0 | 1 | 0 | 1 |
| Turno/marcos | 1 | 0 | 0 | 0 | 1 |
| Fechamento | 10 | 0 | 9 | 0 | 19 |
| Feriado/prazo | 8 | 0 | 5 | 0 | 13 |
| Batida | 0 | 0 | 2 | 0 | 2 |
| **Total** | **223** | **37** | **17** | **1** | **278** |

Fonte da contagem: `app/docs/BACKLOG.md:2970–3296`.

### ESMERIL-V2

- **ESMERIL-V2** tem escopo de auditoria técnica, propriedades do motor, complexidade, código morto, testes, segurança e leitores de tela que consultam dentro de laços ou recalculam aquilo que deveria estar lavrado. Seu disparo é manual, após o 20/20 e a palavra de Ronald. `app/docs/BACKLOG.md:1932`; `app/docs/CORTES.md:509,645`.
- **O243 — ESMERIL-3-VALIDACAO** tem mandato de validação posterior dos setores críticos. Abrange cinco famílias presentes nesta tabela, totalizando 35 itens históricos. A família batida segue a trilha própria da O259. `app/docs/BACKLOG.md:1670,1685`.
- **REGISTRO-TELA** entregou o inventário. A condição de saída de cada sítio é a migração efetiva do leitor. `app/docs/TICKETS.md:1104`.
- **CENSO-PORTAS** entregou o inventário de portas, uso e smoke. O registro nomeia JS-CINTURAO como caminho para baixar as portas cujo clique for coberto. `app/docs/TICKETS.md:1132,1143`; `app/core/juizes.py:1065–1072`.

**Conclusão sobre o dono:** os 278 têm origem documental identificável. Os 241 de tela e portas pertencem historicamente à O31, com execução transferida à sessão. A quitação integral dos 241 por uma obra atualmente ativa e nominal está [nao verificado]. O escopo da ESMERIL-V2 é de fiscalização e das fatias expressamente descritas em sua linha.

## 2. A conta do 20/20

O juiz é `app/core/contratos_estruturais.py::verdes()` e `::total()`. O consumidor de leitura é `app/core/arquitetura_leitura.py:49`.

A composição é:

- Sete famílias, com contratos de juiz único, escritor único e parâmetro consumido ou sem efeito.
- Um contrato global de deploy. [nao verificado]
- Duas exclusões de parâmetro por ausência de cadastro nas famílias chamado e escala.

Resultado de \(7 \times 3 + 1 - 2 = 20\). `app/core/contratos_estruturais.py:45–90,1043–1069`; L-100, `app/docs/LEIS.md:128`.

| Família da tabela | Itens originais | Entravam nas exceções da matriz? |
|---|---:|---|
| Tela | 117 | Não |
| Portas | 124 | Não |
| Feriado/prazo | 13 | Não |
| Ausência/ferias | 1 | Sim |
| Célula/precedência | 1 | Sim |
| Turno/marcos | 1 | Sim |
| Fechamento | 19 | Sim |
| Batida | 2 | Sim |
| **Total** | **278** | **24 sim, 254 não** |

Fundamento: `app/core/contratos_estruturais.py:165,225,250,358,380`; `bin/placar_code.sh:507–508`.

Os 24 que integravam exceções da matriz já saíram do registro. Baixar todos os **242 remanescentes mantém o numerador atual em 19**, pela composição declarada da matriz.

### O vigésimo contrato

É **turno/marcos × um juiz por pergunta**, que permanece vermelho por `DIVIDA_DIA_DA_BATIDA`. `app/core/contratos_estruturais.py:225–249`.

A lista J do selo contém 48 sítios na cópia, contados pelos ordinais, incluindo 14 no motor.

- 34 em ponto.
- 9 em chamados.
- 2 em API.
- 2 em escala.
- 1 em folha.

Fonte: `app/ponto/tests/test_contract_no_batida_date.py:150–445,635–641`.

A obra correspondente é **DIA-DA-BATIDA-JUIZ-UNICO**. Nenhuma das 242 impressões remanescentes coincide diretamente com as entradas dessa lista J. A família chamado já tem sua célula verde após CADEIA p4. `app/docs/BACKLOG.md:1925,1928,2115`; `app/core/contratos_estruturais.py:265–275`.

A L-120 mantém também critérios de confiabilidade cotidiana do admin além da matriz. Portanto, a dívida de tela continua relevante para o faturamento. `app/docs/LEIS.md:143`.

## 3. Conciliação dos 278 com os 242

### 3.1. A diferença exata

| Família | BACKLOG | Registro atual | Saíram |
|---|---:|---:|---:|
| Tela | 117 | 108 | 9 |
| Portas | 124 | 123 | 1 |
| Ausência/ferias | 1 | 0 | 1 |
| Célula/precedência | 1 | 0 | 1 |
| Turno/marcos | 1 | 0 | 1 |
| Fechamento | 19 | 0 | 19 |
| Feriado/prazo | 13 | 11 | 2 |
| Batida | 2 | 0 | 2 |
| **Total** | **278** | **242** | **36** |

Fontes: `app/docs/BACKLOG.md:2970–3296`; `app/core/juizes.py:387,417,460,494,517,770,1073,1301`.

Os IDs são ordinais gerados a cada publicação. A baixa de um item renumera os seguintes. `bin/gerar_backlog.py:84–92`.

Correspondência de numeração entre x_3 e x_2, pelo arquivo e impressão:

| IDs de x_3 | IDs de x_2 |
|---|---|
| TELA-01–02 | tela-01–02 |
| TELA-04–08 | tela-03–07 |
| TELA-10–20 | tela-08–18 |
| TELA-22–30 | tela-19–27 |
| TELA-32–37 | tela-28–33 |
| TELA-40–65 | tela-34–59 |
| TELA-67–99 | tela-60–92 |
| TELA-102–117 | tela-93–108 |
| PORT-01–68 | portas-01–68 |
| PORT-70–124 | portas-69–123 |
| FERI-01 | feriado/prazo-01 |
| FERI-04–13 | feriado/prazo-02–11 |

Fonte dos ordinais: `app/docs/BACKLOG.md:2984–3289`; `app/core/juizes.py:495–515,770–1200`.

### 3.2. As 36 baixas, item a item

Os IDs abaixo são sempre os da tabela original.

| Item | Motivo da saída | Commit, obra ou lápide | [nao verificado]
|---|---|---|
| TELA-03 | Geo passou a ler a classificação oficial | O200, `6c53bc46`; `app/docs/BACKLOG.md:1651`; `app/core/tests/test_contract_juiz_tela.py:66` |
| TELA-09 | Dashboard passou a ler a projeção do app | UI-PAINEL e DASHBOARD-V2-ROTULO-A-MAO; `app/core/views.py:248`; `app/docs/BACKLOG.md:1309–1310` |
| TELA-21 | Turnos abertos passaram a ler o juiz em lote | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA, `f002d6da7`; `app/docs/RELATO.md:783`; `app/ponto/views.py:384–390` |
| TELA-31 | Prévia passou a ler motivos de retenção com datas | O254, 12/10; `app/folha/previa.py:159–181` |
| TELA-38 | Painel passou a ler a tranca verdadeira | FLUXO 2 M4, 23/10; `app/core/juizes.py:843` |
| TELA-39 | Sem âncora passou a ler travas de aprovação | FLUXO 2 M3, 23/10; `app/core/juizes.py:847` |
| TELA-66 | Oferta de Resolver dia passou a ler juiz próprio | 22/10; lápide `app/core/juizes.py:945–947` |
| TELA-100 | Apuração individual passou a ler competência anterior da empresa | 04/10; lápide `app/core/juizes.py:1017–1022` |
| TELA-101 | `competencia_mais_recente` apagada | 04/10; mesma lápide |
| PORT-69 | Upload ZIP por matrícula, rota e formulário apagados | `052418abf`; `app/docs/LAPIDES.md:985–1000` |
| AUSE-01 | Escritor de situação pela porta legitimado, com vigia campo × afastado_hoje | Corte 03/10; `app/core/juizes.py:470–489` |
| CELU-01 | Montador passou a ler realizado_do_dia nos ramos trabalho e folga | BUG-145; `app/core/juizes.py:388–405` |
| TURN-01 | Derivador órfão de minutos apagado junto dos testes | L-111, 05/10; `app/escala/utils.py:1213`; `app/core/juizes.py:431–439` |
| FECH-01 | Crivo de conta vazia passou a ler classificar_export | 12/10; `app/core/juizes.py:518–525` |
| FECH-02 | Consulta própria de âncora eliminada | FLUXO 2 M3; `app/core/juizes.py:573–589` |
| FECH-03 | Aprovação individual passou a ler travas do juiz | O48 passo 5; `app/core/juizes.py:526–534` |
| FECH-04 | Tranca ao aprovar reconhecida conforme ao desenho | FLUXO 2 M1; `app/core/juizes.py:553–567` |
| FECH-05 | TXT carimbar sem trancar reconhecido conforme | FLUXO 2 M1; mesma lápide |
| FECH-06 | Botão passou a ler as mesmas travas da porta | FLUXO 2 M3; `app/core/juizes.py:573–589` |
| FECH-07 | Recálculo independente da tranca reconhecido conforme | FLUXO 2 M1; `app/core/juizes.py:553–567` |
| FECH-08 | TXT independente da tranca reconhecido conforme | FLUXO 2 M1; mesma lápide |
| FECH-09 | Painel lateral passou a ler período trancado | FLUXO 2 M4; `app/core/juizes.py:593–609` |
| FECH-10 | Tupla LAVRADOS substituída pela competência entregue | K6, 24/10; `app/folha/services/ranking_he.py:36–38` |
| FECH-11 | Mal arquivado. Mês civil do holerite pertence ao universo do documento do Domínio | 04/10; `app/core/juizes.py:633–649`; `app/holerite/matriz.py:52–56` |
| FECH-12 | Competência mais recente substituída por janela_anterior | 04/10; `app/core/juizes.py:619–632` |
| FECH-13 | Fronteira antiga por exportação apagada | O44 SEM FRONTEIRA, 11/10; `app/core/juizes.py:661–669`; L-050, `app/docs/LEIS.md:93` |
| FECH-14 | Default do POST passou a ler janela_atual | 04/10; `app/core/juizes.py:673–677` |
| FECH-15 | Default do GET passou a ler janela_atual | 04/10; mesma lápide | [nao verificado]
| FECH-16 | Default do painel passou a ler janela_atual | 04/10; mesma lápide | [nao verificado]
| FECH-17 | Filtro por mês civil substituído por range da janela | 04/10; mesma lápide |
| FECH-18 | Universo da tela passou a usar a janela da empresa | FLUXO 2 M2; `app/core/juizes.py:712–727` |
| FECH-19 | Universo do escritor passou a usar a mesma janela | FLUXO 2 M2; mesma lápide | [nao verificado]
| FERI-02 | Classificador antigo do calendário apagado, status migrou para D4 | E4-CALENDARIO-L1, 02/11; `app/core/juizes.py:496–500` |
| FERI-03 | Motor intermitente passou a usar feriados injetados | S6-INTERMITENTE-FERIADO-CURA-A, `cfc392c64`; `app/docs/BACKLOG.md:2516`; `app/core/juizes.py:501–504` |
| BATI-01 | Autoridade do cálculo declarada pelo universo do par | O259, 12/10; `app/core/juizes.py:1243–1265` |
| BATI-02 | Retenção exclusivamente por pausa ganhou condição de saída e vigia | L-118, 13/10; `app/core/juizes.py:1267–1299` |

Nos casos identificados pela lápide, o SHA individual adicional está [nao verificado]. O histórico Git completo está indisponível nesta cópia [nao verificado].

### 3.3. Por que o BACKLOG ficou para trás

Há dois mecanismos independentes.

1. A baixa do registro acontece por arquivo e impressão, aplicada pelo integrador sobre `juizes.py`. `app/core/registro_baixa.py:10–19,84–104`.
2. `bin/gerar_backlog.py` gera a tabela a partir do registro e substitui fisicamente o documento quando executado. `bin/gerar_backlog.py:63–100,140–148`.

O publicador chama `gerar_backlog_topo.py`, que trabalha com o bloco das obras. A regeneração da tabela completa fica a cargo do outro gerador. `bin/relato.sh:39`; `bin/gerar_backlog_topo.py:14–42`.

O selo de pendentes de tela verifica a existência da impressão no arquivo de código. Ele admite um teto de 110 e deixa passar o registro atual de 108. A comparação com a tabela publicada está ausente nesse selo. `app/core/tests/test_contract_juiz_tela.py:34–39,56–90`.

A diferença decorre dessa publicação desacoplada. A última ocasião em que o gerador completo rodou está [nao verificado]. [nao verificado]

### 3.4. Validade na cópia

Adotei como válido o sítio que ainda produz o fato por regra, cálculo, filtro ou classificação própria, inclusive quando restou apenas parte da pendência. Isso permite registrar também itens cuja pergunta original precisa ser corrigida.

| Família | Válidos confirmados | Curados, baixados, conformes ou mal classificados | Inconclusivos |
|---|---:|---:|---:|
| Tela, censo dos 117 | 84 | 31 | 2 |
| Portas, amostra de 15 das 123 remanescentes | 12 | 3¹ | 109 |
| Feriado/prazo, censo dos 13 | 9 | 4 | 0 |
| Demais famílias, baixas e amostra de fechamento | 0 | 24 | 0 |
| **Total** | **105** | **62** | **111** |

¹ Inclui PORT-69, já apagado, e duas portas com prova de smoke encontrada na cópia. As 108 portas não amostradas permanecem com validade semântica [nao verificado].

**Os 105 são um mínimo confirmado.** O número exato de pendências verdadeiras da frota permanece [nao verificado]. As evidências individuais de tela estão na seção 4.

#### Feriado/prazo

| IDs | Resultado atual |
|---|---|
| 01 | Válido. Classifica chamado por presença do feriado sem consultar se aquele vínculo trabalha. `app/chamados/services/fila_por_causa.py:228` |
| 02–03 | Baixados, conforme lápides acima. |
| 04–05 | Motivo antigo superado. Os corpos passaram a chamar `_feriado_dobra_no_dia`, que lê `feriado_em_dobra`. `app/ponto/motor_calculo_v2.py:1017–1037,3383,3564,3646` |
| 06 | Literal permanece no ramo histórico. A partir da competência 11, a emissão normal usa o mensal classificado por fatia. `app/folha/export.py:383–396,439,1190–1195` |
| 07 | Literal permanece no produtor CCT. Hoje o conjunto declarado contém exatamente `12x36`. `app/core/regua_cct.py:477`; `app/ponto/motor_calculo_v2.py:3925` |
| 08 | Campo continua gravado sem leitor de produção da flag demonstrado. `app/ponto/views.py:2589,2641`; `app/core/juizes.py:509` |
| 09 | Cálculo de competência próprio permanece. `app/chamados/management/commands/arquivar_competencia_encerrada.py:178–187` |
| 10 | Sem empresa, ainda decide corte comum ou mês civil. `app/api/views_mensageria.py:739–751,900–913` |
| 11 | Clamp próprio permanece. `app/colaboradores/views.py:554` |
| 12 | Backlog fixo de sete dias permanece, embora o SLA por tipo já leia o catálogo. `app/ponto/views.py:1806–1823` |
| 13 | Janela comercial por dia da semana e hora permanece. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24–26` |

#### Amostra declarada de portas

Foram conferidas 15 portas remanescentes, distribuídas entre chamados, ponto, ausência, escala, férias, folha e cadastro. As 123 têm correspondência nominal de rota no código; a PORT-69 perdeu a rota. `app/config/urls.py:26–39`; `app/docs/LAPIDES.md:985`.

| PORT | Resultado da amostra | Sítio |
|---|---|---|
| 01 | Smoke de clique no fio encontrado | `app/core/tests/test_smoke_chromium_fio_geofence.py:159–175` |
| 02, 03 | Portas permanecem; clique específico não identificado | `app/chamados/views.py:1079,1416`; `app/chamados/urls.py:21,45` |
| 20 | Smoke verifica apresentação e botão clicável; submissão da inversão pelo navegador [nao verificado] | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:421–429,674` |
| 26, 28 | Lançar e aprovar ausência continuam com escrita; clique específico não identificado | `app/ponto/views.py:2566,2836` |
| 35 | Vincular escala mantém porta de POST | `app/colaboradores/views.py:428–437` |
| 44 | Criar período aquisitivo mantém porta de POST | `app/ferias/views.py:133–137` |
| 57 | Gerar TXT mantém porta de POST | `app/folha/views.py:105–108` |
| 71, 76 | Aprovar e recalcular mantêm portas de POST | `app/ponto/views.py:1484–1487,1249–1251` |
| 79 | Login mantém POST | `app/core/views.py:42–53` |
| 103 | Cadastro de empresa mantém POST | `app/colaboradores/views.py:540–554` |
| 111 | Smoke de editar sindicato e persistir encontrado; cobertura integral do cadastro novo [nao verificado] | `app/core/tests/test_smoke_clique_sindicato_p5h.py:139–181` |
| 124 | Regularizar retorno mantém POST | `app/ponto/views.py:3416,3452` |

A busca seguiu as famílias de testes que o próprio censo utiliza. Há um problema adicional de precisão. O censo considera correspondência textual do prefixo da rota como smoke. Isso permite que o texto de um teste da rota `/chamados/local/` conte em várias portas diferentes. `app/core/portas_da_tela.py:101–106,130–151`.

Uso humano, quantidade atual de cliques e resultado de execução dos smokes estão [nao verificado].

#### Amostra de fechamento

Conferidos diretamente FECH-01, 02, 03, 06, 09, 11, 14, 17 e 19.

- Aprovações leem `travas_aprovacao`. `app/ponto/views.py:1182–1196,1302–1321,1529–1536`.
- Painel lê `periodo_trancado`. `app/ponto/views.py:1048`.
- A matriz do holerite mantém mês civil legitimamente. `app/holerite/matriz.py:52–56`; `app/core/juizes.py:633–649`.
- A janela e o universo do fechamento passaram à autoridade por empresa. `app/ponto/views.py:1017–1018,1257–1259`; `app/ponto/services/fechamento.py:550–567`.

### 3.5. Os portões continuam certos?

Se regenerada pela regra literal existente, a contagem seria:

| Portão | Tabela antiga | Registro atual | Redução |
|---|---:|---:|---:|
| Livre | 223 | 202 | 21 |
| Smoke | 37 | 36 | 1 |
| Dinheiro-ate-export | 17 | 4 | 13 |
| Corte | 1 | 0 | 1 |
| **Total** | **278** | **242** | **36** |

Cálculo conforme `bin/gerar_backlog.py:29–61`.

A classificação precisa de revisão diante das regras atuais.

- **Livre.** Continua indicando possibilidade de trabalho sem aquele portão específico. Para abertura de obra nova valem as perguntas da ENTRADA-DE-OBRA. `CLAUDE.md:233–239`.
- **Smoke.** O gerador marca todo HTML e JS. A obrigação efetiva de smoke depende do caminho de front alterado, incluindo static/js, service worker e templates-base e inclusões. `.claude/skills/front-ui/SKILL.md:15–17`.
- **Dinheiro-ate-export.** A regra histórica da janela de setembro foi superada por regras de competência guardada e ESPELHO-ONLINE. Motor continua em zona inviolável. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–37`; `CLAUDE.md:189–191`.
- **Corte.** O único item original já teve o corte respondido. `app/core/juizes.py:470–489`.

## 4. Os 117 de tela

A numeração usada nesta seção é a original do BACKLOG.

**Legenda:** `*` saiu de PENDENTES, `†` continua no registro mas a pendência original está superada, `?` inconclusivo. Os demais têm saldo local identificado. A presença de saldo local, isoladamente, não prova divergência de produção.

### 4.1. Por pergunta

As autoridades declaradas estão em `app/core/juizes.py:750–768`. A coluna de troca simples contabiliza apenas os casos em que foi possível demonstrar uma substituição de leitor pelo código.

| Pergunta | N | IDs TELA | Juiz existente | Troca simples demonstrada |
|---|---:|---|---|---|
| Quem está em turno agora? | 10 | 01†, 11–14, 21*, 41, 44–45, 66* | `turno_aberto_de` | 0 demonstradas |
| Colaborador entra na folha? | 9 | 02, 06, 31*, 39*, 40, 42, 46–47, 53† | `classificar_export` | 0 demonstradas |
| Quais são os turnos/pares? | 10 | 03*, 15, 20, 24, 71, 91†, 94†, 95†, 99, 104† | `turnos_do_colab` | 0 demonstradas |
| O dia acusa falta, furo ou OK? | 32 | 04, 07–08, 10, 18–19, 22, 23†, 28, 32, 34, 48, 50–51, 54, 55†, 59†, 61–62, 68, 70, 73–75, 84, 87†, 88, 92, 93†, 103, 106, 117 | `classificar_falta`, fatos e veredito da célula | 0 demonstradas |
| Chamado/pergunta está vivo? | 11 | 05†, 09*, 25–27, 29–30, 67, 85†, 98, 102 | `pergunta_viva`, `VIVOS` | 1, T26 pelo juiz específico de silenciamento |
| Qual competência a tela mostra? | 19 | 16†, 35, 36†, 37†, 57, 64?, 78–81, 82†, 96, 100*, 101*, 105†, 108, 110–112 | `janela_atual`, `janela_anterior` | 3, T57, T108, T110. T35 condicional à empresa |
| Quantos minutos realizou? | 6 | 17, 33, 43, 52†, 56, 89 | `realizado_do_dia` | 1, T56 |
| Totais da competência? | 4 | 38*, 60, 63†, 115 | `eventos_do_fechamento`, mensal lavrado | T115 tem saldo de janela, troca condicionada à decisão do período |
| Férias vencidas ou vencendo? | 5 | 49, 69, 97, 107, 109† | `status_de_periodo` | 1, T49 |
| Número sem autoridade declarada | 4 | 58?, 65, 72, 116 | SEM_JUIZ | 0 |
| Ausência vale no dia? | 7 | 76–77, 83, 86, 90, 113, 114† | `efeito_vigente`, cobertura de ausência | 0 demonstradas |
| **Total** | **117

[truncado em 20000 de 41414 caracteres]

## 18/12 17:20 · sessao bf4c02397cd1 · ORFAS-VOLTOU · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, suíte e mutante | onde: app/chamados/services/disputa_emissao.py:499

**Cura implementada.**

- Releitura condicionada ao retorno verdadeiro e trilha movida para o `else`, fora do atomic. (`app/chamados/services/disputa_emissao.py:498`, `:512`)
- Os retornos falsos preservam os campos observados. O veto da cerca desfaz a costura antes de registrar a retenção. (`app/chamados/reconciliador.py:1981`, `:2015`, `:2027`)

**RED-CERTO preparado.** O novo teste exerce a emissão real em competência entregue. Confere a retenção persistida e a trilha com `retorno=False`, `falhou=False`. (`app/chamados/tests/test_emissao_reata_orfa.py:172`)

**Mutante:** tornar novamente incondicional o `p.refresh_from_db()` dentro do atomic. A falha injetada deverá desfazer a retenção e reprovar o teste na linha 222. [nao verificado] [nao verificado]

Sintaxe Python validada nos dois arquivos. Suíte com banco, RED e mutante não executados conforme o brief. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:498, testemunha=app/chamados/reconciliador.py:2016, RED=app/chamados/tests/test_emissao_reata_orfa.py:172, quem-mais-le=app/chamados/tests/test_emissao_reata_orfa.py:72, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)

## 18/12 17:20 · sessao bb1fa50c9d2c · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas, 26 dívidas comprovadas | feita 41 | absorvida 13 | divida 26 (dinheiro 8) | morta 4 | sem prova 15 | proximo: priorizar as 8 dívidas de dinheiro e sondar as 15 sem prova | onde: app/docs/BACKLOG.md:1369–1890.

## CEMITÉRIO — lote 1 de 6

Em `passo-depois`, não significa ausência de passo posterior comprovado. A cópia não contém o histórico `.git`, portanto as referências a commits provêm do anexo. Os resultados de produção atuais permanecem [nao verificado]. [nao verificado]

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 1369 | PAR-NAO-ADJACENTE | DIVIDA | `app/escala/utils.py:473–481` ainda exige adjacência entre pontas, contrariando o corte da pausa externa em `app/docs/PROMPTS.md:2003`. | sim | não |
| 1370 | O261-E-F2-FILA | DIVIDA | Parte curada em `app/chamados/services/materializacao.py:1216`. Resta relógio próprio em `app/chamados/models.py:3975,4119`. | não | não |
| 1371 | O261-E-F2-FILA-V2 | DIVIDA | Selos presentes em `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:193–198,266–285`, mas o rótulo incorreto permanece em :12, com resposta nula em :157–163. | não | não |
| 1372 | REABERTURA-RECUSADA-DEDUP | MORTA | Cancelamento explícito por decisão registrada em `app/docs/BACKLOG.md:1372`. | — | não |
| 1382 | O238 | DIVIDA | `app/ponto/portas/regen_exportada.py:309–310` ainda identifica colaborador como FechamentoMensal. Conjuntos duplicados em :37 e `app/ponto/management/commands/carimbo_gravado.py:29`. | não | não |
| 1387 | O227 | FEITA | `app/ponto/services/fechamento.py:770–810` distingue leitura e escrita. Cláusula posterior em `app/docs/LEIS.md:160–161`. | — | não |
| 1402 | BUG-8792 | DIVIDA | `app/folha/export.py:169–186` ainda consulta ausência e catálogo diretamente. Leitores em :851,1181. | sim | não |
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | Remedir motor, gravado e calculador para os mesmos dias e vínculos. Autoridades em `app/escala/services/escala_certa.py:49–51` e `app/ponto/calculador/regras.py:471`. Sonda basta. [nao verificado] | — | não |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SEM PROVA | Conferir os sete colaboradores, vínculo do dia, batidas e fechamento pelas autoridades `app/escala/alimentacao.py:280–298` e `app/ponto/turnos.py:1918–1931`. Sonda basta. [nao verificado] | — | não |
| 1464 | S5b-TROCA-NAO-CRIA-DESCONTO | ABSORVIDA | O271, `app/docs/BACKLOG.md:1753`, introduziu pontualidade comercial pela régua comum. Guardas remanescentes em `app/ponto/calculador/regras.py:572–605`. DIFF atual [nao verificado]. | — | não |
| 1465 | S5b-4-REGRAS | FEITA | Quatro regras implementadas em `app/ponto/calculador/regras.py:66,177,324,471,534–542,680`. | — | não |
| 1490 | O32 | FEITA | Entregas registradas em `app/docs/PENDENTES_RONALD.json:1799`. Implementações em `app/core/esteira_vigia.py:1157,1237–1241`, `bin/refabricar.sh:41–45` e `bin/alarme_sem_fatia.sh:96–109`. | — | não |
| 1492 | O34 | MORTA | Fabricante automático desativado, conforme `app/docs/BACKLOG.md:2231` e `bin/fabricante_prompt.md:3`. A premissa operacional perdeu vigência. | — | não |
| 1503 | O45 | FEITA | PDF lê o espelho em `app/relatorios/pdf_espelho.py:176–184,295–297`. Datas em aberto tratadas em `app/ponto/services/espelho.py:1365–1386`. Contador atual de frota [nao verificado]. | — | não |
| 1511 | ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO | ABSORVIDA | PREVISTO-ZERADO-SEM-GUARDA e REGEN-09-PREVISTO-612-935, `app/docs/BACKLOG.md:1533–1534`. Correção dos dois casos em 06/12, commit 8076c2b2d. Universo total [nao verificado]. | — | sim |
| 1512 | O50-COMPLEMENTO-LAUDO-1311 | ABSORVIDA | O50-DESLIGAR-ENCERRA-TUDO e O50-CELULA-APOS-DESLIGAMENTO, `app/docs/BACKLOG.md:1509–1510`. Resíduo ainda presente em `app/colaboradores/services/vinculo.py:883–893`. | — | não |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | SEM PROVA | Falta a relação nominal dos 61 sítios para confronto com as portas atuais. Exemplos em `app/ponto/signals.py:311,346`. Sonda estática de leitura basta. [nao verificado] | — | não |
| 1543 | O65 | FEITA | `app/ponto/turnos.py:1899–1905` alimenta papéis da ata, :1384–1391 os utiliza e :1918–1931 recorta pelo dono do dia. | — | não |
| 1548 | O67 | DIVIDA | Resta o chip de atestado em duas linhas. `app/templates/ponto/espelho.html:206–207` ainda apresenta tipo e período em linha. Medidas atuais das outras classes [nao verificado]. | não | não |
| 1549 | O67b | SEM PROVA | O156 entregou parte da igualdade topo/coluna em 18/12, commit 161af1299. Efeito de atestado em `app/ponto/services/dia_decidido.py:249–267`. Falta remedir HE, caudas, rótulos e totais dos casos. Sonda basta. [nao verificado] | — | sim |
| 1550 | O68 | DIVIDA | `app/ponto/motor_calculo_v2.py:594–623` e `app/ponto/turnos.py:1384–1391` mantêm caminho pelo tipo gravado. A L-087 permanece parcialmente cumprida em `app/docs/LEIS.md:184`. | sim | não |
| 1551 | O51b | FEITA | Colunas de atraso e antecipada em `app/relatorios/pdf_espelho.py:548` e `app/templates/ponto/espelho.html:280–314`. | — | não |
| 1553 | O70 | DIVIDA | `app/escala/alimentacao.py:280–298` ainda escolhe por vigência quando falta geradora. Gerador novo atribui o campo em `app/ponto/portas/celula.py:346–352`. | sim | não |
| 1555 | O72 | FEITA | `app/ponto/motor_calculo_v2.py:2435–2465` consulta cruzamento da meia-noite e ancora a saída na entrada. | — | não |
| 1556 | O73 | FEITA | `app/ponto/motor_calculo_v2.py:2957–3007` aplica pontualidade às pontas pertinentes dos blocos. | — | não |
| 1560 | O77 | FEITA | Caso e controle da L-084 em `app/ponto/tests/test_s5b_regra_pontualidade.py:74–87` e `app/ponto/tests/test_l084_acusa_com_dia.py:26–39`. | — | não |
| 1564 | O88 | ABSORVIDA | ATA-X-TURNO, `app/docs/BACKLOG.md:1893–1894`, e ESCALA-NAO-DESCREVE, :2875, pousada em dezembro. A guarda L-084 está em `app/ponto/turnos.py:1693–1715`. | — | sim |
| 1566 | O86 | FEITA | Diagnóstico corrigido em `app/docs/BACKLOG.md:1566`, commit 5458270de. Pareador em `app/ponto/turnos.py:1051–1086` exige saída disponível e plausível. | — | não |
| 1569 | O94 | SEM PROVA | Código curado segundo `app/docs/BACKLOG.md:1569`. Falta comprovar decisão e situação das 283,01 h dos 14 no gravado e no TXT vigente. Sonda basta. [nao verificado] | — | não |
| 1573 | O90 | FEITA | `bin/tickets_placar.sh:32–36` aceita hash ancestral do origin/main e elimina a exigência problemática de igualdade. | — | não |
| 1577 | O83 | FEITA | Taxonomia entregue no commit d06bb2faa. Espelho e fechamento usam apuração por fatia em `app/ponto/services/espelho.py:1222` e `app/ponto/services/fechamento.py:991`. | — | não |
| 1579 | O81 | FEITA | Fechamento registrado em `app/docs/BACKLOG.md:1338`, commit cfffd8de1. Recorte e contador em `app/ponto/services/espelho.py:536–550,596`. | — | não |
| 1587 | O137-ESCALA | FEITA | Pouso da95f6cb0. Pendentes vazios em `app/core/juizes.py:1383`, documentação em `app/docs/MAPA.md:261–265` e `app/docs/GLOSSARIO.md:27`. | — | não |
| 1591 | O141 | FEITA | Juízes K1/K2/K6 declarados em `app/core/juizes.py:338–352`. Leitores em `app/ponto/views.py:1319–1321,1528–1531` e `app/folha/views.py:187,213`. | — | não |
| 1593 | SITUACAO-E-LAMPADA | DIVIDA | Segundo corte mantém escrita e reversor. Migração dos leitores incompleta em `app/folha/export.py:930` e `app/relatorios/services.py:130`, com filtro cru. | sim | não |
| 1599 | O149 | FEITA | Lista C1 identifica vínculos com vigência impossível e suas datas em `app/escala/services/cadastro_realidade.py:330–353`. Situação atual dos três vínculos [nao verificado]. | — | não |
| 1605 | O156 | FEITA | `app/relatorios/pdf_espelho.py:616–620,699–703` acumula minutos exibidos e folga. Merge 161af1299 e smoke registrados em 18/12 no anexo. | — | sim |
| 1621 | O170 | ABSORVIDA | O167, O-OUTBOX e VARREDURA-VIRA-EVENTO-24-CRONS, `app/docs/BACKLOG.md:1617,818,1702`. Abertura serializada em `app/chamados/models.py:1000–1006`. | — | não |
| 1622 | O171 | SEM PROVA | Recálculo por evento existe em `app/ponto/portas/celula.py:1557–1577,1732`. Falta verificar convergência do col369 e data do evento posterior. Sonda basta. [nao verificado] | — | não |
| 1623 | O172 | DIVIDA | `app/ponto/services/cartorio.py:500–514,584–587` ainda compõe impressão sem a data do dia. | não | não |
| 1640 | O189 | FEITA | Medição entregue no dado fornecido, `app/docs/BACKLOG.md:1640`, com resultado 73/73, dois entram no TXT e zero saem. | — | não |
| 1641 | O190 | DIVIDA | `bin/vigia_arvore.sh:72–89` executa a bateria Django sem chamar `suite_nucleo.sh`. | não | não |
| 1644 | O193 | FEITA | `app/core/esteira_vigia.py:588–601` verifica pausa com dono antes do alarme e da cura. | — | não |
| 1652 | O201 | DIVIDA | `app/ponto/tests/test_contract_juiz_fechamento.py:59–62` lê texto cru. `app/core/juizes.py:506` mantém impressão que é comentário. | não | não |
| 1660 | O210 | SEM PROVA | `app/docs/BACKLOG.md:1660` registra deriva histórica e apply pendente. Remedir competência 10 e consultar trilha do ato. Sonda basta para o estado atual, trilha necessária para o apply histórico. [nao verificado] | — | não |
| 1663 | O215 | SEM PROVA | `app/docs/BACKLOG.md:1663` pede TXT contra TXT e pauta. Comparação por matrícula e rubrica resolve o número mediante sonda, entrega da pauta depende de evidência adicional. [nao verificado] | — | não |
| 1674 | O246 | SEM PROVA | Porta existente em `app/ponto/services/declarar_dia.py:126–170`. Falta confirmar materialização dos aceites e trilha por dia/competência. Sonda basta. [nao verificado] | — | não |
| 1691 | BO-FERIADO-VINCULO-ANTIGO | FEITA | Ato e volta registrados no dado fornecido, `app/docs/BACKLOG.md:1691`. Cadastro correspondente em `app/escala/models.py:1032–1041`. | — | não |
| 1692 | C7-DISPUTA-FECHA-POR-UM-JUIZ | FEITA | Porta e C7 em `app/chamados/models.py:2137–2167`. Desligamento usa a porta em `app/colaboradores/services/desligamento.py:249`. | — | não |
| 1695 | RETRATO-PDF-HORA-DA-GERACAO | DIVIDA | `app/folha/views_retrato.py:396–400,432–439,477` usa o retrato. `app/relatorios/pdf_base.py:145,151` imprime a hora da geração do PDF. | não | não |
| 1698 | BO-B-DIAPAGO-SE-CONTRADIZ | FEITA | Pares fechados do dia aberto tratados em `app/ponto/motor_calculo_v2.py:2779–2848`. Lavra correspondente em `app/ponto/services/dia_pago.py:411–436`. Casos atuais [nao verificado]. | — | não |
| 1701 | [nome]-HE-NAO-POR-MINUTO | DIVIDA | `app/ponto/portas/he.py:521–522` preserva a decisão administrativa integralmente. Revogação em :535–550 alcança recusa do sistema. | não | não |
| 1705 | GRADE-ESC-DO-DIA-E1 | FEITA | Os dois leitores delegam em `app/escala/utils.py:1083–1084,1441–1442`. Commit 825bb46ac. | — | não |
| 1706 | CARIMBO-SEM-VIGENCIA | DIVIDA | A impressão em `app/ponto/services/cartorio.py:500–514,584–587` carece das datas de início e fim do vínculo. | sim | não |
| 1707 | CONTADOR-PAREADOR-X-CELULA | FEITA | Contador, piso e universo em `app/ponto/services/vigia_pareador_celula.py:42–58,96–115`. | — | não |
| 1715 | VIVA-DELEGA-AO-JUIZ | FEITA | `app/chamados/models.py:4281–4291` delega a propriedade ao juiz. Commit 051c3370d. | — | não |
| 1718 | Q-VIVAS-LEITORES-SEM-JUIZ | DIVIDA | `app/chamados/services/janela_colab.py:61–66` conserva leitura do pré-filtro sem refinamento pelo juiz. | não | não |
| 1722 | BUG-FOLGA-COM-MARCOS | FEITA | Premissa refutada e contador reduzido de quatro a zero no dado fornecido. Contador implementado em `app/escala/management/commands/celulas_contra_o_template.py:43–50,70–75`. | — | não |
| 1730 | BUG-117-COMPLEMENTO | ABSORVIDA | PERGUNTA-RESPONDIDA-E-MARCO-ACESO, `app/docs/BACKLOG.md:1876`. Regra posterior aplicada em `app/chamados/juizes.py:1669,1684–1686`. | — | não |
| 1732 | O137-8932-ENTERRAR | DIVIDA | Funções antigas permanecem em `app/folha/export.py:165,193,201–205` e constante em `app/ponto/catalogo/ausencias.py:290`. | não | não |
| 1733 | O137-ESTA-EXPORTADA-K6 | FEITA | `app/chamados/services/passivo_validado.py:132–145` consulta competência entregue pela autoridade. | — | não |
| 1737 | FALTA-ACIMA-DO-PREVISTO-[nome] | ABSORVIDA | C5-FALTA-MAIOR-QUE-PREVISTO, `app/docs/BACKLOG.md:1923`, cobre a classificação e medida dessa classe. | — | não |
| 1739 | AUTORIDADE-DE-FOTO-AUSENTE | FEITA | Autoridade em `app/ponto/registro_batida.py:110`, leitor em `app/ponto/management/commands/marcar_foto_ausente_retro.py:74` e corte em `app/docs/CORTES.md:94`. | — | não |
| 1741 | CRON-SOMBRA-NAO-CABE | ABSORVIDA | CRON-NAO-CABE-SOMBRA-65-MIN, `app/docs/BACKLOG.md:1963`. Corredor ampliado em dezembro em `app/config/crons.py:227–242`. | — | sim |
| 1758 | O276 | ABSORVIDA | MOTOR-LE-O-TURNO, `app/docs/BACKLOG.md:2538` e `app/docs/CORTES.md:710`. Corte de 17/12 transforma previsto+4 h em aviso. Implementação anterior ainda em `app/ponto/turnos.py:1440–1461`. | — | sim |
| 1783 | O300 | DIVIDA | Feriado e marcos parcialmente alimentados. `app/ponto/calculador/periodo.py:510–517` ainda consulta régua do dia sem alimentação da janela. | não | não |
| 1787 | O304 | DIVIDA | `app/ponto/calculador/alimentacao.py:318` emite períodos sem deduplicação. `app/ponto/calculador/regras.py:278–284` soma pontualidade das cópias. | sim | não |
| 1788 | O305 | DIVIDA | `app/ponto/calculador/periodo.py:663` ainda cita offset 1604. Definição atual em `app/ponto/motor_calculo_v2.py:1950`. | não | não |
| 1794 | O311 | SEM PROVA | `app/chamados/views_cobrar.py:44–55` envia push. Falta comprovar recebimento nativo e cobrança efetiva da disputa. Sonda isolada insuficiente, exige smoke do dispositivo. [nao verificado] | — | não |
| 1795 | O312 | SEM PROVA | Existência do colaborador sintético com HE autorizável, solicitado em `app/docs/BACKLOG.md:1795`, depende dos dados. Sonda basta. [nao verificado] | — | não |
| 1798 | O315 | FEITA | Recorte P/N/C em `app/ponto/services/dia_decidido.py:410–431`. Testes em `app/relatorios/tests/test_palavra_do_dia.py:369–410`. | — | não |
| 1800 | O140-FURO-COMPOSTO | ABSORVIDA | Composição curada em `app/ponto/services/fechamento.py:120–122,423–431`. Resíduo do gravado coberto por FURO-APURADO-FALSO-EM-20378-LINHAS, `app/docs/BACKLOG.md:1822`, com medida de 17/12. | — | sim |
| 1803 | L7-AJUDA-DA-REGUA-CCT | DIVIDA | `app/templates/core/config/aplicacoes.html:35–36` conserva a ajuda como prosa do template e declara a extração pendente. | não | não |
| 1807 | NOME-EM-COMENTARIO-DE-CODIGO | DIVIDA | Comentário original anonimizado em `app/chamados/juizes.py:149–163`. Outro comentário com nome explícito permanece em `app/core/regua_cct.py:348`. | não | não |
| 1811 | O318-DIA-MISTO | FEITA | Projeção por marco em `app/chamados/services/declaracao_texto.py:456–510`, card em `app/templates/chamados/partials/_card_atendimento.html:290–304` e API em `app/api/views.py:1047–1076`. | — | não |
| 1813 | TELA-MENOR-QUE-O-GRAVADO | FEITA | Parcelas lavradas em `app/ponto/services/dia_pago.py:275–303`. Leitura em `app/ponto/services/espelho.py:839–851` e `app/relatorios/cartao_pela_celula.py:350–384`. | — | não |
| 1815 | O319 | SEM PROVA | `app/chamados/services/vigia_carimbo.py:130–140` oferece medida da gravação. Persistência após sair/voltar e fila do supervisor exigem smoke. Sonda isolada insuficiente. [nao verificado] | — | não |
| 1819 | I28-NO-V2 | MORTA | Revogação expressa no mesmo dia em `app/docs/BACKLOG.md:1819`. | — | não |
| 1825 | CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES | DIVIDA | `app/chamados/management/commands/materializar_passivo_validado.py:54–55,70–77,92–100` tem ensaio e apply, sem controle de relavratura sem plantio. | não | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | `app/relatorios/pdf_espelho.py:590–598` lê sobra e `app/ponto/services/espelho.py:779–780` identifica órfã. Falta medir atas, pares, retrato HE e candidatos restantes. Sonda basta. [nao verificado] | — | não |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | DIVIDA | Trilha implementada em `app/core/services/aplicacao_convencao.py:89–97,123–156`. Vigia de régua e tratamento da lavra existente continuam pendentes conforme `app/docs/BACKLOG.md:1828`. | sim | não |
| 1829 | DECIMO-LEITOR-A-PRACA-SAI-DA-ESCALA-DE-HOJE | ABSORVIDA | PERGUNTA-SEM-SELO, `app/docs/BACKLOG.md:817`. `app/core/regua_cct.py:328–330` consulta vínculo do dia. | — | não |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | PDF lê sobra e número pago em `app/relatorios/pdf_espelho.py:592–617`. Falta autópsia comparativa 09/10 dos dois colaboradores e confirmação do RED da estrela. Sonda basta. [nao verificado] | — | não |
| 1834 | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | DIVIDA | `app/pautas/management/commands/pauta_dia_em_aberto.py:46–60` conserva empacotador próprio, apesar do canônico em `app/pautas/services.py:126–169`. | não | não |
| 1835 | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | DIVIDA | `bin/tests/test_import_tardio_contra_o_ar.sh:23–30` continua recusando diretamente a divergência. Falta o instrumento de exceção restrita pedido em `app/docs/BACKLOG.md:1835`. | não | não |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SEM PROVA | O carimbo existe em `app/ponto/models.py:379` e é contado em `app/folha/porta_export.py:291–292`. Falta remedir os 25 dias e determinar o dono. Sonda basta. [nao verificado] | — | não |
| 1852 | SUPRA-JUIZ-AINDA-DERIVA-POR-DATA | FEITA | `app/ponto/supra_juiz.py:304` recebe o veredito de encerramento. Juiz registrado em `app/config/crons.py:2160`. | — | não |
| 1853 | LAPIDE-DO-O197-ESPERA-CORTE-QUE-JA-VEIO | FEITA | Prosa corrigida explicitamente em `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:51–62`. | — | não |
| 1857 | O325 | FEITA | Contador e escritor nomeados em `app/ponto/services/fechamento.py:2086–2139`, carimbo reposto em :1396 e comando de consulta em `app/ponto/management/commands/projecoes_vencidas.py:49–68`. Estoque atual da 09 [nao verificado]. | — | não |
| 1863 | V3-BATERIA-O-RESTO-DOS-38 | ABSORVIDA | V3-BATERIA-DE-CASOS-PELA-REGRA, `app/docs/BACKLOG.md:1763`, cortes específicos em `app/docs/CORTES.md:453–457`, tolerância em BACKLOG.md:801 e degrau HE em :1043. | — | não |
| 1870 | ITEM-4-ORFA-PELAS-LAMPADAS | FEITA | Predicado da lâmpada em `app/chamados/reconciliador.py:1263,1289`. Encerramento por evento em :1317. | — | não |
| 1878 | CASA-CHAMADO-C2 | FEITA | Lavra C8 em `app/ponto/management/commands/detectar_vinculo_divergente.py:43–52`. Fechamento condicionado à lista em `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:28–65`. | — | não |
| 1881 | CASA-ESCALA-E4 | FEITA | Predicados únicos em `app/escala/alimentacao.py:213–238`, declaração em `app/core/juizes.py:1339–1347` e assinatura C6 em `app/escala/services/cadastro_realidade.py:81–85`. | — | não |
| 1882 | CASA-ESCALA-E5 | FEITA | `vinculo_do_dia` declarado em `app/core/juizes.py:1335–1340`. Commit 90f6b54d1. | — | não |
| 1885 | TERMOMETRO-VIRA-LISTA | FEITA | Lavra C7 em `app/escala/management/commands/termometro_regua.py:61,92–94`. Fechamento restrito aos avisos presentes na lista, testado em `app/escala/tests/test_termometro_vira_lista.py:124–141`. | — | não |
| 1887 | REABRIR-PREMISSA-DO-MARCO | MORTA | Premissa do defeito refutada, com caracterização preservada em `app/chamados/tests/test_reabrir_pergunta_o_marco.py:57–73`, commit 23525d19a. | — | não |
| 1888 | CONTADOR-DE-ESCRITA-POR-CRON | FEITA | Contador em `app/chamados/services/vigia_loop.py:71–98`, placar em `bin/placar_code.sh:202–211` e verificador em `.claude/agents/verificador.md:18`. | — | não |
| 1889 | BUILDER-POR-POSTO | FEITA | Filtros e agrupamento em `app/relatorios/views.py:1509–1557`. Testes de CSV, PDF e ausência de N+1 em `app/relatorios/tests/test_builder_por_posto.py:51–106`. | — | não |
| 1890 | O249-RETRATADOR-NO-DIA-IMPERFEITO | ABSORVIDA | PAR-RELAMPAGO-A-LISTA-DO-ADMIN, `app/docs/BACKLOG.md:2655`. Auto-retratador retirado em `app/ponto/management/commands/detectar_par_relampago.py:126–128,210–285`. | — | não |

## Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 41 |
| ABSORVIDA | 13 |
| DIVIDA — dinheiro sim

[truncado em 20000 de 23634 caracteres]

## 18/12 17:20 · sessao 4955a10654cc · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: condicionar o construtor da PREVISTO ao censo de arquivos em voo | onde: app/docs/PISTA.md:48

**A/B — Conferência por item**

1. **REMEDE e ACORDA:** conferem as baixas. x_2 corrige a ACORDA, efetivamente pousada em 07/12 no merge `4f68724a8`. O cron permanece por determinação do aval. `app/docs/RELATO.md:817,1332`; `app/docs/BACKLOG.md:2965`.

2. **EV-NA-BRECHA:** 36/242 tipos e 41 colaboradores constam da medição registrada [nao verificado] em produção. O aviso não bloqueante respeita a L-091 e preserva o cadastro noturno exigido pelo corte de 27/09. `app/docs/RELATO.md:4767`; `app/docs/LEIS.md:126`; `app/docs/PROMPTS.md:166`; `app/escala/tests/test_jm_derivado.py:77`.

3. **CUSTO:** correto manter aberta. `_filho_vivo` existe e impede o disparo B1. O efeito das 13:13 pertence à outra obra. Zero ocorrências em 885 agentes [nao verificado]. Sem efeito comprovado, permanece aberta. `bin/disjuntor.py:589,692`; `app/docs/BACKLOG.md:2546`.

4. **PREVISTO:** as interfaces necessárias já existem. INTERVALO é ordem e O317 tem arquivos comuns. A ausência atual de patch em voo está [nao verificado]. **Divergência:** se O317 reabrir, deve manter construção em série enquanto houver arquivo comum, conforme o próprio x_3. Refazer a junção posteriormente não satisfaz essa condição. `app/ponto/services/fechamento.py:1106,2019`; `app/ponto/portas/celula.py:617`; `app/docs/PISTA.md:48-52`. Os 697/653/602 pares e deltas zero de x_4 [nao verificado] não alteram esta decisão.

5. **LIMPEZA:** antecipar somente o inventário cabe no aval. Preservam-se os vetos e o `!`. As 886 cópias, 490 antigas e a implementação exata de `seco.py`/`ato.py` estão [nao verificado]. `app/docs/RELATO.md:4808,5000`; `app/docs/PROMPTS.md:3883`.

**C — Lei:** a ressalva do item 4 exige correção. Os demais itens respeitam MENOS-E-MAIS, escopo literal e proteção do gravado. `CLAUDE.md:175-180,194-197`; `app/docs/LEIS.md:62,127`.

**D — PRONTO:** verificável pelo RAIAS atualizado, destino nominal do aviso, PROXIMO da PREVISTO corrigido e inventário elegível publicado no RELATO. O fechamento futuro da CUSTO exige efeito real com arquivo e hora. `app/docs/BACKLOG.md:9,834,1533,2967`; `.claude/skills/raias-e-pouso/SKILL.md:67-72`.

perguntas de lei: 0

## 18/12 17:20 · sessao d2e4b987e1dd · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas | feita 20 | absorvida 18 | divida 46 (dinheiro 7) | morta 5 | sem prova 10 | proximo: tratar as 7 dividas de dinheiro e colher as sondas pendentes | onde: app/docs/BACKLOG.md:2357–2554.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | Fatia do Retrato pousada em 04/12, BACKLOG.md:2187. Aceite agregado com zero por classe [nao verificado]. Sonda atual basta para o estado presente, laudo datado para o aceite histórico. | — | sim |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA | DIVIDA | ponto/turnos.py:1217–1225,1363–1372 ainda permite absorver saída pela pausa do template. RED pulado em ponto/tests/test_inventario_escala.py:424–448. | sim | não |
| 2362 | FDS-S1-C2-SEM-ACAO | ABSORVIDA | E4C-F5-82-FALTA, BACKLOG.md:2215, pouso c28aaafc6, RELATO.md:7512. Zero na sonda S1 [nao verificado]. | — | sim |
| 2365 | FDS-S1-C5-SO-DESLIGADO | ABSORVIDA | DESLIGADO-PORTA-DO-CHAMADO, BACKLOG.md:2351, dossiê de 13/12. Aceite S1 [nao verificado]. | — | sim |
| 2369 | INVENTARIO-RETOMA-2811-1905 | ABSORVIDA | INVENTARIO-PELA-REGRA e INVENTARIO-GERADOR, BACKLOG.md:2366,2376. Gerador em bin/gerar_inventario.py:628–647. | — | sim |
| 2370 | TESTE-DO-ESTRANHO-T1 | DIVIDA | bin/hook_stop_fila1.py:248 lê o marcador. GLOSSARIO.md:7–34 continua sem a definição pedida. | não | não |
| 2371 | TESTE-DO-ESTRANHO-T2 | DIVIDA | ARQUITETURA.mmd:286–304 descreve regeneração e disputas sem relacionar o caso 40588 aos três nomes. | não | não | [nao verificado]
| 2372 | TESTE-DO-ESTRANHO-T3 | DIVIDA | Guarda em ponto/motor_calculo_v2.py:1657–1670. Diagrama ARQUITETURA.mmd:353–358 carece dessa explicação. | não | não |
| 2373 | TESTE-DO-ESTRANHO-T4 | ABSORVIDA | TESTE-DO-ESTRANHO-DOCS, BACKLOG.md:2375. | — | não | [nao verificado]
| 2374 | TESTE-DO-ESTRANHO-T5 | ABSORVIDA | TESTE-DO-ESTRANHO-DOCS, BACKLOG.md:2375. | — | não | [nao verificado]
| 2375 | TESTE-DO-ESTRANHO-DOCS | DIVIDA | bin/handoff_sessao.sh:18 escolhe HANDOFF-SESSAO.md. HANDOFF.md:1 e HANDOFF_SESSAO.md:1 ainda são documentos completos. | não | não |
| 2404 | INVENTARIO-CLASSES-ACHADOS-1720 | ABSORVIDA | INVENTARIO-PELA-REGRA, BACKLOG.md:2366, e L-006, LEIS.md:64. Fotografia atual dos fechamentos [nao verificado]. | — | sim |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 | DIVIDA | ESC-12 persiste em ponto/turnos.py:1363–1372. CMP-14 tem RED pulado em folha/tests/test_inventario_competencia.py:556–581. AUS-03 encaminhada em BACKLOG.md:2359, 13/12. | sim | sim |
| 2406 | INVENTARIO-SECAO-TESTES | DIVIDA | bin/gerar_inventario.py:628–647 publica inventário sem classificação por tipo, mutantes e tendência semanal pedida. | não | não |
| 2407 | E4C-F5-L130-DUPLO | DIVIDA | chamados/services/validacao.py:480–490 acorda explicitamente após registrar. O registro já acorda em chamados/models.py:5353. | não | não |
| 2408 | E4C-ABSORCAO-PAR | DIVIDA | chamados/services/materializacao.py:1216,1241–1244 mantém carimbo e registro separados. chamados/models.py:5280–5294,5353. | não | não |
| 2409 | E4C-RETRATACAO-PAR | DIVIDA | chamados/models.py:2556–2563 registra e carimba separadamente. Receiver em chamados/signals.py:280–292. | não | não |
| 2410 | RELAVRA-11-DOS-50 | DIVIDA | ponto/management/commands/recalcular_fechamento.py:57–98,130–151 carece da foto de DiaPago antes da exclusão e da reversão pedidas em RELATO-ARQUIVO.md:45766,45777. Apply dos 47 [nao verificado]. | sim | não |
| 2412 | CONTADOR-ELEGIVEIS-DA-11 | DIVIDA | folha/porta_export.py:374–414 mede leitores sem publicar o contador por dono contratado em RELATO-ARQUIVO.md:45764. | não | não |
| 2413 | E4D-ATO-DE-CONCLUSAO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414, e E4D-CONTRATO-ROTA-B, BACKLOG.md:841. | — | não |
| 2415 | E4D-ENSAIO-PARA-O-CONTRATO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414. Ensaio registrado em BACKLOG.md:2211. | — | não |
| 2416 | E4D-CONTRATO-ATO-FUTURO | DIVIDA | chamados/models.py:4954–4957,5237–5261 admite criação sem PK e compensação pelo último ato. tarefa_do_dia.py:415 corta em agora. | sim | não |
| 2417 | E4D-PUREZA-CONSTANTE-DE-MODULO | DIVIDA | chamados/juizes.py:1628 ainda lê PerguntaDisputa.VIAS_FORA_DO_FATO, embora exista constante em chamados/models.py:2992. | não | não |
| 2419 | ESPINHA-NOITE-1911-0040 | FEITA | F5 pousou ce4a9887e, RELATO.md:10729. E4C-F3 pousou 433e2e57e. Selo F3-LAVRA-FOTO fechado em 13/12, BACKLOG.md:2418. | — | sim |
| 2421 | E4C-F5-CONSTROI | FEITA | Pouso ce4a9887e, RELATO.md:10729. Projeção composta em chamados/models.py:5149 e chamados/juizes.py:1638. | — | não |
| 2422 | SENTINELA-DO-SLOT | FEITA | Retorno com motivo explícito em chamados/juizes.py:359–372,391–418,437–439. | — | não |
| 2423 | RESTORE-CONFERE-RELOGIO | DIVIDA | scripts/restore_tenant.sh:2–9 executa restore sem conferir relógios. | não | não |
| 2425 | E4C-RAJADA-DA-REGENERACAO | SEM PROVA | Gatilhos em escala/signals.py:71–73,118–125. Frequência e causalidade da rajada [nao verificado]. Sonda de leitura das trilhas basta se persistidas. | — | não |
| 2426 | CLEAR-NAO-PARA-A-NOITE | FEITA | Pouso b4798cbf4. Janela e aviso em bin/orcamento_contexto.py:126–132 e bin/hook_stop_fila1.py:1347–1354,1447–1462. | — | não |
| 2444 | ROTA-D-POR-TAMANHO | DIVIDA | bin/suite.sh:518–538 calcula duração pelos últimos cinco recibos indistintamente. | não | não |
| 2446 | SONDA-ESPURIAS-RAMO2 | SEM PROVA | BACKLOG.md:2446. Resultado dos quatro lados para os 14 colaboradores [nao verificado]. Simulação em sombra com rollback basta. | — | não |
| 2447 | CUSTO-DE-COORDENACAO | DIVIDA | Pouso parcial ba5074c67 em 02/12. F4 permanece incompleta em pautas/tests/test_contract_vocabulario.py:18–35. A ESCADA tem corte posterior em BACKLOG.md:3367. | não | sim |
| 2448 | CUSTO-DE-COORDENACAO-F5 | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447–2448. Partes cobertas por PISTA3-NA-ESTEIRA, BACKLOG.md:2337, e CRON-15-FIM-0512-1100, BACKLOG.md:880. | — | não |
| 2454 | MAIS-CODEX-CUMPRE | ABSORVIDA | AGENTE-NO-MODELO-V5, BACKLOG.md:2322, e CODEX-FAZ-TUDO-WRAPPER-2, BACKLOG.md:2045. Cumprimento operacional [nao verificado]. | — | não |
| 2455 | VIGIA-LISTA-ESPACO | DIVIDA | bin/retencao_disco.py:533 mede tmp_code sem executar a retenção pedida. Espaço atual [nao verificado]. | não | não |
| 2456 | E4C-F5-DUBLE | FEITA | Helper em chamados/tests/test_pergunta_viva.py:5 e selo de conformidade em test_e4c_f5_duble_conforme.py:50–64. | — | não |
| 2457 | E4D-F5-CORRIDAS-REGISTRADAS | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2457. | — | não |
| 2458 | E4D-F5-ANCORA-FORA-CONTADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2458. | — | não |
| 2459 | E4D-F5-H4-CARIMBO-FORA-DA-TRAVA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2459. | — | não |
| 2460 | E4D-F5-ITEM-93-AUSENCIA-REJEITADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2460. | — | não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461 deixa aberta a distinção entre lavratura real e artefato do savepoint. Medir os 19 mediante ensaio com rollback. Sonda pura insuficiente. | — | não |
| 2462 | F5-H4-CAMINHO-PELA-TELA | DIVIDA | chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564–588 testa a correção administrativa sem o POST subsequente do colaborador. | não | não |
| 2463 | E4C-F5-CONTADOR-TEXTO | FEITA | Medida em chamados/services/vigia_texto_resposta.py:19–25, publicação em vigiar_fio_morto.py:297 e bin/fio_estado.py:125–126,192–194. | — | não |
| 2465 | E4C-F5-FILA-OPUS | FEITA | Leitores compostos em pergunta_no_app.py:109–114, chamados/models.py:4449–4455, fio.py:249–252. Iterator em vigia_texto_resposta.py:21. Casefold isolado [nao verificado]. | — | não |
| 2466 | E4C-F5-FILA-OPUS-B0935-SELO | DIVIDA | chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:327–330 aceita chamada com pk__in=ids inclusive exclude, e :392–405 limita o reconhecimento a um salto. | não | não |
| 2467 | E4C-F5-FILA-OPUS-B0935-CATRACA | FEITA | chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:126–140,823–842 analisa kwargs, append, extend e aliases. | — | não |
| 2468 | E4C-F5-FILA-OPUS-B0935-RELOGIO | FEITA | Fixture com instantes fixos em cortes_f2_f9_apoio.py:31–40. Reabertura usa máximo entre agora e último ato, chamados/models.py:5229–5261. | — | não |
| 2469 | E4C-F5-FILA-OPUS-B0935-COMENTARIO | DIVIDA | Comentários transitórios ainda presentes em chamados/juizes.py:1617,1791. | não | não |
| 2470 | BUG-PAR-103-MUTANTES-MAIN | DIVIDA | chamados/tests/test_bug_par_103.py:64–76,101–120 deixa abertas as distinções exigidas dos mutantes. | não | não |
| 2471 | T43-ORDEM-DE-QUERIES | DIVIDA | chamados/tests/test_e2_tarefa_do_dia.py:921–945 compara capturas sem controlar o aquecimento inicial. | não | não |
| 2472 | CRON-HOST-FORA-DO-CRONS-PY | FEITA | app/config/crons.py:345 contém o registro RAW de acorda_code.sh a cada cinco minutos. Crontab efetivo [nao verificado]. | — | não |
| 2473 | LOTE-MOTIVO-DO-SUCESSO | DIVIDA | chamados/services/validacao.py:1215–1224 ainda reaproveita mensagem do sucesso quando a releitura acusa recusa. | não | não |
| 2474 | E4B-C12-BASE-ASSINATURA | DIVIDA | e4b_c12_base.json:14 contém assinatura sem hoje. e4b_c12_verificar.py:178–199 injeta a base e test_e4b_c12_orm.py:114 passa hoje. | não | não |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | DIVIDA | escala/signals.py:145–146 chama ponto/services/fechamento.py:2019–2025, que zera o previsto de toda competência. Leitor folha/export.py:1218–1224. | sim | não |
| 2476 | CODEX-MODELO-NO-WRAPPER | DIVIDA | bin/codex_pergunta.sh:1075–1089 invoca sem modelo explícito e :796–815 registra chamada sem modelo efetivo. | não | não |
| 2477 | B3-NAO-CONTOU-A-REPROVACAO-DA-F5 | DIVIDA | bin/disjuntor.py:753–764,1460–1468 mantém identidade literal da obra. B3-POR-DELTA encerrou sem pouso, BACKLOG.md:1536. Causa histórica [nao verificado]. | não | não |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | SEM PROVA | RELATO.md:10606,11128 contém exemplos posteriores. Regularidade da série [nao verificado]. Censo de pousos contra postmortems basta por leitura. | — | não |
| 2484 | ESPURIA-TELA-C11 | FEITA | Pouso f8f9bb34e. Chip lê classe_dia em templates/ponto/espelho.html:187. | — | não |
| 2485 | ESPURIA-TELA-C11-FILA | DIVIDA | ponto/services/espelho.py:156,187,700 e templates/ponto/espelho.html:181 ainda usam folga da grade para existência do card. | não | não |
| 2487 | C11-OPUS-2-SELO-INALCANCAVEL | DIVIDA | ponto/tests/test_espelho_decidiu_icone.py:184–189,235–244 injeta combinação sem passar pela precedência de ponto/precedencia.py:381–398. | não | não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | Faixa confirmada em ponto/services/espelho.py:176–187. Correção do motivo no fila.md [nao verificado]. Leitura desse documento basta. | — | não |
| 2489 | C11-OPUS-4-CARD-DUAS-[nome] | ABSORVIDA | ESPURIA-TELA-C11-FILA, BACKLOG.md:2485, cobre a existência do card. | — | não |
| 2490 | C11-OPUS-5-CITACAO-COMMIT | DIVIDA | ponto/tests/test_espelho_decidiu_icone.py:215 ainda atribui o ramo a do_dia. Sítio correto em dia_decidido.py:400–404. | não | não |
| 2491 | CADEIA-20-PASSO-1 | FEITA | Razão em escala/orfa_classe.py:78–108, ligação em escala/utils.py:1046–1056 e lavra em ponto/services/cartorio.py:1605–1607. BACKLOG.md:2244, passo de 03/12. | — | sim |
| 2492 | AVAL-RASCUNHADO-PELO-CODEX | MORTA | Política piloto suspensa pelo SIMPLIFICA-V3, CORTES.md:656. | — | não |
| 2493 | DST-ESCRITOR-FORA-DA-PORTA | DIVIDA | ponto/services/entrada_sincronizada.py:43–47 e triagem_batida.py:619–626 ainda rejeitam diretamente. | não | não |
| 2494 | COMBOIO-1911-D | FEITA | Pouso dos dois vagões no commit 433e2e57e. | — | não |
| 2496 | REGULARIZACAO-ORDEM-DE-TRAVA | DIVIDA | ponto/services/regularizacao.py:87–104 grava sob atomic e ponto/signals.py:198–204 aciona cartório. Ordem e risco documentados em justificativa.py:127–132. | não | não |
| 2498 | QUEIMA-CODEX-E-PISTA-1911-0045 | MORTA | Rodada pontual de certificação da árvore 477a78ea5 na noite de 19/11, BACKLOG.md:2498. | — | não |
| 2500 | E4C-F2-RESSUSCITAR-ATO | FEITA | chamados/models.py:1655–1664,1780–1788 grava ato compensador REABERTURA por pergunta. | — | não |
| 2502 | CONSTRUIR-R3-C17-E-F1-NOVA | ABSORVIDA | E3-RESTO-R3, BACKLOG.md:781, e E4C-F1-NOVA-JUIZ-RESPONDIDA, BACKLOG.md:2501,837. | — | não |
| 2503 | CONSTRUIR-R3-C17-COMPLEMENTO-1 | FEITA | C17 pousado f8ee770a5, BACKLOG.md:781, e F1 B1 d0cf621ac. | — | não |
| 2506 | LOGIN-PUBLICO-HERDA-SESSAO | DIVIDA | api/views.py:209–211 e api/views_core.py:192–194 usam AllowAny com autenticação padrão, SessionAuthentication em config/settings/base.py:34–41. | não | não |
| 2509 | CLASSE-D-NA-FRENTE-DA-E4D | FEITA | Pouso 16630e80c. C5 por dia e dono em escala/services/cadastro_realidade.py:207–243. | — | não |
| 2511 | PISTA-PLACAR-POR-SUITE | MORTA | Premissa da duplicação de inteiras substituída pela ROTA-PISTA-PRIMEIRO, BACKLOG.md:2338. Roteamento em bin/suite.sh:367–390. | — | não |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA | DIVIDA | folha/porta_export.py:1381–1407 libera por carimbo do dia e tentativa concluída sem confrontar alteração dos insumos. | sim | não |
| 2514 | PORTA-MEDE-A-QUE-VAI-SAIR | DIVIDA | relatorios/management/commands/selo_leitores_no_mesmo_numero.py:77–85 seleciona somente a competência corrente. | não | não |
| 2515 | PORTA-TELA-ESTADO-NO-PREVIEW | FEITA | folha/views.py:375–376 inclui bloco_do_estado, renderizado em folha/porta_export.py:1420–1433. | — | não |
| 2517 | R1-REMEDE-1811 | MORTA | Fotografia pontual com prazo em 18/11, BACKLOG.md:2517, substituída pela medida de 24/11 em BACKLOG.md:842. | — | não |
| 2518 | S6-V3-CASO-INTERMITENTE-FERIADO | DIVIDA | Caminho V3 neutraliza feriado em ponto/calculador/alimentacao.py:613–617. O caso V3 cobre 4 h em test_feriado_um_juiz.py:831–855, enquanto o caso de 12 h está no teste do motor test_s6_intermitente_feriado.py:56,133–137. Falta o caso literal V3 pedido. | não | não |
| 2519 | S6-FILA-FERIADO-EM-DOBRA-INTERMITENTE | DIVIDA | ponto/motor_calculo_v2.py:3995–4006 entrega o parâmetro ao intermitente, que neutraliza feriados em :3881–3885. Falta a rotulagem explícita do parâmetro sem efeito. | não | não |
| 2520 | S6-FILA-PROSA-FERIADO | DIVIDA | core/contrato_feriado.py:33–38 ainda descreve o intermitente como caminho de fallback. Comportamento atual em motor_calculo_v2.py:3881–3885,1076–1087. | não | não |
| 2521 | S6-ORACULO-FERIADO-COMPLEMENTO | ABSORVIDA | APOSENTA-ORACULO-1112-1645, BACKLOG.md:2905. Lavra do oráculo ainda presente em ponto/services/fechamento.py:1510–1542, com remoção prevista pela obra sucessora. | — | sim |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | BACKLOG.md:2522 registra 37 pendentes de quatro classes. Estado atual [nao verificado]. Repetir sonda por chamado, vínculo e ação disponível. Leitura basta. | — | não |
| 2523 | PORTA-ESTADO-NA-TELA-FILA | DIVIDA | Parse e encerramento desprotegidos em selo_leitores_no_mesmo_numero.py:196–211. Prazo repartido com folha/porta_export.py:1325–1330. | não | não |
| 2524 | PORTA-FILA-VIGIA-ISOLA-LINHA | DIVIDA | folha/porta_export.py:1341–1353 percorre as tentativas sem isolamento de exceção por linha. | não | não |
| 2525 | PORTA-FILA-DOIS-CRIADORES | DIVIDA | folha/porta_export.py:1109–1112 e :1164–1168 ainda contêm dois criadores da linha diária. | não | não |
| 2526 | PORTA-FILA-RELOGIO-POR-ATO | DIVIDA | folha/porta_export.py:1067–1068 lê agora duas vezes na transição. Dia e instante também são obtidos separadamente em :1103–1106. | não | não |
| 2528 | PORTA-INSTRUMENTO-POUSO | FEITA | Chamador efetivo de porta_export_falhou_hoje em bin/recusa_estado.py:59–68, com selo em bin/tests/test_recusa_estado.sh:50–55. | — | não |
| 2533 | PAGA-COM-CHAMADO-EM-ANALISE | ABSORVIDA | COMPETENCIA-PAGA-UM-JUIZ, BACKLOG.md:2531, cobre a competência paga e a guarda do fio. Passo f11 em 11/12. Estado dos 13 chamados [nao verificado]. | — | sim |
| 2536 | V2-I2-FILA | DIVIDA | ponto/motor_calculo_v2.py:1127–1144 ainda usa entrada crua no split, contra pontas efetivas em calculador/alimentacao.py:97. esmeril_espelho.py:181–188 conserva derivação pela entrada do período. | sim | não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | BACKLOG.md:2537 declara a ata histórica irrecuperável. Recuperar fotografia ou trilha da lavra anterior e comparar com minutos atuais. Sonda atual isolada insuficiente. | — | não |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | Há mapa posterior e matriz, RELATO.md:954,990–991, mas entrega integral das quatro partes do contrato [nao verificado]. Conferência do dossiê basta por leitura. | — | sim |
| 2542 | TRIAGEM-DA-TRAVA-B | MORTA | Guarda proposta expressamente retirada pelo aval POS-REDEFINICAO-1935, BACKLOG.md:2542. | — | não |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | SEM PROVA | Medição estática atual confere os censos com as bases em bin/esmeril_chamado_censo_de_hoje.txt:2,33 e bin/esmeril_turno_censo_de_hoje.txt:6,35,37. Atomicidade tem uma porta sem cobertura nominal, abaixo do teto 5 de test_atomicidade_da_porta.sh:106–122. Veredito do quarto selo depende de git blame, test_hora_da_secao_nao_e_futura.sh:55–68, [nao verificado]. Leitura com histórico basta. | — | não |
| 2544 | MOTOR-TURNO-INSTR-FILA | DIVIDA | bin/turno_do_par_estado.py:50,70 trunca listas sem marca de corte. core/medida_turno_do_par.py:443 publica ilegíveis como lista vazia. | não | não |
| 2552 | HOLERITE-CAMPO-MATCH-LIVRE | FEITA | Commit daa67c803 de 06/12. Lista fechada e validação em holerite/motor.py:172–188,215. | — | sim |
| 2553 | PLACAR-LIVENESS | DIVIDA | Contrato dos cinco indicadores em RELATO-ARQUIVO.md:47549–47554. Composição do ESTADO em bin/gerar_estado.py:290–355 carece do placar contratado. | não | não |
| 2554 | FIO-COM-ASSENTO-E0-V3 | FEITA | Quadro entregue e conferido, RELATO-ARQUIVO.md:47516. Desenho rejeitado posteriormente, BACKLOG.md:2554. | — | não |

## Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 20 |
| ABSORVIDA | 18 |
| DIVIDA | 46 |
| MORTA | 5 |
| SEM PROVA | 10 |
| **TOTAL** | **99** |

Das 46 dívidas, **7 são de dinheiro e 39 são de outras naturezas**, conforme classificação individual acima.

`passo-depois=não` significa ausência de passo posterior a 30/11 comprovado pelo material disponível. A cópia não forneceu histórico Git acessível. Confirmação independente dos commits citados somente no anexo [nao verificado]. [nao verificado]

## Dívidas — dinheiro=sim (7)

- **2358 — FDS-C6-ESC12-SAIDA-NA-PAUSA.** Impedir que a saída de turno sem pausa declarada seja absorvida como pausa. `ponto/turnos.py:1363–1372`.
- **2405 — INVENTARIO-CLASSES-SEM-OBRA-T2.** Curar ESC-12 e a contagem de DSR após desligamento. `ponto/turnos.py:1363–1372`, `folha/tests/test_inventario_competencia.py:556–581`.
- **2410 — RELAVRA-11-DOS-50.** Implementar foto anterior à exclusão de DiaPago e reversão pelo comando de recálculo. `ponto/management/commands/recalcular_fechamento.py:57–98,130–151`.
- **2416 — E4D-CONTRATO-ATO-FUTURO.** Fechar o contrato temporal do ato e eliminar a divergência entre compensação e leitura no instante corrente. `chamados/models.py:4954–4957,5237–5261`.
- **2475 — INVALIDAR-PREVISTO-ALCANCA-EXPORTADA.** Proteger o previsto das competências entregues contra a invalidação geral. `ponto/services/fechamento.py:2019–2025`.
- **2512 — PORTA-EXPORT-FOTO-NAO-INVALIDA.** Invalidar a conferência quando os dados conferidos mudarem no mesmo dia. `folha/porta_export.py:1381–1407`.
- **2536 — V2-I2-FILA.** Unificar pontas temporais usadas no split de HE noturna e corrigir as derivações de dia remanescentes. `ponto/motor_calculo_v2.py:1127–1144`, `calculador/alimentacao.py:97`, `esmeril_espelho.py:181–188`.

## Dívidas — dinheiro=não (39)

- **2370 — TESTE-DO-ESTRANHO-T1.** Documentar o marcador ORDEM-VIVA-TOPO. `GLOSSARIO.md:7–34`. [nao verificado]
- **2371 — TESTE-DO-ESTRANHO-T2.** Relacionar o caso 40588 e suas três denominações no diagrama. `ARQUITETURA.mmd:286–30

[truncado em 20000 de 25303 caracteres]

## 18/12 17:19 · sessao 65f5ca831ff3 · - · - · origem=Ronald (tmux)

TELA-01–65 conferidos: **46 válidos, 17 curados/conformes e 2 inconclusivos**. Dos 17 curados/conformes, seis saíram formalmente do registro. Os restantes ainda têm entrada em `core/juizes.py:770-944`.

As seis baixas formais são:

- TELA-03 — O200, `6c53bc46`. `app/docs/BACKLOG.md:1651`.
- TELA-09 — UI-PAINEL/DASHBOARD-V2, projeção compartilhada. `app/docs/BACKLOG.md:1309-1310`. Commit específico da baixa [nao verificado].
- TELA-21 — EXPIRACAO-DA-ABERTA-COPIA-ANTIGA, `f002d6da7`, pouso `20fc5accd`. `app/docs/RELATO.md:783,1216`.
- TELA-31 — O254, Marco B, 12/10. `app/docs/TICKETS.md:164`.
- TELA-38 — FLUXO 2 M4, `8730e310`.
- TELA-39 — FLUXO 2 M3, `abc33bca`. Ambos em `app/docs/RELATO-ARQUIVO.md:50898` e `app/core/juizes.py:843-852`.

As tabelas por tela, evidências individuais e candidatos à troca simples de leitor foram encaminhados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:17 · sessao 6b2628879838 · - · - · origem=Ronald (tmux)

**Dono por escopo histórico, sem dupla contagem**

| Família | Itens | Escopo escrito |
|---|---:|---|
| Tela | 117 | O31, ESTEIRA-RETA-FINAL. Transferidos à sessão pelo FABRICANTE-DESLIGADO, por pergunta. |
| Portas | 124 | O31, CENSO-PORTAS e smoke JS-CINTURAO. Mesma transferência. |
| Feriado/prazo | 13 | S6 e validação posterior O243. |
| Ausência, célula, turno, fechamento e batida | 24 | Espinha O134, contratos O35, S2–S7 e S-BATIDA. Todos baixados do registro atual. |
| **Total** | **278** | |

Fontes: `app/docs/BACKLOG.md:1489,1493,1583,1670`; `app/docs/CORTES.md:383`; `app/docs/TICKETS.md:611,955–976,1104,1132,1143`; `app/docs/PROMPTS.md:33`; `app/core/juizes.py:733–740,1065–1072`.

A O31 expressamente manda agrupar os leitores por pergunta. O corte FABRICANTE-DESLIGADO restitui à sessão a execução de tela e portas. Não encontrei obra ativa que assuma a quitação integral dos 241 itens dessas famílias. A ausência de uma obra individual para cada sítio remanescente é [nao verificado].

A ESMERIL-V2 tem escopo próprio de auditoria, propriedades, estrutura Python, segurança, front, código morto, testes e fiscalização de leitores em laços ou recalculando lavra. Seu disparo é manual, depois do 20/20 e da palavra de Ronald. O243 contempla expressamente feriado/prazo e os demais setores críticos, exceto batida. `app/docs/BACKLOG.md:1932,1670`; `app/docs/CORTES.md:509,645`.

**19/20:** a autoridade é `app/core/contratos_estruturais.py:1043–1069`. Sete famílias × três contratos + GLOBAL − dois contratos de parâmetro das famílias sem cadastro, pela L-100. As exceções declaradas são fiscalizadas pelo selo `app/core/tests/test_selo_contratos_estruturais.py:23–43,73–97`.

Os 24 itens antigos das famílias da matriz integravam suas exceções. As outras 254 entradas (117 + 124 + 13) pertencem a contadores independentes. Os 242 remanescentes não alteram diretamente o 19/20.

A célula vermelha é **turno/marcos × um juiz por pergunta**, pois ainda existe `DIVIDA_DIA_DA_BATIDA`. A lista tem **48 sítios J**, contados pelos ordinais declarados, incluindo 14 no motor. A baixa exige a obra DIA-DA-BATIDA-JUIZ-UNICO, com prova pelo selo. `app/core/contratos_estruturais.py:225–249`; `app/ponto/tests/test_contract_no_batida_date.py:150–424,426–445,635–641`; `app/docs/BACKLOG.md:1925,1928`.

A célula chamado × juiz já está verde mediante a CADEIA p4. `app/core/contratos_estruturais.py:265–275`; `app/docs/BACKLOG.md:2115`.

**Portões:** a regra literal do gerador é de setembro. O dinheiro atualmente segue a competência guardada, o ESPELHO-ONLINE e a zona inviolável do motor. O smoke depende do caminho de front realmente alterado. Nova obra exige as três perguntas da ENTRADA-DE-OBRA. `bin/gerar_backlog.py:29–61`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–37`; `.claude/skills/front-ui/SKILL.md:15–17`; `CLAUDE.md:189–191,233–239`.

## 18/12 17:17 · sessao 4a60d8313ead · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 2444 | ROTA-D-POR-TAMANHO | DIVIDA | bin/suite.sh:518-538 usa os últimos cinco recibos indistintamente. | não | não |
| 2446 | SONDA-ESPURIAS-RAMO2 | SEM PROVA | BACKLOG.md:2446. Falta resultado comparativo dos 14 na sombra. Ensaio com rollback basta [não verificado]. | — | não |
| 2447 | CUSTO-DE-COORDENACAO | DIVIDA | Merge ba5074c67 prova avanço. F4 ainda pendente em app/pautas/tests/test_contract_vocabulario.py:18-35, que varre os diários de máquina. | não | sim |
| 2448 | CUSTO-DE-COORDENACAO-F5 | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447-2448. | — | não |
| 2454 | MAIS-CODEX-CUMPRE | ABSORVIDA | AGENTE-NO-MODELO-V5, BACKLOG.md:2322, e CODEX-FAZ-TUDO-WRAPPER-2, BACKLOG.md:2045. | — | não |
| 2455 | VIGIA-LISTA-ESPACO | DIVIDA | bin/retencao_disco.py:324-335,533 apenas mede tmp_code. | não | não |
| 2456 | E4C-F5-DUBLE | FEITA | app/chamados/tests/test_pergunta_viva.py:5 e test_e4c_f5_duble_conforme.py:50-64. | — | não |
| 2457 | E4D-F5-CORRIDAS-REGISTRADAS | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2457. | — | não |
| 2458 | E4D-F5-ANCORA-FORA-CONTADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2458. | — | não |
| 2459 | E4D-F5-H4-CARIMBO-FORA-DA-TRAVA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2459. | — | não |
| 2460 | E4D-F5-ITEM-93-AUSENCIA-REJEITADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2460. | — | não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461. Comparar lavratura real e savepoint dos 19. Precisa ensaio em sombra com rollback [não verificado]. | — | não |
| 2462 | F5-H4-CAMINHO-PELA-TELA | DIVIDA | app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564-588 termina antes do POST subsequente do colaborador. | não | não |
| 2463 | E4C-F5-CONTADOR-TEXTO | FEITA | app/chamados/services/vigia_texto_resposta.py:19-25 e bin/fio_estado.py:192-194. | — | não |
| 2465 | E4C-F5-FILA-OPUS | FEITA | app/chamados/services/pergunta_no_app.py:109-114, chamados/models.py:4449-4455, fio.py:249-252; iterator em vigia_texto_resposta.py:21; selo de nomes em test_e4c_f5_selo_chamada.py:70-124; universo removido em test_e4c_f5_contador_texto.py:68-71. Casefold [não verificado]. | — | não |
| 2466 | E4C-F5-FILA-OPUS-B0935-SELO | DIVIDA | app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:327-330 aceita chamada com pk__in independentemente da operação, e 392-405 segue apenas um salto. | não | não |
| 2467 | E4C-F5-FILA-OPUS-B0935-CATRACA | FEITA | app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:126-140,823-842 cobre kwargs, append e extend. | — | não |
| 2468 | E4C-F5-FILA-OPUS-B0935-RELOGIO | FEITA | app/chamados/models.py:4849,5229-5261 garante a ordem temporal do ato compensador, inclusive com relógio anterior ao instante da fixture. | — | não |
| 2469 | E4C-F5-FILA-OPUS-B0935-COMENTARIO | DIVIDA | app/chamados/juizes.py:1617,1791 mantém comentários Transitório B/C. | não | não |
| 2470 | BUG-PAR-103-MUTANTES-MAIN | DIVIDA | app/chamados/tests/test_bug_par_103.py:64-76,101-120; a lista é recomposta pelo contador em chamados/management/commands/bug_par_103.py:86,143-151. | não | não |
| 2471 | T43-ORDEM-DE-QUERIES | DIVIDA | app/chamados/tests/test_e2_tarefa_do_dia.py:921-945 compara capturas sem aquecimento. Execução atual [não verificado]. | não | não |
| 2472 | CRON-HOST-FORA-DO-CRONS-PY | FEITA | app/config/crons.py:345 registra o cron de acorda_code.sh. Crontab efetivo [não verificado]. | — | não |
| 2473 | LOTE-MOTIVO-DO-SUCESSO | DIVIDA | app/chamados/services/validacao.py:1215-1224 reutiliza mensagem de sucesso no ramo recusado. | não | não |
| 2474 | E4B-C12-BASE-ASSINATURA | DIVIDA | app/chamados/tests/e4b_c12_base.json:14, e4b_c12_verificar.py:178-199, test_e4b_c12_orm.py:114. Assinatura congelada sem hoje. | não | não |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | DIVIDA | app/escala/signals.py:145-146, ponto/services/fechamento.py:2019-2025 e folha/export.py:1218-1224. | sim | não |
| 2476 | CODEX-MODELO-NO-WRAPPER | DIVIDA | bin/codex_pergunta.sh:1075-1078,1088-1089 executa sem modelo explícito e trilha em 796-815 não registra modelo. | não | não |
| 2477 | B3-NAO-CONTOU-A-REPROVACAO-DA-F5 | DIVIDA | bin/disjuntor.py:753-764,1460-1468 mantém chave literal. B3-POR-DELTA foi encerrada sem pouso, BACKLOG.md:1536. | não | não |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | SEM PROVA | .claude/skills/cura-e-selos/SKILL.md:58 exige linha. Cruzar série de pousos e postmortems por leitura basta [não verificado]. | — | não |

Contagem 28 obras, 6 feitas, 6 absorvidas, 13 dívidas (1 dinheiro), 0 mortas, 3 sem prova.

ESCADA não constitui dívida da CUSTO, pois sua permanência consta de bin/disjuntor.py:30-34 e o aval posterior reforça a decisão em BACKLOG.md:3367. O saldo da CUSTO decorre da F4.

## 18/12 17:17 · sessao 637ac7c7ef80 · - · - · origem=Ronald (tmux)

**TELA-66 a TELA-117: 52 itens.** Encontrei 38 sítios com cálculo próprio ou saldo residual e 14 curados, aposentados ou cujo marcador corresponde a outra pergunta. (`core/juizes.py:945-1061` e referências individuais enviadas ao agente principal.)

- **14 curados ou conformes:** 66, 82, 85, 87, 91, 93, 94, 95, 100, 101, 104, 105, 109, 114.
- **38 válidos ou residuais:** 67–81, 83, 84, 86, 88–90, 92, 96–99, 102, 103, 106–108, 110–113, 115–117.

As três baixas efetivas do registro neste recorte são T66, T100 e T101, documentadas nas lápides `core/juizes.py:945-947,1017-1022`. Os demais curados precisam de conferência documental para eventual baixa.

A T77 tem conexão direta com a escrita da ausência. A T110 e T115 podem exibir horas de outra janela de apuração. A ocorrência atual em produção permanece [nao verificado]. `templates/ponto/partials/painel_ausencia.html:159`, `ponto/views.py:3059`, `ponto/services/ausencia.py:742`, `relatorios/views.py:68-96,533-558`.

A tabela por tela, as rotas e as evidências de cada item foram entregues ao agente principal por mensagem. Nenhum arquivo foi alterado.

## 18/12 17:17 · sessao 933aa9bc9e36 · - · - · origem=Ronald (tmux)

Auditoria das 27 obras concluída e enviada ao agente principal, incluindo a revisão de O68, O88, PAR-NAO-ADJACENTE e dos passos posteriores a 30/11. Nenhuma escrita realizada.

## 18/12 17:16 · sessao b54080b0ce4c · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 5 | proximo: devolver ao construtor e resolver a precedencia L-099/L-129 | onde: app/folha/portas_retencao.py:364

## BLOQUEIA

### 1. Segundo juiz do fio do dia

A publicação da Folha substitui a resposta do C19 por uma porta administrativa fabricada localmente. O C19 continua atribuindo o dia ao colaborador quando existe pergunta exigível no app. `app/folha/portas_retencao.py:362-376`, `app/chamados/services/tarefa_do_dia.py:815-846`

O próprio teste certifica a divergência. Exige pergunta pendente no app, fio `colab` no C19 e fio `admin` na Folha para **o mesmo dia**. `app/folha/tests/test_dono_cadastral_do_dia.py:151-164`

O contraponto de produção está no anexo `x_4_medida.txt:5`, que informa fio `colab` em 16/12.

A L-129 continua registrada e determina que o dia com pergunta devida pelo colaborador pertence ao colaborador. O corte posterior exige que essa precedência resida dentro da tarefa do dia. A revogação específica para folga indefinida está [nao verificado]. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:565-567`

O aval x_3 autoriza corrigir a contradição e encaminhar CADASTRO à lista, mas a precedência operacional permanece sem conciliação com a L-129. `x_3_aval.txt:3`

### 2. A C15 coloca a data no dicionário e a esconde do admin

A assinatura contém `data`, mas seu `detalhe` recebe somente o texto do aviso. A interface e o PDF da lista apresentam `detalhe`, sem apresentar a chave `data`. `app/escala/services/cadastro_realidade.py:676-679`, `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1402-1405`

**Contraexemplo:** os dias 13/12 e 16/12, pertencendo ao mesmo vínculo, produzem duas assinaturas visualmente idênticas, inclusive no endereço do Plano de Folgas. O admin continua sem identificar qual data cada assinatura representa. `app/folha/portas_retencao.py:366-374`, `app/chamados/services/tarefa_do_dia.py:945-950`

O teste verifica `dias_na_lista` e os parâmetros da URL, mas deixa escapar a ausência da data na apresentação. `app/folha/tests/test_dono_cadastral_do_dia.py:249-270`

### 3. C14 + C15 derruba a lista ou consulta o dia errado

`um_dono_por_dia` introduz o ramo `if publicado`, que pula a inicialização de `dia`. Na sequência, a remoção da C14 usa essa variável. `app/escala/services/cadastro_realidade.py:1285-1307`

**Contraexemplo concreto:** 

- A lavra C14 encontra uma batida sem vínculo. `app/escala/services/previsto_cego.py:149-156`
- O admin cadastra o vínculo histórico, ainda sem folga definida, e o Retrato publica C15 para aquela data. `app/folha/portas_retencao.py:339-376`
- A lista reúne a C14 anterior com a C15 nova. Se nenhuma iteração anterior inicializou `dia`, ocorre `UnboundLocalError`. Caso contrário, a consulta utiliza a data da iteração anterior e pode conservar ou excluir indevidamente a C14. `app/escala/services/cadastro_realidade.py:1268-1309`

Existe inclusive um selo anterior que exige a remoção seletiva da C14 depois da correção do vínculo. `app/escala/tests/test_o143_batida_sem_vinculo.py:485-508`

A falha é alcançável pelos produtores reais. Sua ocorrência nominal em produção está [nao verificado].

### 4. A foto antiga vence o juiz atual no desempate da lista

A regra F6 exige consultar novamente o juiz quando lavras de horários diferentes discordam. O ramo novo dá precedência incondicional à C15 gravada. `app/escala/services/cadastro_realidade.py:1250-1258,1285-1304`

**Contraexemplo:** o Retrato registra CADASTRO pela folga ausente. Depois da regularização da folga, uma lavra C9 mais recente identifica BATIDA pela marcação ímpar. A C15 antiga sobrescreve o dono da C9 e muda a ação oferecida ao admin. `app/ponto/services/teto_na_lista.py:67-86`, `app/ponto/management/commands/e6_oraculo.py:98-110`, `app/escala/services/cadastro_realidade.py:1135-1139,1285-1309`

O desempate contradiz o contrato documentado da própria função. A quantidade de dias afetados está [nao verificado].

### 5. A relavra automática modifica o Retrato de competência entregue

O cron executa `lavrar_retrato_folha --apply`. Seu universo contém a competência anterior e a atual, sem exclusão por entrega. A escrita substitui `linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/retrato_folha.py:1464-1479`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79`

**Contraexemplo:** competência anterior entregue, com fotografia antiga contendo aviso CADASTRO e fio `colab`. A rodada automática posterior ao deploy grava o novo fio `admin` e o novo endereço sobre aquela fotografia. [nao verificado]

A exigência de preservar a fotografia gravada da exportada fica descumprida. O teste apresentado verifica apenas a leitura da gaveta, sem executar o lavrador após a entrega. `app/folha/tests/test_dono_cadastral_do_dia.py:291-318`

O alcance financeiro desse problema é distinto, conforme item 5 abaixo. A situação de entrega das competências do anexo x_4 está [nao verificado].

### 6. O predicado pode substituir a ação de outra causa de retenção

A publicação nova testa qualquer `espelho_indefinida` com defeito mensal de folga. O veredito `indefinida` também é produzido por `PARCIAL_SEM_PERIODO`. `app/folha/portas_retencao.py:339-376`, `app/escala/models.py:1773`

**Contraexemplo:** dia de vínculo 6x1 sem folga definida e ausência parcial aprovada sem período declarado. O cartório pode produzir `PARCIAL_SEM_PERIODO`. A autoridade de ações privilegia a conferência da ausência nesse caso. O ramo novo troca essa ação pelo Plano de Folgas. `app/ponto/supra_juiz.py:437-441`, `app/folha/portas_retencao.py:14-18,48-53,114-131`

A correção da folga pode deixar intacta a causa pela qual aquele dia foi retido. A ocorrência dessa combinação específica em produção está [nao verificado].

### 7. Ausência de publicação cadastral é lida como ausência de pendência

A C15 ignora silenciosamente retrato inexistente e registro sem `aviso_cadastral` singular. Nenhum estado de falta de medida acompanha o resultado. `app/escala/services/cadastro_realidade.py:666-683,1081-1082`

**Contraexemplo:** fotografia anterior ao diff, com `avisos_cadastrais` na linha e fio `colab` na publicação diária. A gaveta continua mostrando a contradição original e a lista não recebe C15. `app/folha/retrato_folha.py:582-584,1097-1104`

O dado de produção fornecido registra 290 dias na competência 12 e 210 na 11, todos sem presença datada na lista. `x_4_medida.txt:2-4`

A relavra automática pode curar essa situação nas competências cobertas. A cobertura efetiva após o deploy e a existência de fotografia nova estão [nao verificado]. [nao verificado]

## FILA

| Achado | Contraexemplo e prova |
|---|---|
| F1 — Endereço ausente | Uma publicação com aviso singular e `enderecos=[]` provoca `ValueError` no desempacotamento. Sem a chave, `KeyError`. A exceção sobe da lista inteira. O escritor cadastral atual produz um endereço na lavra normal. Produtor dessa fotografia incompleta [nao verificado]. `app/escala/services/cadastro_realidade.py:671-679,1081-1082`, `app/folha/portas_retencao.py:371-396` |
| F2 — Assinaturas repetidas | C11 e C15 são acrescentadas independentemente. O teste fabrica um terminal sem porta e exige sua presença na C11, produzindo também C15 para a data. A ocorrência simultânea sem os mocks está [nao verificado]. `app/escala/services/cadastro_realidade.py:1076-1082`, `app/folha/tests/test_dono_cadastral_do_dia.py:319-343` |
| F3 — Contagens da linha mista | No recorte de uma data Admin, o rótulo pode continuar dizendo `Admin (2) / Colab (1)`, enquanto a coluna conta um dia. A união também concatena datas sem agregar `dias` e `saldo`. `app/folha/retrato_folha.py:580-604,1013-1024,1392-1440` |
| F4 — Permissão da lista | A gaveta filtra a oferta pelo direito de editar escalas. A lista apresenta a URL da C15 sem esse filtro. Um leitor autorizado da lista pode receber a oferta de uma tela cuja edição lhe é vedada. O POST conserva sua guarda. `app/colaboradores/views.py:1003-1006`, `app/escala/views.py:758-767`, `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/views_plano_folgas.py:133-135,180-182` |
| F5 — Entrega parcial | A exclusão C15 é por empresa e competência inteira. O TXT pode ter sido entregue com colaboradores retidos fora dele. A Pauta DP cadastral existente cobre apenas o beco C11. A destinação dos demais retidos após entrega parcial exige definição. `app/escala/services/cadastro_realidade.py:664-665`, `app/folha/views.py:228-238,278-288`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:98-109` |

## 1. UM DONO — censo dos leitores

| Leitor | Resposta depois do diff |
|---|---|
| Resumo e detalhe da gaveta | Leem a publicação cadastral gravada. `app/folha/retrato_folha.py:1097-1114,1175-1197` |
| PDF e Raio-X | Leem o rótulo comum de `desenho_do_led`. `app/folha/views_retrato.py:444-455,534-542` |
| Retenção individual | Executa novamente `publicacoes_dos_dias`, com insumos atuais. Pode divergir temporalmente da fotografia. `app/folha/fora_da_folha.py:341-359` |
| Lista admin | Lê a C15 gravada, sujeita aos bloqueios 2–4 e 7. `app/escala/services/cadastro_realidade.py:646-683,1285-1309` |
| App e cobrança | Continuam lendo a pergunta viva e pendente. `app/chamados/services/pergunta_no_app.py:69-78,107-131`, `app/chamados/services/cobranca.py:47-48` |
| Cartão do chamado | Conserva a exigibilidade e a guarda de validação próprias da pergunta. `app/chamados/services/fio.py:380-387,435-444` |
| Contadores de chamados | Continuam pela partição de verbos. `app/chamados/services/painel.py:227-232`, `app/core/management/commands/lavrar_badge_navbar.py:68-76` |
| Vigia do fio | Continua priorizando a porta do C19 antes de examinar a lista administrativa. `app/chamados/services/vigia_fio.py:644-668` |

Portanto, a publicação comum foi obtida dentro de parte da Folha. A unidade colab-dia continua dividida entre autoridades operacionais, conforme bloqueio 1.

## 2. SEMÂNTICA

| Campo | Escritor e significado | Leitores |
|---|---|---|
| `dono` da linha | `montar_linhas` grava o fio agregado da pessoa. `app/folha/retrato_folha.py:1308-1331` | `fio_da_linha`, `dono_da_linha`, filtros e LED. `app/folha/retrato_folha.py:478-537,662` |
| `fio`, `dono` do registro | `publicacao_da_retencao` grava fio e balde de responsável daquele dia. `app/folha/portas_retencao.py:378-396` | Agregação da retenção e rótulos datados. `app/folha/fora_da_folha.py:261-282`, `app/folha/retrato_folha.py:588-594` |
| `acao` | Verbo, rota, ausência e eventualmente alvo e turno. `app/folha/portas_retencao.py:149-155,381-396` | Leitura dos verbos da foto e retenção individual. `app/folha/portas_retencao.py:226-254`, `app/folha/fora_da_folha.py:357-359` |
| `enderecos` | Oferta estruturada com rota, consulta, argumentos e data. `app/chamados/services/tarefa_do_dia.py:908-915` | Gaveta, links e C15. `app/folha/portas_retencao.py:287-294,419-428`, `app/escala/services/cadastro_realidade.py:674-679` |
| `destinos` | Referências resumidas `tela/id`. Para Plano de Folgas, o ID continua sendo o da empresa. `app/folha/portas_retencao.py:385-396` | Compatibilidade com fotografias anteriores. `app/chamados/services/tarefa_do_dia.py:1103-1129` |
| `aviso_cadastral` | Resposta L-099 com `dono=CADASTRO`, data e texto. `app/folha/portas_retencao.py:364-370` | C15, rótulos e detalhe da gaveta. `app/escala/services/cadastro_realidade.py:671-679`, `app/folha/retrato_folha.py:582-594,1099-1104` |
| `avisos_cadastrais` | Projeção dos avisos singulares feita na lavra. `app/folha/retrato_folha.py:1249-1253,1342-1343` | Compatibilidade da gaveta com a foto antiga. `app/folha/retrato_folha.py:1097-1104` |
| `tarefas_retencao` | Publicações diárias e bloqueios produzidos pelas fontes da Folha. `app/folha/retrato_folha.py:1310-1332` | Gaveta, lista, resumo e destinos da fotografia. `app/folha/retrato_folha.py:1074-1127`, `app/escala/services/cadastro_realidade.py:670-679` |

Há três vocabulários em uso. O fio agregado, o responsável operacional e a categoria de divergência da L-099. O diff aproxima seus rótulos pela substituição da porta, mas ainda conserva autoridades operacionais divergentes. `app/folha/retrato_folha.py:215-240`, `app/folha/portas_retencao.py:364-396`

**Data:** sai da célula retida e identifica o dia da jornada. O mês e o ano da oferta cadastral são os do calendário civil dessa data, inclusive quando a competência atravessa meses. `app/folha/export.py:1447-1488`, `app/chamados/services/tarefa_do_dia.py:945-950`, `app/escala/models.py:1388-1397`

## 3. FOTO

- **Antiga:** conserva fio e aviso separados. A própria fixture exige `Colab` junto do aviso CADASTRO. `app/folha/tests/test_dono_cadastral_do_dia.py:300-313`
- **Nova mista:** o exemplo de duas datas Admin e uma Colab produz `Admin (2)` e `Colab (1)`. O balde, a cor e o filtro permanecem agregados pela escada da pessoa. `app/folha/retrato_folha.py:580-641`, `app/folha/fora_da_folha.py:98-116`
- **União:** agrega os fios das partes e concatena as publicações. A primeira parte deixa de determinar sozinha o dono. Permanecem as limitações F3. `app/folha/retrato_folha.py:1013-1024`
- **DP sem edição de escala:** vê Admin, aviso cadastral e “Sem acesso à tela da ação”. A URL é filtrada na gaveta. `app/folha/portas_retencao.py:290-294`, `app/folha/retrato_folha.py:1085-1104`
- **Usuário sem acesso ao Retrato:** o bloco da gaveta fica ausente. `app/colaboradores/views.py:981-992,1083-1091`, `app/templates/colaboradores/partials/painel_colaborador.html:26`
- **Sem vínculo:** o defeito cadastral de folga não é publicado e permanece a resposta do C19. O encaminhamento existente para veredito indefinido sem vínculo é a tela Vínculo da escala. `app/folha/portas_retencao.py:14-19,340-349`

## 4. LISTA — efeitos nos demais consumidores

`dias_na_lista` reúne assinaturas por `(colab_id, data)`, portanto duas assinaturas não duplicam a chave do dia. Os contadores de ocorrências continuam contando cada assinatura. `app/escala/services/cadastro_realidade.py:1183-1186,1327-1350`

O reatamento permanece consultando diretamente o predicado C11. Sua seleção de perguntas não recebe C15. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`

O alarme muda. Um dia sem porta encontrado agora como CADASTRO na lista passa ao balde `fio_do_admin` e sai do conjunto `fio_morto`. `app/chamados/services/vigia_fio.py:273-274,428-443`

O backfill E4b consome os dias `sem_porta` desse censo. Logo, a nova classificação também pode retirar dias de seu plano de atuação. Quantidade e efeitos sobre disputas reais [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-83,412-437`

Os fechadores de avisos e chamados de vínculo filtram respectivamente C7 e C8. A inclusão de C15 não amplia diretamente seus candidatos. `app/escala/management/commands/fechar_avisos_regua_na_lista.py:28-34`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:36-43`

## 5. DINHEIRO

**Nenhuma alteração direta de minuto ou valor foi identificada no caminho do TXT.**

O caminho continua sendo:

1. `classificar_export` consulta os motivos do retentor. `app/folha/export.py:1096-1101`
2. O retentor lê o veredito da célula e devolve os dias. `app/folha/export.py:1356,1432-1499`
3. `montar_linhas_export` seleciona os itens que entram e utiliza os valores dos fechamentos. `app/folha/export.py:826-850`
4. O ato de exportar registra o arquivo pelas portas existentes. `app/folha/views.py:182-188,235-238,277-281`

A nova publicação fica a jusante da classificação, em `fora_da_folha`. `app/folha/fora_da_folha.py:151,218-258`

O gravado financeiro e o arquivo não são escritos pela relavra do Retrato. Sua escrita é sobre `RetratoFolha`, conforme bloqueio 5. `app/folha/management/commands/lavrar_retrato_folha.py:77-79`

Igualdade monetária da frota, hashes dos TXT e efeitos indiretos decorrentes da mudança dos candidatos do backfill [nao verificado].

## 6. LEIS

- L-099 está atendida na classificação da folga indefinida como CADASTRO, inclusive com batidas ímpares. `app/ponto/management/commands/e6_oraculo.py:77-83,98-110`
- L-129 e o corte E3-V10-DEGRAU-DONO-E-PORTA entram em conflito com o novo fio fabricado fora do C19. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:567`
- O registro da autoridade C19 continua atribuindo a ela a resposta sobre ações exigíveis, responsáveis e portas. `app/core/juizes.py:152-158,313`
- A regra específica da C11 permanece no predicado anterior. A precedência entre assinaturas diverge do contrato F6. `app/escala/services/cadastro_realidade.py:494-609,1250-1258,1285-1309`

## 7. SELO

O anexo x_9 informa controle de 20 testes verdes, RED com 18 falhas e todos os mutantes apresentados mortos. A razão exata de cada falha, sem os tracebacks, está [nao verificado]. `x_9_red_mutantes.txt:1-13` [nao verificado]

Os testes de endereço, proprietário, permissão e cardinalidade têm asserções de dados e comportamento. `app/folha/tests/test_dono_cadastral_do_dia.py:126-147`, `app/folha/tests/test_bo_deise_destrava.py:172-187`

Há lacunas relevantes nos selos:

- O teste denominado dono único confirma dois donos operacionais. `app/folha/tests/test_dono_cadastral_do_dia.py:151-164`
- A C11 é exercitada mediante supressão artificial da oferta do DP. A possibilidade exata dessa fixture sem mocks está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:323-334`
- A fixture grava diretamente vereditos, DNA e protestos após os sinais. A reprodução desses mesmos estados pelos escritores normais está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:99-103`
- O selo existente da L-129 verifica importações e chamadas AST em `fora_da_folha.py`. A substituição indireta dentro de `portas_retencao.py` escapa desse perímetro. `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:46-90`

## 8. CLASSES DE REPROVAÇÃO

| Classe | Veredito |
|---|---|
| Segundo juiz | **BLOQUEIA 1.** Substituição da porta C19 após o julgamento. `app/folha/portas_retencao.py:364-376` |
| Segundo escritor | O escritor persistente do Retrato continua único. `app/folha/models.py:293-296` |
| Relógio fora da borda | O código novo recebe `agora` e `hoje`. O resíduo anterior de relógio próprio no retentor continua declarado. `app/folha/fora_da_folha.py:139-143,218`, `app/folha/export.py:1439` |
| Derivação paralela | **BLOQUEIA 1 e 4.** Encaminhamento independente do C19 e precedência de foto antiga sobre juiz atual. `app/folha/portas_retencao.py:371-376`, `app/escala/services/cadastro_realidade.py:1285-1304` |
| Consulta por linha | A C15 consulta por empresa/competência. A lavra carrega vínculos em lote e consulta o defeito por vínculo/mês. O custo de frota está [nao verificado]. `app/escala/services/cadastro_realidade.py:658-679`, `app/folha/fora_da_folha.py:221-227`, `app/folha/portas_retencao.py:343-346` |
| Selo sem mordida | Há mordida nas mutações fornecidas e lacunas de comportamento nos bloqueios acima. `x_9_red_mutantes.txt:1-13` |
| Campo com dois significados | Os dois vocabulários de dono permanecem distinguíveis pelas chaves, mas o fio operacional passa a representar o encaminhamento cadastral também. **BLOQUEIA 1.** `app/folha/portas_retencao.py:366-396` |
| Documento falso | A documentação de juiz único do C19 e a regra de desempate F6 deixam de descrever o caminho efetivo. `app/docs/JUIZES.md:86-101`, `app/escala/services/cadastro_realidade.py:1250-1258` |

Verificação restrita à leitura da cópia e dos anexos. A identidade Git do hash não pôde ser certificada por inexistência dos metadados Git acessíveis [nao verificado]. Nenhuma execução Django, acesso a banco, alteração de arquivo ou subagente nesta verificação.

## 18/12 17:16 · sessao 3870857bd0ba · - · - · origem=Ronald (tmux)

36 obras auditadas. 

- FEITA 20
- ABSORVIDA 3
- DÍVIDA 9, sendo 2 com impacto em dinheiro
- MORTA 0
- SEM PROVA 4

O156 tem passo posterior a 30/11 comprovado pelos commits de 18/12 e pelo código em `app/relatorios/pdf_espelho.py:616-620,699-703`.

A tabela completa e as referências foram encaminhadas ao agente principal. Nenhum arquivo foi alterado.

## 18/12 17:15 · sessao 99325c1421fd · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 1741 | CRON-SOMBRA-NAO-CABE | ABSORVIDA | CRON-NAO-CABE-SOMBRA-65-MIN, BACKLOG.md:1963. Corredor ampliado em dezembro, config/crons.py:227-242. | — | sim |
| 1758 | O276 | ABSORVIDA | MOTOR-LE-O-TURNO, BACKLOG.md:2538 e CORTES.md:710. Corte de 17/12 transforma teto previsto+4h em aviso. Implementação antiga ainda em turnos.py:1440-1461. | — | sim |
| 1783 | O300 | DIVIDA | Feriado e marcos já alimentados, motor_calculo_v2.py:1076 e fechamento.py:340. Resta alimentação de `regua_do_dia`, calculador/periodo.py:510-517. | não | não |
| 1787 | O304 | DIVIDA | calculador/alimentacao.py:318 emite tuplas sem deduplicar. calculador/regras.py:278-284 soma ambas. | sim | não |
| 1788 | O305 | DIVIDA | calculador/periodo.py:663 ainda cita offset 1604. Definição atual em motor_calculo_v2.py:1950. | não | não |
| 1794 | O311 | SEM PROVA | views_cobrar.py:44-55 envia push. Entrega nativa e cobrança efetiva exigem smoke do dispositivo e trilha [nao verificado]. Sonda isolada insuficiente. | — | não | [nao verificado]
| 1795 | O312 | SEM PROVA | Caso sintético autorizável solicitado em BACKLOG.md:1795. Existência [nao verificado], sonda basta. | — | não |
| 1798 | O315 | FEITA | dia_decidido.py:410-431 separa os três vereditos, teste em relatorios/tests/test_palavra_do_dia.py:369-410. | — | não |
| 1800 | O140-FURO-COMPOSTO | ABSORVIDA | Composição curada em fechamento.py:120-122,423-431. Resíduo gravado coberto por FURO-APURADO-FALSO-EM-20378-LINHAS, BACKLOG.md:1822, medida de 17/12. | — | sim |
| 1803 | L7-AJUDA-DA-REGUA-CCT | DIVIDA | templates/core/config/aplicacoes.html:35-36 mantém a prosa e declara a extração pendente. | não | não |
| 1807 | NOME-EM-COMENTARIO-DE-CODIGO | DIVIDA | Comentário original anonimizado em chamados/juizes.py:149-163, mas core/regua_cct.py:348 contém outro nome explícito associado a um colab. | não | não |
| 1811 | O318-DIA-MISTO | FEITA | Projeção por marco em declaracao_texto.py:456-510, card:290-304, api/views.py:1047-1076 e fio.py:635-638. | — | não |
| 1813 | TELA-MENOR-QUE-O-GRAVADO | FEITA | dia_pago.py:275-303 lavra as duas parcelas. espelho.py:839-851 lê o dia pago e cartao_pela_celula.py:350-384 aplica os totais da folha/lavra. | — | não |
| 1815 | O319 | SEM PROVA | vigia_carimbo.py:130-140 permite medir gravação. Smoke de persistência após sair/voltar e fila do supervisor [nao verificado]. Sonda isolada insuficiente. | — | não |
| 1819 | I28-NO-V2 | MORTA | Revogação explícita da construção em BACKLOG.md:1819. | — | não |
| 1825 | CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES | DIVIDA | materializar_passivo_validado.py:54-55,70-77,92-100 mantém apply/ensaio sem opção de controle sem plantio. | não | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | pdf_espelho.py:590-598 lê sobra, espelho.py:779-780 identifica órfã. Medir atas, pares, retrato HE e candidatos restantes [nao verificado]. Sonda basta. | — | não |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | DIVIDA | Trilha já está em aplicacao_convencao.py:89-97,123-156. A porta retorna sem invalidar a lavra. Vigia e corte de invalidação pendentes conforme BACKLOG.md:1828. | sim | não |
| 1829 | DECIMO-LEITOR-A-PRACA-SAI-DA-ESCALA-DE-HOJE | ABSORVIDA | PERGUNTA-SEM-SELO, BACKLOG.md:817. regua_cct.py:328-330 consulta vínculo da data. | — | não |

**Contagem:** 3 feitas, 4 absorvidas, 7 dívidas (2 dinheiro), 1 morta, 4 sem prova = 19.

Em O276, a constante órfã `MAX_TURNO_MIN` continua em motor_calculo_v2.py:204, embora a regra principal tenha sido substituída em dezembro. BACKLOG.md:1340 registra sua retirada prevista.

## 18/12 17:15 · sessao 672c6465eedb · - · - · origem=Ronald (tmux)

Auditei 29 obras das linhas 2357–2426.

- FEITA: 4
- ABSORVIDA: 8
- DIVIDA: 15, sendo 4 de dinheiro
- MORTA: 0
- SEM PROVA: 2

Provas e classificações individuais encaminhadas ao agente principal. A correção de RELAVRA-11-DOS-50 para DIVIDA está fundamentada em `app/ponto/management/commands/recalcular_fechamento.py:130-151`.

## 18/12 17:14 · sessao 5c8d4efbcd3c · - · - · origem=Ronald (tmux)

Bloco 2484–2517 concluído e enviado ao agente principal.

- FEITA 7
- ABSORVIDA 2
- DIVIDA 8, sendo 1 de dinheiro
- MORTA 4
- SEM PROVA 1

Total de 22 obras, com referências individuais e marca de passo posterior a 30/11.

## 18/12 17:14 · sessao 4965e0bc8ab6 · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: conferir o encerramento da fatia 2/2 da O317 pela medida exigida | onde: app/docs/CORTES.md:706

**A. Conferência dos cinco itens**

1. **REMEDE e ACORDA:** correta a retirada. REMEDE encerrada; ACORDA pousada em `4f68724a8`, corrigindo a premissa antiga do aval. O cron continua declarado; sua execução em produção é [nao verificado]. `app/docs/RELATO.md:817`, `:1332`, `app/config/crons.py:346`.
2. **EV:** os números 36/242 e 41 constam do BACKLOG; a medição em produção é [nao verificado]. PAR encerrada. O aviso sem impedir o cadastro respeita o corte de 27/09 e o teste do noturno contínuo. `app/docs/BACKLOG.md:834`, `:3340`, `app/docs/LEIS.md:126`, `app/escala/tests/test_jm_derivado.py:77`.
3. **CUSTO:** `_filho_vivo` existe e veta o disparo do B1. Zero ocorrências em 885 agentes [nao verificado]. A manutenção da obra aberta é correta. O efeito da ACORDA pertence a outra obra. `bin/disjuntor.py:589`, `:690`, `app/docs/RELATO.md:8926`, `:8986`.
4. **PREVISTO:** a guarda e suas travas já existem. A classificação do x_3 é coerente com o código. INTERVALO é ordem; O317 compartilha arquivos. `app/ponto/services/fechamento.py:1106`, `:1271`, `app/ponto/portas/celula.py:118`. As 1.952 lavras duplas com zero diferença são [nao verificado] e mudam a decisão sobre encerrar a refatoração.
5. **LIMPEZA:** 886 cópias e 490 antigas [nao verificado]. Os scripts específicos de 13/12 estão [nao verificado]. A decisão de inventariar e aguardar `!` permanece válida. `app/docs/BACKLOG.md:2967`.

**B–C. Escopo e lei**

- O encerramento da fatia 2/2 da O317 excede a decisão expressa do x_1. O LACO permite redução mediante medida por competência, em colaboradores e minutos, com nenhum dinheiro exportado errado. O x_2 não apresenta essa decomposição. Hash igual também pode coexistir com lavra redundante. `app/docs/CORTES.md:706`, `app/chamados/tests/test_o317_b1_lavra_unica.py:172`.
- Os demais encaminhamentos cabem no aval, preservando o cadastro válido, o gravado exportado, os portões de pouso e o `!` da limpeza. `CLAUDE.md:175`, `:189`, `:237`, `app/docs/BACKLOG.md:2010`.

**D. PRONTO verificável**

- RAIAS atualizadas e saldo registrado na ESMERIL. `app/docs/BACKLOG.md:9`, `:2965`.
- Aviso com dono definido e teste do noturno contínuo preservado. `app/escala/tests/test_jm_derivado.py:77`.
- PREVISTO liberada após reconferência das dependências; O317 com prova da lavra única. `app/chamados/tests/test_o317_b1_lavra_unica.py:139`.
- Inventário seco publicado no RELATO e primeiro efeito do CUSTO registrado antes de encerrá-lo. `app/docs/RELATO.md:5171`, `:8926`.

perguntas de lei: 0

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

_4383 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
