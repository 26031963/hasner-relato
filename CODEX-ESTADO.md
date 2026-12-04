# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 10:20** · publicado em **04/12/2026 10:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 10:20 · sessao 8d8e7bc89e0a · - · - · origem=Ronald (tmux)

A catraca tem duas partes. `test_templates_leem_a_volta_pela_tag` lê `app/templates/**/*.html`, extrai expressões Django e acusa somente `request.GET` ou `request.POST` seguido por `contexto_volta`, `next_url`, `next`, `volta` ou `voltar`. `test_catraca_por_identidade_e_ramo` segue por AST os retornos Python de 75 portas cadastradas e verifica os ramos marcados como migrados. Um terceiro método coteja essas identidades com 76 entradas do URLconf. Os dois primeiros métodos rodaram em modo somente leitura e passaram. [app/core/tests/test_selo_volta_ao_contexto.py:11](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:11>) [app/core/tests/test_selo_volta_ao_contexto.py:172](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:172>) [app/core/tests/test_selo_volta_ao_contexto.py:187](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:187>) [app/core/tests/test_selo_volta_ao_contexto.py:205](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:205>)

Para ampliar o selo, reaproveitar a extração de `.js`, scripts e handlers inline de `app/core/selo_js.py:26,42,59`, preservando offsets. Detectar atribuições a `href` e `location`, `window.open` e carregadores de fragmentos quando estes encaminham ao chamado, rastreando a URL mesmo via variável ou `dataset`. Exigir transporte canônico da origem até o juiz na chegada. Testar um URL nu em cada forma de navegação, concatenação manual de `next` e um controle positivo com origem validada. Medir o clique e o retorno no DOM por separado. A concatenação já existe na Central em `app/templates/chamados/painel_gestao.html:493-496`, e a busca sem origem existe em `app/templates/ponto/turnos_abertos.html:135-137`, com a âncora final em `app/templates/chamados/partials/painel_chamado_turno.html:87`. A proposta é de leitura. [nao verificado]

O calendário gera o `href` nu no próprio markup, `app/templates/colaboradores/partials/_calendario_grade.html:115`. O outro defeito é o “Voltar” de `app/templates/chamados/detalhe_local.html:12`, que usa `url_chamados` e inclui o parcial diretamente. `url_chamados` decide só por `is_staff`, devolvendo `/chamados/painel/` ou `/chamados/meu-atendimento/`. Mesmo com envelope na ida, esse botão ignora a requisição. O detalhe GLPI repete o padrão em `app/templates/chamados/detalhe.html:9`, e a rota curta legada descarta query ao redirecionar para o detalhe local em `app/chamados/views.py:213-216`. A tag de botão que consulta o juiz está em `app/core/templatetags/nav_extras.py:38-42`, e a tag de ida apenas empacota o caminho do request em `:51-70`. `app/core/respostas.py:32-44,76-106` define a precedência e resolve o retorno.

Contraexemplos e leitores:

- Mês trocado por HTMX, competência, quinzena, semana e intervalo customizado. A grade conhece o recorte do fragmento enquanto a janela do navegador pode conter outros filtros. `app/templates/colaboradores/calendario_partial.html:42-68`, `app/colaboradores/services/calendario.py:235-279,906-919`.
- Ficha inteira versus gaveta. A URL de origem do fragmento é endpoint parcial. A ficha reidrata o período a partir da query e a lista reabre a aba via `_abrir_volta=calendario-<pk>`. `app/colaboradores/views.py:2004-2006,2039`, `app/templates/colaboradores/detalhe.html:213-216`, `app/templates/colaboradores/partials/_lista_tabela.html:16`, `app/templates/core/_drawer_generico.html:93-115,144-166`, `app/templates/core/_posicao_volta.html:140-160`.
- A grade também aparece no diagnóstico e em Furos, cujo `{% include ... only %}` perde o `request` do chamador. O diagnóstico também tem ligação independente a `falha_url`, sem origem. `app/templates/colaboradores/partials/_drawer_diagnostico.html:8,35`, `app/colaboradores/services/drawer.py:125-130,154`, `app/templates/relatorios/furos.html:42`.
- O selo existente da pílula fixa a URL sem query em regex e asserção literal. Passaria a verificar o `path` preservando o contrato dos três layouts. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:53,68-85,186-191`.
- Acesso direto sem origem deve exercitar o fallback atual por perfil. O modo `app` esconde o botão. A validação de destinos já está coberta, incluindo a tag. `app/core/templatetags/url_perfil.py:13-17`, `app/templates/core/_voltar.html:6`, `app/core/tests/test_destino_volta.py:16-71`.
- Ao mudar a tag compartilhada, considerar que `next_para` já é usado em `app/templates/relatorios/ranking_furos.html:69` e o capturador de contexto é carregado nas duas cascas, com captura de formulário e HTMX. `app/templates/base.html:400`, `app/templates/base_app.html:155`, `app/templates/core/_posicao_volta.html:54-56,94-107`.

## 04/12 10:16 · sessao 9aa1f15d75b1 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores por subprocesso e docs lidos pela suite | onde: bin/suite_impacto_mapa.py:20, bin/suite_impacto.py:221

### 1. Bloqueios da c6 e censo

- **Mapa v2, curado pela classe.** O produtor escreve a versão compartilhada e o leitor exige igualdade com `impacto-v3`. Um v2 íntegro é recusado pelo cabeçalho e o seletor pede `INTEIRA`. `bin/suite_impacto_mapa.py:16` `bin/suite_impacto_mapa.py:167` `bin/suite_impacto.py:18` `bin/suite_impacto.py:34` `bin/suite_impacto.py:262`
- **Leitura indireta, curada para imports locais estáticos e operações reconhecidas.** O gerador segue imports absolutos e relativos, inclusive dentro de funções, inclui os `__init__.py` e propaga `F` até estabilizar em ciclos. O contrato da c6 ganha `F *` pelo `codigo_de`, que abre a fonte no helper importado. Imports montados em execução e leitores externos ao vocabulário do gerador ainda podem escapar. `bin/suite_impacto_mapa.py:19` `bin/suite_impacto_mapa.py:58` `bin/suite_impacto_mapa.py:105` `bin/suite_impacto_mapa.py:117` `app/chamados/tests/test_contract_texto_com_carimbo.py:35` `app/chamados/tests/test_contract_texto_com_carimbo.py:161` `app/core/censo_fonte.py:110`
- **Censo estático da cópia.** Entre **2.509** módulos `test*.py` dos apps da régua, encontrei **102 candidatos** com chamada resolvível a helper importado de leitura de fonte. O gerador deu `F *` a **102/102**, dos quais **17** não tinham sinal direto no próprio módulo. O censo inclui chamadas condicionais, como helpers que só leem fonte ao ativar um mutante. Na varredura ampla, **2.470/2.509** receberam algum `F`, **2.442** receberam `F *` e **39** ficaram sem `F`. Esses totais contam módulos candidatos na árvore. Inventário executado e proporção real de casos selecionados [nao verificado]. `bin/regua.sh:23` `bin/suite_impacto_mapa.py:79` `bin/suite_impacto_mapa.py:131` `bin/suite_impacto_mapa.py:137` `app/chamados/tests/e4c_f5_voltaB_mutantes.py:65`
- **Fora do alcance necessário.** `escala.tests.test_tripwire_fase_declarada` varre Python com `grep`, mas recebe `F` só para `escala/utils.py` e `ponto/management/commands/calibrar_ancoras.py`. `core.tests.test_contract_mypy` e `core.tests.test_contract_esmeril` chamam ferramentas que leem a árvore e ficaram sem `F`. A lista exaustiva de dependências resolvidas em execução [nao verificado]. `app/escala/tests/test_tripwire_fase_declarada.py:9` `app/core/tests/test_contract_mypy.py:19` `app/core/tests/test_contract_esmeril.py:18` `bin/suite_impacto_mapa.py:19`

### 2. REDs e mutantes

Executei em memória os cinco métodos Python novos com os mesmos corpos de teste e entradas simuladas. A c7 passou. Nas regras anteriores reconstruídas do delta, houve **12 falhas por asserção e zero erros**. Na sonda Bash da guarda e do despacho, a regra anterior deu a **13ª falha**, pelo `rc 2` onde o teste exige `0`. `bin/tests/test_suite_impacto.py:237` `bin/tests/test_suite_impacto.py:274` `bin/tests/test_suite_impacto.py:287` `bin/tests/test_suite_impacto.py:363` `bin/tests/test_suite_impacto.py:467`

| Regra retirada na sonda | Asserção que falhou |
|---|---|
| `F` indireto | Faltou `F *` no contrato real e nos quatro subcasos de import. Faltou o caminho exato no subcaso de citação. Um salto só falhou nos casos transitivo e de inicializador. Retirar inicializador, relativo, import local ou citação derrubou o subcaso correspondente. `bin/tests/test_suite_impacto.py:240` `bin/tests/test_suite_impacto.py:261` |
| Memoização por atribuição | Os três subcasos devolveram recorte em vez de `INTEIRA`. `bin/tests/test_suite_impacto.py:133` `bin/tests/test_suite_impacto.py:274` |
| Consulta a `F` depois de dispensar docs | O leitor sumiu tanto com vínculo exato quanto com `*`. `bin/tests/test_suite_impacto.py:287` |
| Aceitação de v2 | A decisão devolveu recorte em vez de `INTEIRA`. `bin/tests/test_suite_impacto.py:133` `bin/tests/test_suite_impacto.py:363` |
| Motivo interno ou entrada na rota da pista | Sem o motivo, o Bash deu `rc 2`. Sem a entrada na pista, deu `rc 0` sem `ROTA VM`, que o selo exige. `bin/suite.sh:284` `bin/suite.sh:818` `bin/tests/test_suite_impacto.py:480` |

**O RED de ciclo tem uma lacuna.** O mutante que descarta arestas para módulos já visitados passou os cinco subcasos do selo. A aresta de retorno é dispensável na fixture atual. Com duas entradas no ciclo e uma fonte distinta em cada lado, a c7 vinculou ambas às duas entradas e o mutante perdeu um vínculo. `bin/tests/test_suite_impacto.py:242` `bin/suite_impacto_mapa.py:112`

A cópia não trouxe `.git` nem os dois `r.md`. A lista nominal de mutantes da c7, o HEAD e o pai pelo Git, e a execução integral de `43 OK` e `failures=13` ficam [nao verificado]. As sondas acima rodaram sem criar arquivos. O selo integral usa diretório temporário. `bin/tests/test_suite_impacto.py:60`

### 3. Consumidores

A leitura dos consumidores da cópia indica compatibilidade com v3. `vizinhos_da_volta.py` delega o mapa ao seletor. `suite.sh` consome labels ou `INTEIRA`. `volta_intermediaria.sh` usa o retorno e o `.porque`. O selo Python usa a versão do seletor na fixture e injeta v2 no RED. `estado` lê recibos e janelas, e `replay` importa só o helper de Git. Selos completos e publicação do mapa na pista [nao verificado]. `bin/vizinhos_da_volta.py:27` `bin/suite.sh:272` `bin/volta_intermediaria.sh:39` `bin/volta_intermediaria.sh:55` `bin/tests/test_suite_impacto.py:14` `bin/tests/test_suite_impacto.py:363` `bin/suite_impacto_estado.py:26` `bin/suite_impacto_replay.py:10`

### 4. Dois falsos verdes de seleção

1. **Fonte Python lida por subprocesso.** Acrescentei em memória, ao `return` de `normalizar_e164`, um comentário com o padrão que o tripwire procura. A asserção real do tripwire falhou. Com os `F` da árvore e cobertura de base simulada para `normalizar_e164`, o seletor escolheu o teste de telefone e os selos globais e omitiu o tripwire. `app/colaboradores/telefone.py:38` `app/colaboradores/tests/test_telefone_e164.py:15` `app/escala/tests/test_tripwire_fase_declarada.py:31` `bin/suite_impacto.py:238`
2. **Markdown lido por teste.** Troquei em memória `lavra C13` por `registra C13` na linha de `MAPA-JUIZES.md`. A asserção real do teste falhou. O seletor dispensa o `.md` mesmo com `F *` para o leitor. O selo de host desse documento cobra referências de juízes e a marca de geração. A asserção sobre `lavra C13` está no teste Django. `app/docs/MAPA-JUIZES.md:27` `app/ponto/tests/test_guardas_par_relampago.py:34` `bin/suite_impacto.py:214` `bin/tests/test_mapa_juizes.sh:42`

### 5. Delta

**Zero `try/except` novos** e zero ocorrências adicionadas de `fallback` ou `por enquanto` nos quatro arquivos do delta. `bin/suite.sh:284` `bin/suite.sh:819` `bin/suite_impacto.py:122` `bin/suite_impacto.py:214` `bin/suite_impacto_mapa.py:58` `bin/tests/test_suite_impacto.py:224`

## 04/12 10:14 · sessao 7428088caf32 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e encaminhar ao opus verificador | onde: app/ponto/tests/test_razao_sobra_leitores.py:131  
LEI-AKITA: origem=app/ponto/services/espelho.py:654,1323 | testemunhas=app/api/views.py:1394 + app/relatorios/pdf_espelho.py:525 | juizes novos=0 | padrao=fonte unica (app/docs/GLOSSARIO.md:11)

A API diária lê as entradas abertas publicadas pelo espelho, inclusive FT. O cabeçalho do PDF e a pauta do DP contam apenas as datas com linha impressa. [API](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:1394) · [PDF](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/pdf_espelho.py:525) · [Pauta](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/dias_em_aberto.py:112) [nao verificado]

Os três FAIL do C15 cobravam zero com `1` gravado. As asserções agora exigem `1` no total mensal e preservam o veto ao aviso diário. FALTA-UM-SIGNIFICADO cobra a regra vigente e conserva suas asserções. A correção recorta os furos publicados pelas linhas do PDF. [Quatro FAIL](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:14) [nao verificado]

**RED-CERTO em memória.** Os três testes falharam no HEAD `af751a211`, passaram com a cura e voltaram a falhar por asserção com seus mutantes:

- **API** — restaurar `turnos_do_colab` e `any(t.aberto)` inverteu o resultado do card nos casos de zero gravado e FT aberta. [RED da API](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:13)
- **Cabeçalho** — copiar a lista e a contagem da janela inteira fez o PDF exibir `2 dia(s)` para um único aberto impresso. [RED do cabeçalho](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:250)
- **Furo** — copiar `datas_furo_apurado` sem recorte recolocou hoje na lista do PDF. [RED do furo](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:279)

Passaram 36 testes do recorte sem Django e 35 da catraca estrutural, após atualizar sete referências de linha herdadas da c5/c6. A suíte Django e a certificação ficam **[nao verificado]**. [Verificação](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:31) [nao verificado]

O censo encontrou outra derivação diária no GET de justificativas, que monta sua lista pela paridade das batidas. [Achado](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:2045) · [Laudo completo](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1)

## 04/12 10:11 · sessao 0fa2a3bc508f · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir e testar a perda silenciosa de obras após tabela auxiliar | onde: bin/placar_grade.py:95

**1. Alcance da cura e contagem.** A c7 cura a linha de dados que imita cabeçalho dentro de uma auxiliar, desde que a linha seguinte não pareça um delimitador válido. Em memória, confirmei isso com 2, 3, 4, 7, 8, 9, 10, 11 e 20 colunas. A classe inteira ainda tem um contraexemplo. Uma auxiliar cujo próprio cabeçalho é `| id | balde | dado |`, seguido de delimitador válido, continua classificada como obra e gera `colunas=3`. Uma linha do corpo seguida de células só de hífens também pode abrir uma tabela espúria. Os dois casos reproduzem na base e na c7. [bin/placar_grade.py:90–116]

Rodei os parsers das duas cópias sobre os arquivos reais. As listas completas de obras, recusas e complementos coincidiram. [bin/placar_grade.py:70–79] [bin/placar_grade.py:140–143] [nao verificado]

| Fonte | c7, obras / recusas / complementos | Base, obras / recusas / complementos |
|---|---:|---:|
| `app/docs/GRADE-MESTRA.md` | 469 / 0 / 67 | 469 / 0 / 67 [app/docs/GRADE-MESTRA.md:22–26] [bin/placar_grade.py:140–143] |
| `app/docs/BACKLOG.md` | 0 / 0 / 0 | 0 / 0 / 0 [app/docs/BACKLOG.md:728–729] [bin/placar_grade.py:94–116] |
| `app/docs/RELATO.md` | 0 / 0 / 0 | 0 / 0 / 0 [app/docs/RELATO.md:78–79] [bin/placar_grade.py:94–116] |
| `PLACAR.md` derivado em memória e relido | 0 / 0 / 0 | 0 / 0 / 0 [bin/placar_grade.py:266–299] [bin/relato.sh:112] |

**2. Mutantes.** A morte de cada mutante do `r.md` da c7 está [nao verificado]. O relatório disponível na cópia é da c6. O `37 OK` é o resultado informado pela sessão. O selo completo cria e apaga arquivos, então executei em memória as asserções dos três casos de tabela, com o parser e as projeções reais. A c7 passou nos três. A base e a variante sem proteção do corpo auxiliar morreram na asserção da linha 527. A variante sem rejeição do delimitador morreu na linha 560. A variante que aceita delimitador de outra largura passou nos três casos. O teste de delimitador inválido também troca **os dois** delimitadores da fixture, deixando sem prova o cenário de tabela inválida seguida de uma válida. [app/docs/INVENTARIO-GERADOR/r.md:3] [bin/tests/test_inventario_gerador.sh:3–8] [bin/tests/test_inventario_gerador.sh:471–560] [bin/placar_grade.py:92–98] [nao verificado]

**3. Consumidores.** Na grade real, `--conferir` deu rc 0 nos dois lados. O cabeçalho derivado e o corpo do PLACAR coincidiram em memória, com o carimbo excluído e a mesma entrada vazia para o censo. `relato.sh:112` gera o PLACAR e converte falha em rc 1. A linha 161 informa o rc do gerador de inventário, que usa o parser na grade e na foto. BACKLOG e RELATO entram no inventário pela leitura de referências. `gerar_backlog_topo.py` tem leitor próprio e produziu a mesma saída nos dois lados, com 324 obras abertas. Foto histórica e publicação efetiva [nao verificado]. [bin/placar_grade.py:157–168] [bin/placar_grade.py:195–210] [bin/placar_grade.py:237–255] [bin/relato.sh:112] [bin/relato.sh:117–161] [bin/gerar_inventario.py:336–358] [bin/gerar_inventario.py:386–411] [bin/gerar_inventario.py:443–446] [bin/gerar_backlog_topo.py:11–43]

**4. Perda silenciosa que bloqueia.** Cabeçalhos canônicos de 8 e 10 colunas com delimitador válido foram lidos pelos dois parsers, inclusive logo após uma auxiliar. Com delimitador inválido nessa mesma posição, sem linha em branco, a base deu rc 75 e a c7 devolveu **0 obras e 0 recusas**. Repeti com `O1` válida antes da auxiliar e `O2` válida sob o cabeçalho afetado. A base reteve a rodada com rc 75 e `espinha_da_grade` da c7 devolveu só `O1`, sem diagnóstico. A conferência de ESPINHA-E vazia deixa passar essa perda parcial. [bin/placar_grade.py:83–116] [bin/gerar_inventario.py:336–350]

**5. Delta.** Zero `try/except` novos e nenhuma das expressões de remendo listadas na Lei Akita nas linhas adicionadas. A mudança está no parser compartilhado e no selo. [CLAUDE.md:11–13] [bin/placar_grade.py:75–116] [bin/tests/test_inventario_gerador.sh:494–527] [bin/tests/test_inventario_gerador.sh:949]

## 04/12 10:07 · sessao a2b3b194bec1 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir a comp 11 com a sonda | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:302

O `--aplicar` da E4b recusa a competência 11/2026 em 04/12, antes do censo e da reversão. O dia 29/10 cai na comp 11 para qualquer corte permitido. Em 04/12, a competência corrente é 12/2026 ou 01/2027, conforme o corte da empresa. `--hoje` só altera LISTA e DRY. (`app/ponto/janelas.py:10–33`, `app/ponto/janelas.py:50–63`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:297–316`)

O BACKLOG registra a fatia e o pouso da F8. O RELATO identifica col407 como `passivo_sem_linha` e registra a #51727 como respondida sem validação ou materialização. A cópia de `PROMPTS.md` termina no aval das 09:55. A linha do aval `F8-PASSIVO-0412-1000`, o laudo de 04/12 com os três bloqueios e o estado atual da #51727 no banco ficam [nao verificado]. (`app/docs/BACKLOG.md:1334`, `app/docs/BACKLOG.md:2385`, `app/docs/RELATO.md:4754`, `app/docs/RELATO.md:6169`, `app/docs/PROMPTS.md:3482`)

### 1. Quem classifica e quem diz se o dia segura a folha

- **Passivo.** `tarefa_do_dia()` publica a razão por instância. `_fatos_das_perguntas()` inclui a pergunta no conjunto `passivo` quando `DecisaoPergunta.linhas_da_projecao_sem_linha()` encontra `respondida_em` ou `validada_em` na projeção sem linha correspondente ao mesmo ato e instante, com `ato_em <= agora`. `_pela_decisao()` retorna `('passivo_sem_linha', None)` para esse conjunto, salvo quando a leitura do fio oferece validação administrativa sem validação vigente. Nessa exceção sai `aguarda_validacao`. A sequência vazia é suficiente para faltar a linha de uma resposta carimbada, mas o juiz também reconhece lacunas em sequências que já têm outros atos. (`app/chamados/services/tarefa_do_dia.py:147–166`, `app/chamados/services/tarefa_do_dia.py:443–486`, `app/chamados/services/tarefa_do_dia.py:934–944`, `app/chamados/models.py:4738–4770`)
- **C6.** A autoridade é `chamados.juizes.pergunta_viva()`. Na tarefa, `expor_admin()` exige `viva_c6` para expor a pergunta. O ramo do marco normal chama `_pela_decisao()` diretamente para a pergunta escolhida. Assim, `C6=True` descreve o caso informado e participa da exposição administrativa, enquanto a razão `passivo_sem_linha` vem da lacuna apontada pela E1. (`app/chamados/juizes.py:919–951`, `app/chamados/services/tarefa_do_dia.py:283–298`, `app/chamados/services/tarefa_do_dia.py:336–368`, `app/chamados/services/tarefa_do_dia.py:668–685`)
- **Folha.** `folha.fora_da_folha.dias_que_seguram()` responde pela retenção diária por `furo_espelho`. Ela usa `classificar_export()` para identificar quem ficou fora do TXT por esse motivo e `motivos_retencao_celula(..., com_dias=True)` para identificar os dias. O vigia da E4b consome esse mesmo mapa; o retrato da folha também chega a ele por `fora_da_folha()`. A chamada usada na auditoria de 04/12 fica [nao verificado]. (`app/folha/fora_da_folha.py:115–174`, `app/folha/fora_da_folha.py:200–206`, `app/folha/retrato_folha.py:1270–1275`, `app/chamados/services/vigia_fio.py:569–583`)

### 2. Porta existente, reversão e alcance

- **Porta e modos.** `backfill_fio_morto_e4b` lê `passivo_sem_linha` nas instâncias da tarefa e planeja `registrar_decisao`. Sob a trava, chama `DecisaoPergunta.registrar(linhas_da_projecao_sem_linha(...))`. Sem `--competencia` roda em LISTA. Com `--competencia` e sem `--aplicar`, roda em DRY e desfaz a transação. A flag de escrita é `--aplicar`. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:85–103`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:270–314`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:434–455`)
- **Reversão e trilha.** Com lote executável, grava e relê a fotografia anterior em `logs/FIO-E0-V4-E4B/reversao_e4b_*.json` por padrão, sob a trava e antes do primeiro ato. A reversão da decisão imutável é por ato compensatório. O stdout traz `DIA` e `DIFF` por colaborador, com ato, resultado, campos alterados e valores da apuração antes/depois. A linha `RESPOSTA` guarda o motivo da cópia e tem `ato_por_id=NULL`. O JSON identifica obra, instante e colaboradores, sem campo de operador. O usuário `sistema` é passado ao ramo de materialização. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:59–68`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:161–169`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:352–375`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:464–492`, `app/chamados/services/foto_e4b.py:187–206`, `app/chamados/models.py:4623–4628`, `app/chamados/models.py:4760–4769`)
- **Alcance da #51727.** O escritor cobre a forma do passivo. A execução em 04/12 é barrada pela competência corrente. Para entrar no plano ordinário, o dia ainda precisa aparecer como `sem_porta` no `censo_alcance`, a tarefa precisa devolver a razão para aquele PK, e a competência do dia precisa estar aberta, com entrega revalidada sob a trava. O estado atual desses filtros para a #51727 fica [nao verificado]. O `backfill_decisoes_pergunta` só mede as linhas de resposta/validação faltantes, e `estoque_ato_x_coluna` é de leitura. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:79–103`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:302–343`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:382–404`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:1–13`, `app/chamados/management/commands/estoque_ato_x_coluna.py:1–19`)

### 3. Sonda para a competência 11/2026

A sonda conta a razão publicada por `tarefa_do_dia`, uma vez por pergunta, e cruza o par colaborador/dia com o mapa de retenção. `timezone.localtime()` fornece o relógio e o dia civil da consulta. O dia impresso é `data_evento`, que já é um `DateField` com a data do turno. Sintaxe conferida em memória. Execução Django e totais reais [nao verificado]. O Python usa uma transação `READ ONLY` e imprime em stdout. O próprio `bin/sonda_leitura.sh` atualiza arquivos em `logs/`, razão pela qual o wrapper ficou sem execução nesta leitura. (`app/chamados/services/tarefa_do_dia.py:259–262`, `app/chamados/services/tarefa_do_dia.py:934–944`, `app/chamados/models.py:2910–2915`, `app/folha/fora_da_folha.py:125–174`, `bin/sonda_leitura.sh:121–135`, `bin/sonda_leitura.sh:235–250`)

```python
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import PerguntaDisputa
from chamados.services.tarefa_do_dia import carga_da_tarefa, tarefa_do_dia
from colaboradores.models import Colaborador, Empresa
from folha.fora_da_folha import dias_que_seguram
from ponto.janelas import janela_fechamento

EMPRESAS = (2, 3, 4)
MES, ANO = 11, 2026


def imprimir_empresa(empresa, agora):
    # Janela por empresa: app/ponto/janelas.py:54.
    ini, fim = janela_fechamento(MES, ANO, empresa)
    perguntas = {
        pk: (cid, dia, motivo, tipo)
        for pk, cid, dia, motivo, tipo in PerguntaDisputa.objects.filter(
            colaborador__empresa_id=empresa.pk,
            data_evento__range=(ini, fim),
        ).values_list('pk', 'colaborador_id', 'data_evento', 'motivo', 'tipo_resposta')
    }
    pares = sorted({(cid, dia) for cid, dia, _, _ in perguntas.values()})
    total = 0
    if pares:
        colabs = Colaborador.objects.select_related('empresa').in_bulk(
            {cid for cid, _ in pares}
        )
        carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora)
        # Retenção diária do TXT: app/folha/fora_da_folha.py:125.
        retencoes = dias_que_seguram(empresa, MES, ANO, hoje=agora.date())['dias']
        dias_retidos = {
            (cid, item['data'])
            for cid, (_, dias) in retencoes.items()
            for item in dias
        }
        for cid, dia in pares:
            # Classificação oficial: app/chamados/services/tarefa_do_dia.py:934.
            tarefa = tarefa_do_dia(colabs[cid], dia, agora, carga=carga)
            pks = {
                linha['pergunta_id']
                for linha in tarefa['instancias']
                if linha['razao'] == 'passivo_sem_linha'
            }
            segura = 'sim' if (cid, dia) in dias_retidos else 'nao'
            for pk in sorted(pks):
                _, _, motivo, tipo = perguntas[pk]
                print(
                    f'empresa={empresa.pk} colab={cid} dia={dia.isoformat()} '
                    f'pergunta={pk} tipo_resposta={tipo} motivo={motivo} segura_folha={segura}'
                )
                total += 1
    print(f'TOTAL empresa={empresa.pk} passivo_sem_linha={total}')


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    agora = timezone.localtime()
    empresas = Empresa.objects.in_bulk(EMPRESAS)
    for empresa_id in EMPRESAS:
        imprimir_empresa(empresas[empresa_id], agora)
```

### 4. Efeito sobre a #51727

- **Em 04/12, zero alterações pelo comando.** A recusa de `--aplicar` acontece antes de montar o lote. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:297–316`)
- **Se o ramo `registrar_decisao` fosse alcançado com o estado informado**, acrescentaria uma `DecisaoPergunta` com `pergunta_id=51727`, `ato=RESPOSTA`, `ato_em=respondida_em` original, `ato_texto=resposta_colab` já existente, `ato_por_id=NULL`, `resposta_mantem_validacao=True` e o motivo `projecao sem linha na sequencia (anterior a E1 ou carimbo sem ato)`. Com `validada_em` vazio, o ramo geraria só essa decisão. Neste chamador a linha usa `entrada_origem='ato'` e `entrada_em` do banco. Se encontrar a célula, o escritor também insere um `EventoCelula` de outbox. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/models.py:4623–4628`, `app/chamados/models.py:4668–4671`, `app/chamados/models.py:4734–4769`, `app/chamados/models.py:5098–5136`, `app/chamados/models.py:3824–3843`, `app/ponto/portas/celula.py:998–1008`)
- **A resposta original fica preservada.** O ramo chama `registrar()` sem gravar a projeção da `PerguntaDisputa`, preservando texto, instante, validação e materialização. Com texto legível, a razão passa a `aguarda_validacao`, com ação do admin se houver porta alcançável. O teste de âncora terminal registra a decisão e ainda retorna `segue_sem_porta`. Para a #51727, liberação efetiva e delta na apuração ficam [nao verificado]. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/models.py:5066–5072`, `app/chamados/models.py:5098–5121`, `app/chamados/services/tarefa_do_dia.py:174–177`, `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/tests/test_e4_passivo.py:57–72`, `app/docs/BACKLOG.md:1334`)

## 04/12 10:00 · sessao d62f0354459e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a bateria com Django e conferir RED e mutantes antes do Opus final | onde: app/ponto/tests/test_juiz_unico_eventos.py:453

### Casos e cura

- **Exclusão.** Competência vira no dia 21. Escala 08h–17h até 20/11 e 19h–07h com pausa 22h–23h a partir de 21/11. Com E às 22h de 20/11 e S às 21h de 21/11, os dois turnos reivindicam a S. A leitura sob trava usa a mesma união da correção e guarda os dois dias antes do delete. Mesmo com falha injetada apenas no julgamento pós-delete, a exclusão relavra novembro e dezembro. [Caso e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:416) · `app/ponto/turnos.py:3082`, `app/ponto/registro_batida.py:373`.
- **Painel e D4.** Na escala 19h–07h, com E às 05h e S às 12h de 24/10, o painel consultado às 11h59 mostra **23/10, encerrado, sem certidão**. Na escala 08h–17h, com única E às 18h, o D4 às 16h mostra **previsto, sem batida**. O painel passa a fornecer a mesma carga ao mapa, ao encerramento e ao D4, com corte inclusivo em `agora`. [Casos e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:1058) · `app/core/services/painel_op.py:327`, `app/ponto/status_dia.py:273`, `app/ponto/turnos.py:3190`.
- **Retratação.** Na escala 08h–17h, com E às 08h, S às 11h e motivo ativo cadastrado, retratar às 12h tira a S da apuração, desfazer às 13h recompõe o par e retratar às 14h com a cópia antiga tira a S de novo. Repetir às 15h preserva o carimbo das 14h e a trilha. A ação humana e os dois comandos S84 chegam à linha relida sob trava. A resposta humana e o contador do apply leem o resultado da gravação. Se a linha sumiu antes da releitura, a ação humana informa que a marcação não foi encontrada. [Casos e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:848) · `app/ponto/registro_batida.py:287`, `app/ponto/services/retratar_humano.py:172`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/management/commands/diff_passivo_s84.py:79`.

### RED e mutantes

Na base `e28a87753`, os cinco testes novos produziram **6 falhas de asserção e 0 erros**. Na ponta, passaram os cinco. Cada um dos sete mutantes abaixo produziu **1 falha de asserção, 0 erros e rc 1**. [Executor e mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/juiz_unico_eventos_mutantes.py:166).

| Mutação aplicada em memória | Asserção que falhou | [nao verificado]
|---|---|
| Voltar a devolver só o dia do mapa para a marca viva | Novembro ficou fora da relavra. `app/ponto/tests/test_juiz_unico_eventos.py:436` |
| Tirar `ate=agora` do mapa do painel | A entrada apareceu em 24/10. `app/ponto/tests/test_juiz_unico_eventos.py:1074` |
| Deixar o painel chamar o D4 sem passar a carga | O histórico foi carregado duas vezes. `app/ponto/tests/test_juiz_unico_eventos.py:1076` |
| Tirar `ate=agora` da leitura de turnos do D4 | O dia apareceu como `aberto` antes da primeira marca. `app/ponto/tests/test_juiz_unico_eventos.py:1089` |
| Repor o retorno pela cópia na ação humana | A S continuou viva depois do terceiro ato. `app/ponto/tests/test_juiz_unico_eventos.py:877` |
| Repor a guarda pela cópia no apply S84 | A marca ficou viva no apply. `app/ponto/tests/test_juiz_unico_eventos.py:928` |
| Repor a guarda pela cópia no diff S84 | A marca ficou viva no ensaio. `app/ponto/tests/test_juiz_unico_eventos.py:928` |

### Vereditos da bateria

| Bateria | Resultado |
|---|---|
| `ponto.tests.test_juiz_unico_eventos` | **45 passaram, 1 erro de ambiente** no teste que importa `django.db` real. O recorte em memória passou **45/45**. `app/ponto/tests/test_juiz_unico_eventos.py:453` |
| `core.tests.test_medida_turno_do_par` e `ponto.tests.test_contract_no_batida_date` | **35/35 e 10/10** com `SimpleTestCase` substituído por `unittest.TestCase` em memória. O registro B1 aponta para a mesma expressão, agora na linha 3104. `app/core/tests/test_medida_turno_do_par.py:343`, `app/ponto/turnos.py:3104`, `app/ponto/tests/test_contract_no_batida_date.py:533` |
| `ponto.tests.test_feriado_um_juiz`, `ponto.tests.test_porta_batida`, suítes Django do painel e da retratação | Execuções tentadas e bloqueadas pelos imports do Django. Os casos reais do painel, D4 e retratação com fronteiras em memória passaram acima. `app/requirements.txt:13`, `app/ponto/tests/test_feriado_um_juiz.py:750`, `app/ponto/tests/test_porta_batida.py:14`, `app/core/tests/test_e4_7iii_lote_d4.py:20`, `app/ponto/tests/test_porta_retratar_batida.py:17` |
| Ruff e diff | **Ruff 0.17.4 verde** em `app/` com o `ruff.toml` da raia. `git diff --check` verde. `app/ruff.toml:1` |

### Quem mais lê

| Função | Chamadores e efeito |
|---|---|
| `julgar_evento_da_batida` | `apagar` usa os dias vivos na relavra. Núcleo e cartório leem o antes/depois pelos sinais e pelo save. A revisão C13 lê a união para proteger a faixa. `app/ponto/registro_batida.py:373`, `app/ponto/signals.py:24`, `app/ponto/signals.py:124`, `app/ponto/turnos.py:3119`, `app/ponto/services/par_relampago_na_lista.py:336` |
| `CargaDaJanela.dia_das_batidas` e `_d4_em_lote` | O painel é o leitor do método com corte. `montar_painel_operacional` usa o resultado nas linhas, consumidas pelas duas views do painel. `app/core/services/painel_op.py:330`, `app/core/services/painel_op.py:236`, `app/core/views.py:611`, `app/core/views.py:636` |
| `status_dos_dias_lavrados` | Leem o D4 singular, o painel, os dois pontos do calendário, o espelho, o relatório de furos e a API. `app/ponto/status_dia.py:218`, `app/core/services/painel_op.py:336`, `app/colaboradores/services/calendario.py:151`, `app/colaboradores/services/calendario.py:684`, `app/ponto/services/espelho.py:170`, `app/relatorios/furos.py:129`, `app/api/views.py:1484` |
| `anotar` | Retratação lê o resultado opcional. Restauração, foto, desfazer, flip, aprovação, justificativas, vínculo de pergunta, regularização externa e medição usam a porta com o retorno padrão. `app/ponto/registro_batida.py:331`, `app/ponto/registro_batida.py:350`, `app/ponto/registro_batida.py:395`, `app/ponto/services/retratar_humano.py:204`, `app/ponto/services/flip_batida.py:47`, `app/ponto/views.py:491`, `app/ponto/views.py:1867`, `app/ponto/services/justificativa.py:202`, `app/ponto/services/justificativa.py:497`, `app/chamados/services/acoes_chamado.py:54`, `app/chamados/services/materializacao.py:1663`, `app/chamados/services/regularizacao_ext.py:157`, `app/ponto/management/commands/medir_p95_juiz_unico.py:96` |
| `retratar_batida`, `retratar` e os dois `Command.handle` S84 | A porta atende ação humana, geofence, apply e diff. A view usa a resposta de `retratar`. No apply, o resumo lê o resultado da porta. No diff, `diff_frota.medir` chama a mutação que usa a mesma porta. `app/ponto/services/retratar_humano.py:172`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/views.py:3464`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/management/commands/passivo_disputa_retro.py:175`, `app/ponto/management/commands/diff_passivo_s84.py:82`, `app/ponto/management/commands/diff_passivo_s84.py:87` |

Concorrência com banco real, custo em produção e impacto financeiro efetivo [nao verificado]. A certificação fica com Code e Opus. `../.claude/skills/cura-e-selos/SKILL.md:35`.

LEI-AKITA: origem=`app/ponto/turnos.py:3082`, `app/ponto/status_dia.py:273`, `app/ponto/registro_batida.py:287`, testemunha=`app/ponto/registro_batida.py:373`, `app/core/services/painel_op.py:330`, `app/ponto/services/retratar_humano.py:172`, RED=`app/ponto/tests/juiz_unico_eventos_mutantes.py:166`, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico / escritor unico (`app/docs/GLOSSARIO.md:12`).

## 04/12 09:55 · sessao f836c2fae861 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: alinhar o aberto diário da API e o recorte do cabeçalho do PDF com a publicação do espelho | onde: app/api/views.py:1512, app/relatorios/pdf_espelho.py:502

**1. Quem deriva o aberto diário?** O espelho julga os períodos normais e de FT juntos e publica as entradas abertas por dia. O calendário lê `datas_em_aberto` para a palavra do dia. O rodapé **Abertos** conta dias com `status='aberto'` do D4, inclusive dias em andamento com todas as saídas registradas. É outra pergunta. `app/ponto/services/espelho.py:426,573,654,808` · `app/colaboradores/services/calendario.py:583,714,796` · `app/ponto/status_dia.py:280` · `app/templates/colaboradores/partials/_calendario_grade.html:191`

**2. Os quatro RED mordem?** Os quatro passaram na cópia atual e falharam por asserção ao executar, em memória, as funções originais do pai com os testes atuais. Os dez mutantes ensaiados para essas regras também falharam por asserção. `app/chamados/tests/e4_catracas.py:4` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:202,227,249` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14`

| RED | Falha observada no pai |
|---|---|
| FT no espelho e no PDF | A FT já aparecia. O teste acusou duas chamadas ao juiz, com uma esperada. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:219,225` |
| Zero gravado, online indisponível | Com gravado `0`, a linha do espelho, a observação do PDF e o contador de dias ainda acusavam aberto. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:233,246` |
| Calendário lê a FT publicada | O dia já saía aberto pelo caminho antigo. A chamada ao espelho ficou em zero. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:259,270,271` |
| Trava do TXT | A trava seguiu o online nos dois sentidos e também foi atribuída ao colaborador sem registro. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:17,21,59` |

**3. TXT e zero gravado.** Com gravado `0` × online `1`, a trava de turno aberto sai e o registro pode receber o carimbo. Com gravado `3` × online `0`, a trava barra o carimbo. Sem registro, o online fica fora dessa trava e o ID fica fora da seleção do carimbo. A inclusão no TXT segue o `status` do item. O teste confirma os três vereditos e a seleção do primeiro ID. `app/folha/export.py:934,939,947` · `app/folha/views.py:220,225,250,271` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:59`

**4. Quem mais lê?** Na mesma competência, tela, ficha e resumo mensal da API leem `turnos_abertos` do espelho. O zero gravado limpa a lista e os avisos por turno na competência. Furos e saídas órfãs ainda podem compor `datas_em_aberto`. `app/ponto/views.py:162` · `app/templates/ponto/espelho.html:90,199` · `app/colaboradores/services/ficha.py:200,206` · `app/api/views.py:1433,1665` · `app/relatorios/cartao_pela_celula.py:345` · `app/ponto/services/espelho.py:1323` · `app/ponto/services/dia_decidido.py:351`

- **Bloqueio 1 — API diária.** A API calcula `dias[].turno_aberto` pela geometria. A execução isolada das expressões devolveu total mensal `0` e `turno_aberto=True` no dia, enquanto o espelho publica `realizado_aberto=False` para a competência. `app/api/views.py:1443,1512,1561` · `app/ponto/services/espelho.py:1323`
- **Bloqueio 2 — PDF.** A observação lê as entradas publicadas, mas as linhas terminam ontem e o cabeçalho copia a lista da janela pedida. Reproduzi em memória um turno de hoje já fora de curso. A c6 contou **1 dia em aberto** no cabeçalho com a linha de hoje ausente. O pai contou **0** nesse caso. A pauta do DP também lê essa lista do PDF. `app/relatorios/pdf_espelho.py:255,502,522,697,869` · `app/ponto/services/dias_em_aberto.py:112`

**5. Diff c6.** **0** `try` novos, **0** `except` novos e **0** ocorrências adicionadas de termos de remendo como `remendo`, `gambiarra`, `fallback`, `workaround` ou `por enquanto`. Saiu **1** ocorrência de `por enquanto`. O `try/except` do calendário já estava no pai. `app/colaboradores/services/calendario.py:579,584` · `app/folha/export.py:935` no pai.

Incidência em produção, gravação real do carimbo e renderização no app **[nao verificado]**.

## 04/12 09:51 · sessao b7660d68e021 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar o RED-CERTO e opus verificar a volta | onde: bin/tests/test_suite_impacto.py:237, bin/tests/test_suite_impacto.py:467

LEI-AKITA: origem=bin/suite_impacto_mapa.py:79, bin/suite_impacto.py:122, bin/suite.sh:284 | testemunha=app/chamados/tests/test_contract_texto_com_carimbo.py:35, bin/tests/test_suite_impacto.py:467 | RED=bin/tests/test_suite_impacto.py:237, :242, :274, :287, :363, :467 | quem-mais-le=bin/vizinhos_da_volta.py:27, bin/volta_intermediaria.sh:41 | juizes novos=0, regras nos instrumentos existentes | padrao=n/a (instrumento)

- O mapa `impacto-v3` propaga `F` pelo fecho estático de imports locais, incluindo `__init__.py`, imports relativos, imports dentro de funções e ciclos. Os 13 leitores apontados no anexo receberam `F *` na varredura estática da cópia. Mapas v2 devolvem `INTEIRA`. `bin/suite_impacto_mapa.py:58`, `bin/suite_impacto_mapa.py:79`, `bin/suite_impacto.py:18`, `bin/suite_impacto.py:34`
- O seletor devolve `INTEIRA` para memoização por atribuição e consulta `F` exato e `F *` para Python em `app/docs/` antes da dispensa. `bin/suite_impacto.py:122`, `bin/suite_impacto.py:215`
- Escolhi derivar `volta-inteira <base>` no próprio `suite.sh`. Com `--dir`, `--volta` e motivo vazio, o script declara o motivo após o seletor devolver `INTEIRA` e os selos passarem. Assim, a mesma chamada entrega todas as labels ao executor e a guarda segue recusando uma inteira avulsa sem motivo ou com motivo `volta-inteira` fornecido pelo chamador. `bin/suite.sh:256`, `bin/suite.sh:284`, `bin/suite.sh:336`, `bin/tests/test_suite_impacto.py:467`

**RED local.** Na base `6639b41b1`, os seis métodos novos produziram 13 falhas de asserção e zero erros. Na cura, os 33 casos de host executados passaram. Cada mutante abaixo produziu a falha esperada. `bin/tests/test_suite_impacto.py:237`, `bin/tests/test_suite_impacto.py:274`, `bin/tests/test_suite_impacto.py:363`, `bin/tests/test_suite_impacto.py:467`

- **Mapa.** Cortar a propagação perde o `F` do contrato de carimbo e dos helpers. Excluir `__init__.py`, ignorar imports relativos ou olhar só o topo da AST derruba o subcaso correspondente. `bin/tests/test_suite_impacto.py:237`, `bin/tests/test_suite_impacto.py:242`
- **Seletor.** Voltar a reconhecer cache só em decoradores devolve recorte nos três casos de atribuição. Dispensar `docs/` antes de consultar `F` omite o leitor. Apagar só a consulta pelo caminho derruba o caso sem `F *`. Aceitar o mapa v2 devolve recorte. `bin/tests/test_suite_impacto.py:274`, `bin/tests/test_suite_impacto.py:287`, `bin/tests/test_suite_impacto.py:363`
- **Volta.** Apagar o motivo interno restaura o rc 2. Apagar a entrada da inteira da volta na rota derruba a asserção de passagem pela rota simulada. `bin/tests/test_suite_impacto.py:467`

Bateria de host completa, execução real da inteira e certificação por Code e opus **[nao verificado]**.

## 04/12 09:50 · sessao 0bfc4248621b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho bloqueia 3 | proximo: curar os três caminhos e repetir RED e mutantes antes do Opus final | onde: app/ponto/turnos.py:3090, app/ponto/status_dia.py:273, app/ponto/services/retratar_humano.py:169

### Bloqueios de comportamento

1. **PK múltipla — cura a classe no julgamento antes/depois, mas a exclusão ainda pode perder uma competência.** A união percorre todos os turnos das duas versões e reúne seus dias, inclusive quando a correção muda só a hora e preserva a assinatura dos turnos. Já a leitura da marca viva feita por `apagar` ainda retorna um único dia. Reproduzi com a fixture de dupla reivindicação de 20–21/11 e uma falha injetada só no julgamento pós-exclusão. A marca foi excluída e o callback chamou a lavra de dezembro, omitindo novembro. O caminho normal dessa fixture lava os dois. A leitura viva precisa guardar todos os dias reivindicantes antes do delete. `app/ponto/turnos.py:3088–3112`, `app/ponto/registro_batida.py:367–374`, `app/ponto/signals.py:19–33`, `app/ponto/tests/test_juiz_unico_eventos.py:379–400`

2. **Corte inclusivo — cura a carga das três portas de encerramento, mas o D4 mistura dois históricos.** O filtro `timestamp__lte=ate` roda antes do pareamento. No painel, o mapa por PK vem da carga inteira e o encerramento vem da carga cortada. Reproduzi com escala 19h–07h, E em 24/10 às 05h e S às 12h. Às 11h59, o juiz com corte atribui a E a 23/10, já encerrado naquele instante, mas o painel grava 24/10 e deixa `dia=None`. No D4 direto, com escala 08h–17h e apenas uma E às 18h, a consulta às 16h devolveu `aberto` com rótulo de batidas com saída, embora a carga cortada estivesse vazia. O golden substitui o leitor D4 real por um dublê. As duas decisões precisam consumir o mesmo histórico cortado. `app/ponto/turnos.py:3002–3004`, `app/ponto/turnos.py:3166–3191`, `app/core/services/painel_op.py:327–338`, `app/ponto/status_dia.py:270–284`, `app/ponto/tests/test_juiz_unico_eventos.py:919–924`

3. **Retratação — cura a classe dentro da porta de escrita, mas a ação humana pode sair antes da trava.** `anotar` decide pela linha relida sob trava, preserva o primeiro carimbo e só agenda a relavra quando grava. Pela ação humana, reproduzi a sequência retratar → desfazer → retratar com a cópia obtida antes de desfazer. O terceiro ato respondeu “já estava retratada”, com a linha viva, zero chamadas à trava e zero trilhas. O retorno antecipado também existe nos dois comandos S84. A decisão de idempotência precisa chegar à porta sob trava. `app/ponto/registro_batida.py:285–319`, `app/ponto/registro_batida.py:323–330`, `app/ponto/services/retratar_humano.py:169–182`, `app/ponto/services/retratar_humano.py:193–206`, `app/ponto/management/commands/passivo_disputa_retro.py:158–173`, `app/ponto/management/commands/diff_passivo_s84.py:78–85`

### Quem mais lê

| Ponto tocado | Leitores e efeito |
|---|---|
| `turnos.py:2058` | O reconciliador usa o motivo para encerrar ou adiar órfãs. Pelo booleano, o corte afeta a cobrança de entrada, a ponta pequena, o flip automático, as faltas afirmáveis e os dois usos históricos do vigia. O vigia consulta explicitamente o instante deslocado pelo teto e o instante do último evento. `app/chamados/reconciliador.py:1235–1249`, `app/ponto/management/commands/detectar_ausencias.py:461–474`, `app/ponto/services/ponta_pequena.py:58–62`, `app/ponto/services/flip_auto.py:282–283`, `app/ponto/services/fechamento.py:427–441`, `app/ponto/services/vigia_de_hora.py:60–67`, `app/ponto/services/vigia_de_hora.py:119–125` |
| `turnos.py:2116` | Cartório, emissor retroativo e supra-juiz passam a julgar os turnos até o instante da consulta. Os chamadores que fornecem turnos, feriado do posto e par completo, já os carregam com o corte. `app/ponto/services/cartorio.py:1183–1187`, `app/ponto/management/commands/emitir_furo_retroativo.py:62–63`, `app/ponto/management/commands/supra_juiz.py:120–121`, `app/colaboradores/services/feriado_do_posto.py:473–480`, `app/ponto/turnos.py:2147–2150`, `app/ponto/turnos.py:2186–2193` |
| `turnos.py:3097` | Núcleo e cartório recebem os dias ampliados pelos sinais. Fechamento por evento e restauração usam esses dias na lavra. A revisão C13 pode ampliar a faixa protegida e oferecer só ratificação. A leitura viva de `apagar` continua no ramo de um dia do bloqueio 1. `app/ponto/signals.py:19–30`, `app/ponto/signals.py:120–129`, `app/ponto/registro_batida.py:211–218`, `app/ponto/registro_batida.py:341–374`, `app/ponto/services/par_relampago_na_lista.py:335–340` |
| `turnos.py:3186` | Painel e leitor D4 passam a julgar o encerramento com corte. O D4 também alimenta calendário, espelho, relatório de furos e API. Painel e D4 passaram a pedir duas cargas históricas quando consultam a mesma janela com e sem corte. Confirmei as duas cargas no painel em memória. `app/core/services/painel_op.py:327–336`, `app/ponto/status_dia.py:270–274`, `app/ponto/turnos.py:3166–3175`, `app/colaboradores/services/calendario.py:684`, `app/ponto/services/espelho.py:170`, `app/relatorios/furos.py:129`, `app/api/views.py:1484` |
| `registro_batida.py:290` | A sentinela é exclusiva de `retratar_batida`. Recusa de geofence, ação humana e os dois comandos S84 recebem a guarda quando chegam à porta. Aprovação, foto, justificativa, vínculo de pergunta, flip, correção e restauração seguem a comparação normal de campos. A correção externa também recebe a união ampliada na lavra. `app/ponto/registro_batida.py:290–319`, `app/ponto/registro_batida.py:328–347`, `app/ponto/registro_batida.py:391`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/views.py:491`, `app/ponto/services/justificativa.py:202`, `app/chamados/services/materializacao.py:1663`, `app/ponto/services/flip_batida.py:47`, `app/chamados/services/regularizacao_ext.py:157–160` |

### RED, catracas e texto

- **RED e mutantes mordem.** Rodei os testes em memória, lendo a fonte da base pela cópia `a7c1b5b46` no lugar de `git show`. A base deu **6 falhas de asserção e 0 erros**. Perde outubro na correção, encerra cedo nas três portas e no painel, e troca o carimbo de 12h por 13h. Os cinco mutantes morreram pelos respectivos motivos, com **1, 1, 1, 2 e 1** falhas e zero erros. Na ponta, passaram **40 testes** desse módulo. O 41º requer `django.db` real, indisponível na cópia. `app/ponto/tests/juiz_unico_eventos_mutantes.py:91–98`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:151–169`, `app/ponto/tests/test_juiz_unico_eventos.py:328`, `app/ponto/tests/test_juiz_unico_eventos.py:424`, `app/ponto/tests/test_juiz_unico_eventos.py:812`, `app/ponto/tests/test_juiz_unico_eventos.py:906–924`
- **Explicador e catraca corretos.** O explicador é idêntico à base. Repor a entrada E fez o selo acusar exatamente `_tz.localtime(ts).date()` como registro obsoleto. Na catraca, B1 continua no mesmo `data_local(anterior.timestamp)`, agora na linha 3102. Repor 3099 fez falhar o selo de linhas. Passaram **45 testes** das duas catracas em memória, com `SimpleTestCase` substituído por `unittest.TestCase`. Os valores vigentes são **9 pareadores, 77 derivações e 74 B1**. **ERRO-BOBO textual preexistente:** a docstring ainda diz 78 derivações e 75 B1. `app/chamados/services/explicador.py:71–88`, `app/ponto/tests/test_contract_no_batida_date.py:534–540`, `app/ponto/turnos.py:3102`, `app/core/tests/test_medida_turno_do_par.py:18`, `app/core/tests/test_medida_turno_do_par.py:114–115`, `app/core/tests/test_medida_turno_do_par.py:343`, `app/core/tests/test_medida_turno_do_par.py:569–573`
- **Delta de seis arquivos:** `try` novos **0**, `except` novos **0**, palavras de remendo da LEI-AKITA **0**. A entrega foi só leitura. Os dois `r.md` solicitados estavam ausentes na cópia. Concorrência com banco real, custo em produção e impacto financeiro efetivo ficam [nao verificado]. `CLAUDE.md:11–13`, `app/ponto/turnos.py:2058`, `app/ponto/turnos.py:2116`, `app/ponto/turnos.py:3097`, `app/ponto/turnos.py:3186`, `app/ponto/registro_batida.py:290`

## 04/12 09:42 · sessao b671f69cb0d2 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code reproduzir o selo e os mutantes e encaminhar ao opus verificador | onde: bin/placar_grade.py:94

O parser compartilhado reconhece o cabeçalho de obra pelas colunas da grade e acompanha o corpo da tabela auxiliar. Um separador inválido após um cabeçalho de obra fora desse corpo encerra a leitura com rc 75. [bin/placar_grade.py:83] [bin/placar_grade.py:94] [bin/gerar_inventario.py:337]

- **RED-CERTO.** Na c6d, `| id | balde | dado |` fez grade, foto e PLACAR saírem 75, apontando a linha seguinte da auxiliar. Na c6c e na c7, os três saíram 0. O teste compara bytes e mtimes da rodada e o conteúdo do PLACAR, exceto o carimbo de medição. Também cobre uma linha auxiliar que repete as dez colunas do cabeçalho de obra. [bin/tests/test_inventario_gerador.sh:494] [nao verificado]
- **Recusa preservada.** Com delimitador inválido no cabeçalho de obra, grade, foto e PLACAR saíram 75, com stdout vazio e `sem fonte: <fonte>:6` no stderr. A rodada ficou intacta mesmo com uma segunda tabela válida. [bin/tests/test_inventario_gerador.sh:530]
- **Mutantes mortos.** Restaurar a decisão pelo prefixo `id | balde` fez o caso de três colunas voltar a 75. Remover apenas a guarda do corpo auxiliar fez o caso de dez colunas voltar a 75. Remover o bloco de recusa fez o caso do delimitador inválido sair 0 e falhar no selo. [bin/placar_grade.py:94] [bin/tests/test_inventario_gerador.sh:527] [bin/tests/test_inventario_gerador.sh:560]
- **Selo inteiro na cópia.** `bash bin/tests/test_inventario_gerador.sh` saiu 0 com **37 casos verdes**. O `--conferir` da GRADE-MESTRA contou 469 obras e zero linhas não lidas. O delta final contém o parser e o selo, com zero `try` ou `except` novos. [bin/tests/test_inventario_gerador.sh:944] [bin/placar_grade.py:239] [bin/placar_grade.py:75]

O RELATO chama o PLACAR e registra a retenção quando o gerador falha. O BACKLOG-TOPO tem leitor próprio. Produção, foto oficial de 17/11 e certificação pelo Code e pelo opus ficam [nao verificado]. [bin/relato.sh:112] [bin/relato.sh:161] [bin/gerar_backlog_topo.py:11]

LEI-AKITA: origem=bin/placar_grade.py:94, testemunha=bin/tests/test_inventario_gerador.sh:494 e bin/tests/test_inventario_gerador.sh:530, RED=linha de dados de tabela auxiliar provoca rc 75 na c6d, quem-mais-le=bin/relato.sh:112 e bin/relato.sh:161, bin/gerar_backlog_topo.py:11 (leitor próprio), juizes novos=0, padrao=Architectural Invariants + Fitness Functions [app/docs/GLOSSARIO.md:14]

## 04/12 09:42 · sessao fbf1fd9724fd · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite com Django e certificar os REDs | onde: app/ponto/tests/test_juiz_unico_eventos.py:424

### Curas e REDs

Os três testes novos passaram na cópia. Na base, produziram seis falhas de asserção e zero erros. Os cinco mutantes F4p também caíram por asserção. A certificação fica com o Code e o opus verificador. `app/ponto/tests/juiz_unico_eventos_mutantes.py:73`, `:151`, `:321`.

| Caso | Cura e mutante |
|---|---|
| A saída de 24/10 passa de 21h para 21h01. A PK continua nos turnos de 23 e 24/10. | O evento reúne os dias de todos os turnos que reivindicam a PK, antes e depois. O teste exige a lavra de outubro e novembro. O mutante remove essa união e sobra apenas novembro. `app/ponto/turnos.py:3095`, `app/ponto/tests/test_juiz_unico_eventos.py:305`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:154`. |
| Previsto 08h–17h, entrada 08h, saída 18h. O dia está aberto às 17h59 e encerra às 18h. | Singular, janela e `CargaDaJanela` passam `ate=agora` à carga histórica, que inclui a marca no instante exato. Três mutantes retiram o corte, um por caminho. O da carga também antecipa a publicação do D4 no painel. `app/ponto/turnos.py:2058`, `:2116`, `:3002`, `:3186`, `app/ponto/tests/test_juiz_unico_eventos.py:901`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:158`. |
| Duas cópias vivas da saída são usadas às 12h e às 13h. | A guarda usa a linha relida sob a trava de `anotar`. A segunda chamada preserva o carimbo das 12h, a trilha única e um único agendamento de lavra. O mutante volta a consultar a cópia do chamador e grava 13h. `app/ponto/registro_batida.py:285`, `:328`, `app/ponto/tests/test_juiz_unico_eventos.py:796`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:167`. |

A entrada `E` obsoleta do explicador saiu do registro. Restaurá-la em memória faz `test_registro_por_sitio` falhar com zero sítios novos e uma entrada obsoleta. A catraca de medidas atualizou apenas a linha congelada de `julgar_evento_da_batida`. `app/chamados/services/explicador.py:76`, `app/ponto/tests/test_contract_no_batida_date.py:534`, `app/core/tests/test_medida_turno_do_par.py:343`.

### Vereditos locais

- **Ruff** passou na árvore `app/` com o `ruff.toml` da raia. `app/ruff.toml:3`.
- **`test_juiz_unico_eventos`** teve 40 de 41 casos aprovados. O caso restante parou ao importar `django.db`. `app/ponto/tests/test_juiz_unico_eventos.py:424`.
- **`test_medida_turno_do_par` e `test_contract_no_batida_date`** passaram, 35 e 10 testes respectivamente, com `SimpleTestCase` substituído por `unittest.TestCase` apenas em memória. A execução com Django fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:109`, `app/ponto/tests/test_contract_no_batida_date.py:6`.
- **`test_feriado_um_juiz`, `test_porta_batida` e os testes Django do painel** foram invocados e ficaram bloqueados por dependências Django ausentes. O D4 real foi exercitado em memória no RED de encerramento. `app/ponto/tests/test_feriado_um_juiz.py:15`, `app/ponto/tests/test_porta_batida.py:14`, `app/core/tests/test_painel_op_turno_aberto_ancora.py:11`, `app/core/tests/test_painel_op_turno_pelo_juiz.py:17`, `app/core/tests/test_e4_7iii_lote_d4.py:20`, `app/core/tests/test_e4_7iii_painel_e_presenca.py:27`, `app/ponto/tests/test_juiz_unico_eventos.py:920`.

### Quem mais lê

| Função tocada | Chamadores diretos de produção |
|---|---|
| `julgar_evento_da_batida` | Julgamento do save, signals de exclusão, porta `apagar` e guarda de reapresentação. `app/ponto/turnos.py:3117`, `app/ponto/signals.py:24`, `:124`, `app/ponto/registro_batida.py:369`, `app/ponto/services/par_relampago_na_lista.py:336`. |
| `dia_encerrado_motivo` | `dia_encerrado` e reconciliador de chamados. `app/ponto/turnos.py:2037`, `app/chamados/reconciliador.py:1235`. |
| `dias_encerrados` | Par completo, prévia de feriado, cartório, emissão retroativa e supra-juiz. Os dois chamadores que fornecem turnos já os carregam com `ate=agora`. `app/ponto/turnos.py:2148`, `app/colaboradores/services/feriado_do_posto.py:473`, `:479`, `app/ponto/services/cartorio.py:1186`, `app/ponto/management/commands/emitir_furo_retroativo.py:63`, `app/ponto/management/commands/supra_juiz.py:121`. |
| `CargaDaJanela.dias_encerrados` | D4 do painel e leitor do status lavrado. `app/core/services/painel_op.py:334`, `app/ponto/status_dia.py:274`. |
| `retratar_batida` | Retratação humana, recusa fora do posto e comandos de passivo. `app/ponto/services/retratar_humano.py:175`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/management/commands/passivo_disputa_retro.py:164`, `app/ponto/management/commands/diff_passivo_s84.py:82`. |
| `anotar` | Retratação, restauração, foto, aprovação, justificativas, flip, ações de chamado, vínculo de pergunta, regularização externa e comando de medição. `app/ponto/registro_batida.py:328`, `:346`, `:391`, `app/ponto/views.py:491`, `:1867`, `app/ponto/services/justificativa.py:202`, `:497`, `app/ponto/services/retratar_humano.py:203`, `app/ponto/services/flip_batida.py:47`, `app/chamados/services/acoes_chamado.py:54`, `app/chamados/services/materializacao.py:1663`, `app/chamados/services/regularizacao_ext.py:157`, `app/ponto/management/commands/medir_p95_juiz_unico.py:96`. |

Impacto e p95 ficam para a sessão [nao verificado].

LEI-AKITA origem=app/ponto/turnos.py:2058,:2116,:3097,:3186 e app/ponto/registro_batida.py:290 | testemunha=app/ponto/tests/test_juiz_unico_eventos.py:305,:796,:901 | RED=app/ponto/tests/juiz_unico_eventos_mutantes.py:151 | quem-mais-le=censo acima | juizes novos=0 | padrao=juiz único

## 04/12 09:40 · sessao aa0ee3232147 · RAMO2-HERANCA-VAO · sonda · origem=Code

RESUMO: achado 1 | proximo: sem vez | onde: app/ponto/motor_calculo_v2.py:2607

### Contagem da sonda

As referências a `q.md` contam as linhas do texto enviado a partir do primeiro `OBRA:`.

| Métrica | Resultado | Fonte |
|---|---:|---|
| Colaboradores | 640 | `q.md:70` |
| Pares | 44.935 | `q.md:71` |
| Vãos não negativos | 44.297 | `q.md:74`, `q.md:50–54` |
| Vãos de 0 a 6 h, inclusive | 18.081 | `q.md:72` |
| Vãos em `[21.540, 21.600)` s | 1 | `q.md:73` |
| Vãos de exatamente 21.600 s | 0, inferido pela ausência da chave | `q.md:55–56`, `q.md:64–75` |
| Vãos em `[21.600, 21.660)` s | 0, inferido pela ausência da chave | `q.md:58–59`, `q.md:64–75` |
| `colab_21600s:<pk>` | Nenhuma linha | `q.md:55–57`, `q.md:64–75` |

Os zeros pressupõem que o bloco raspado preserva todas as linhas de contagem. O script só cria essas chaves quando incrementa o contador e imprime todas as chaves criadas. A integralidade da saída original e o hash Git da cópia ficam [nao verificado]. `q.md:55–65`

### Comparação com o MotorBase

**A subtração coincide quando usa os mesmos dois instantes. A sequência de pares pode divergir.** A sonda subtrai a saída do par anterior da entrada do seguinte em segundos. O motor faz a mesma subtração entre seus períodos, divide por 3.600 e inclui 6 h exatas na herança de `data_jornada`. A RAMO2-LEI-A registra o limite estrito de menos de 6 h. `q.md:50–63`, `app/ponto/motor_calculo_v2.py:2600–2623`, `app/docs/CORTES.md:657`

- **Bordas dos períodos.** A sonda ordena as batidas de cada turno fechado e as toma duas a duas, inclusive dentro do turno. O adaptador gera um período pelas bordas `t.entrada` e `t.saida` e entrega as pausas em separado. O motor também filtra tipos e duplicatas, usa parâmetros próprios no pareamento e pode substituir períodos da geometria por um período definido pela ata. Se a entrada desse período estiver ausente do mapa do juiz de turno, o laço ainda a processa e usa a data civil como ponto de partida. `q.md:42–50`, `app/ponto/adaptador_motor.py:29–45`, `app/ponto/motor_calculo_v2.py:494–533`, `app/ponto/motor_calculo_v2.py:712–718`, `app/ponto/motor_calculo_v2.py:974–989`, `app/ponto/motor_calculo_v2.py:2546–2554`, `app/ponto/motor_calculo_v2.py:2600–2608`
- **Abertos e janela.** A sonda descarta turnos abertos e compara os pares restantes na sequência do colaborador, na janela de 21/08 a 03/12/2026 por `data_turno`. Um período aberto pode receber a herança no motor, mas deixa `_prev_fim = None` para o seguinte. O estado reinicia a cada `calcular_mes`, e a checagem do vão ocorre antes do filtro por competência. `q.md:36–50`, `app/ponto/turnos.py:2005–2009`, `app/ponto/adaptador_motor.py:37–43`, `app/ponto/motor_calculo_v2.py:2581–2582`, `app/ponto/motor_calculo_v2.py:2600–2632`
- **Segundos e fuso.** A sonda subtrai os `timestamp` diretamente. O motor chama `localizar` nas duas pontas, convertendo valores com fuso e interpretando valores sem fuso como hora local. A configuração da cópia usa `America/Sao_Paulo` com `USE_TZ=True`. A busca da batida correspondente à ata usa uma chave por minuto, mas as bordas aceitas recuperam o timestamp da batida com os segundos e microssegundos. `q.md:45–51`, `app/config/settings/base.py:94–96`, `app/ponto/motor_calculo_v2.py:28`, `app/ponto/motor_calculo_v2.py:73–79`, `app/ponto/motor_calculo_v2.py:620–636`, `app/ponto/motor_calculo_v2.py:663–672`, `app/ponto/motor_calculo_v2.py:2606`, `app/ponto/motor_calculo_v2.py:2623`

Quantidade de vãos de 6 h exatas efetivamente avaliados pelo MotorBase em produção, colaboradores envolvidos e efeito na apuração: [nao verificado].

## 04/12 09:39 · sessao db106e200a31 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda RED-CERTO e GREEN dos tres modulos | onde: app/core/tests/smoke_processo.py:10

Os quatro pontos de lançamento usam um helper que abre sessão própria, envia `SIGKILL` ao grupo no prazo e falha com o nome do cenário e o limite. O teste novo usa prazo de 2 s e um alarme independente de 6 s no neto para que o RED também termine. [Helper](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_processo.py:10) · [Teste do neto](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:19) [nao verificado]

- `MUT_SEM_KILL` troca o callback de `fim` por um callback vazio. O RED exige falha do módulo de encerramento em menos de 900 s. [Caso A](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:16)
- `MUT_KILL_SO_FILHO` troca `os.killpg(...)` por `processo.kill()`. O RED exige que o teste falhe na asserção de duração, pois o neto mantém o pipe aberto até seu próprio alarme. [Caso B](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:17) [nao verificado]

A sintaxe dos cinco arquivos Python passou na checagem estática. A causa exata da trava do c8, os dois REDs e o GREEN dos três módulos seguem [nao verificado]. O censo e a LEI-AKITA estão no [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:5). [nao verificado]

## 04/12 09:28 · sessao 77b0006eb0c9 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores indiretos e provar a execução da INTEIRA pela volta | onde: bin/suite_impacto_mapa.py:73, bin/suite.sh:330

**1. A c6 inclui os três exemplos, mas ainda pode omitir contratos.** Rodei o gerador v2 sobre a cópia e confirmei `F *` para `test_pdf_nao_calcula`, B5-j e `test_s5b_porta_unica`. Cada um passa a entrar no recorte quando seu módulo consta no inventário e o Python tocado chega à consulta de fontes. A cura de todos os itens do parecer final c5 fica **[nao verificado]**, pois o parecer integral não veio no dado fornecido. `app/relatorios/tests/test_pdf_nao_calcula.py:82`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167`, `app/ponto/tests/test_s5b_porta_unica.py:33`, `bin/suite_impacto.py:219`

Reproduzi uma omissão com código da cópia. `test_contract_texto_com_carimbo` varre `.py` por `core.censo_fonte.codigo_de`, que abre o arquivo em outro módulo. O gerador emite **zero `F`** para o contrato. Em memória, uma escrita sem carimbo inserida num ramo inalcançável de `furo_sem_canal.medir` fez o verificador do contrato acusar a linha 106. Com um registro `L` simulado para o teste que chama `medir`, o seletor devolveu o recorte com esse teste e omitiu o contrato. `app/chamados/tests/test_contract_texto_com_carimbo.py:148`, `app/core/censo_fonte.py:110`, `app/chamados/services/furo_sem_canal.py:105`, `app/chamados/tests/test_o66_furo_sem_canal.py:109`, `bin/suite_impacto_mapa.py:66`, `bin/suite_impacto.py:230`

A guarda de memoização reconhece os decoradores importados diretamente e os qualificados por `functools`, inclusive aliases de importação. Em memória, `memo = lru_cache(maxsize=64)` seguido de `@memo` escapou, assim como `f = cache(f)`. A consulta de `F` também vem depois do descarte de `app/docs/`, portanto um `.py` modificado ali passa sem consultar os leitores. `bin/suite_impacto.py:124`, `bin/suite_impacto.py:219`

**2. Censo estático por módulo.** Inventariei **2.583 módulos Python com definições `test*`**, dos quais **2.513** estão sob as `LABELS` da régua. A triagem encontrou **614 módulos com sinais de leitura de fonte**. Ao rodar o gerador v2 sobre esses módulos elegíveis, **585** receberam algum `F`, sendo **544** com `F *` e **41** só com vínculo por caminho. Os outros **29** se dividem em **7 dentro da régua sem `F`** e **22 fora das `LABELS`**. Um vínculo por caminho pode cobrir só parte do que o módulo lê. O total semântico de testes individuais que leem fonte e o total de vínculos do mapa noturno efetivo ficam **[nao verificado]**. O mapa real depende da descoberta do runner após a quarentena. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:56`, `bin/suite_impacto_mapa.py:145`, `bin/suite_impacto_runner.py:8`, `app/core/runner_quarentena.py:75`

| Sinal estático, com sobreposição | Módulos | Com algum `F` |
|---|---:|---:|
| `ast.parse`, descontados os casos identificados de fonte sintética entre os candidatos sem vínculo | 374 | 370 |
| `getsource`, `getsourcelines` ou `get_source` | 214 | 194 |
| `glob` ou `rglob` de `.py` | 33 | 33 |
| `open`, `read_text` ou `read_bytes` com indício de fonte Python | 357 | 355 |
| Chamadas a `codigo_de` ou `linhas_de_codigo` | 32 | 25 |

O filtro de leitura é uma triagem. Por exemplo, `ast.parse` também recebe strings de teste. Os números da coluna `F` vêm da regra efetiva do gerador. `app/chamados/tests/test_e4c_f5_item1_devolucao_ato_ou_coluna.py:32`, `bin/suite_impacto_mapa.py:56`, `app/core/censo_fonte.py:110`

**Dentro da régua, sem `F`, na triagem:**

- `app/chamados/tests/test_contract_autor_muda.py:40`, `app/chamados/tests/test_contract_pergunta_fato.py:21`, `app/chamados/tests/test_contract_texto_com_carimbo.py:161`
- `app/chamados/tests/test_contract_via_muda.py:22`, `app/chamados/tests/test_contract_via_sem_declaracao.py:67`
- `app/core/tests/test_contract_import_local_resolve.py:72`, `app/core/tests/test_contract_reciclagem.py:46`

**Mais seis leitores indiretos confirmados fora dessa triagem, todos sem `F`:**

- `app/chamados/tests/test_e1_v15g.py:141` e `app/chamados/tests/test_e3_item1b.py:224` leem pelo helper de `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:333`.
- `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:216` chega a `inspect.getsource` por `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:45` e `app/chamados/tests/cortes_f2_f9_apoio.py:109`.
- `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` chama a varredura de `app/chamados/tests/e4b_c12_ast.py:32`.
- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:29` e `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:25` delegam a leitura a `app/chamados/tests/test_e4c_f5_selo_chamada.py:152`.

**Fora das `LABELS`, os 22 da triagem ficam em `mensageria/nucleo/tests/`:**

- `test_contract_host_do_tenant.py:74`, `test_eixo_dia.py:69`, `test_esmeril_haiku.py:36`, `test_estrategia_da_fila.py:195`, `test_fabrica_ligada.py:79`
- `test_ferramenta_certificacao.py:41`, `test_ferramenta_chamados_em_competencia_trancada.py:34`, `test_ferramenta_contratos_estruturais.py:45`, `test_ferramenta_devices_por_plataforma.py:34`, `test_ferramenta_dia_da_frota.py:41`, `test_ferramenta_em_turno_agora.py:42`
- `test_ferramenta_erro.py:7`, `test_ferramenta_ficha.py:39`, `test_ferramenta_legenda.py:27`, `test_ferramenta_pessoa.py:98`, `test_ferramenta_resolver_dia_recusado.py:33`, `test_ferramenta_senhas_provisorias.py:33`, `test_ferramenta_turno_invariante.py:47`
- `test_haiku_argumenta.py:44`, `test_jornada_de_onde.py:77`, `test_pedido_de_lote.py:47`, `test_procedimentos_no_prompt.py:117`

Os selos shell também ficam fora do mapa e têm execução própria na bateria de host. Dois exemplos que leem Python são `bin/tests/test_mapa_juizes.sh:21` e `bin/tests/test_ia_mapa_ferramentas.sh:12`. O censo semântico dos selos shell fica **[nao verificado]**. `bin/suite_impacto_host.sh:5`, `bin/suite_impacto_mapa.py:145`

**3. Os REDs falham pelo motivo certo.** Executei os dois métodos em memória, com Git e E/S simulados. Os blobs dos instrumentos da c5 reconstruídos do delta conferiram com os do anexo. Na **c5**, os três subcasos AST falharam porque faltou `test_estrutura`, e o de memoização falhou porque saiu um recorte em vez de `INTEIRA`. Foram **4 falhas e 0 erros**. Na **c6**, os dois métodos passaram. Remover toda a inclusão `F` matou os três subcasos AST. Remover **só a inclusão por caminho** deixou todos verdes, pois o caso literal usa `read_text`, ganha `F *` também e ainda entra. Falta um caso em que a seleção dependa exclusivamente de `F <caminho>`. `bin/tests/test_suite_impacto.py:183`, `bin/tests/test_suite_impacto.py:217`, `bin/tests/test_suite_impacto.py:230`, `bin/suite_impacto_mapa.py:68`, `bin/suite_impacto.py:230`

**4. A volta intermediária reconhece `INTEIRA`, mas a porta comum recusa sem `--motivo`.** `vizinhos_da_volta.py` delega ao seletor e o par gerador/leitor concorda em v2. Um v1 devolve `cabeçalho do mapa inválido`, que o seletor converte em `INTEIRA`. O mesmo caminho vale para a nova guarda de cache. A chamada intermediária envia `--volta` sem motivo. Executei a guarda real de `suite.sh` em memória com `_decisao=INTEIRA` e confirmei **rc 2** antes de rodar a suíte. O wrapper registra a volta como vermelha. A guarda já existia e o próprio selo de template espera rc 2, embora o contrato da obra diga que a volta sem mapa cai na inteira. A rota final com motivo tem passagem própria. `bin/vizinhos_da_volta.py:27`, `bin/suite_impacto.py:36`, `bin/suite_impacto.py:227`, `bin/suite_impacto.py:264`, `bin/volta_intermediaria.sh:39`, `bin/volta_intermediaria.sh:59`, `bin/suite.sh:266`, `bin/suite.sh:330`, `bin/tests/test_suite_impacto.py:395`, `app/docs/RELATO.md:652`

O **ESTADO** lê recibos, marcos de janela e merges. A mudança de versão do mapa fica fora dessa interface. A medição real de inteiras por pouso fica **[nao verificado]**. `bin/gerar_estado.py:323`, `bin/suite_impacto_estado.py:9`, `bin/suite_impacto_estado.py:26`

**5. Remendos e JUIZ-FECHADA.** No delta, **0 `try`, 0 `except` e 0 ocorrências** de `remendo`, `paliativo`, `contorno`, `fallback`, `gambiarra`, `workaround`, `hack`, `quebra-galho`, `tapa-buraco`, `hotfix` ou `shim`. **0 de 3 arquivos** tocam a JUIZ-FECHADA. Executei a função do wrapper sobre os três caminhos e conferi o texto do selo na base e na c6. `bin/suite_impacto.py:124`, `bin/suite_impacto_mapa.py:56`, `bin/tests/test_suite_impacto.py:133`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`

## 04/12 09:28 · sessao 1928706d0b66 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir os tres caminhos funcionais e comprovar impacto e p95 na arvore recomposta | onde: app/ponto/turnos.py:3095

O diff está **vermelho**. Dos seis bloqueios do `ver_f4m`, três estão curados no recorte original, um está parcialmente curado e dois seguem sem comprovação. A leitura da cópia revelou mais dois defeitos de comportamento. O relato enumera os seis bloqueios originais em `app/docs/RELATO.md:647`.

## Recomposição

Conferi os 18 blobs de destino do `delta.diff`. Todos coincidem com a cópia, inclusive `ponto/turnos.py` (`fd0ee75d2`). No trecho em conflito, a cópia mantém a célula fornecida como autoridade dentro da janela declarada, inclui a escala geradora entre as candidatas, segmenta pelo vínculo do dia e reaproveita o DNA congelado. A carga histórica, o limite inclusivo `ate` e a reapresentação C13 também estão presentes. A preservação **integral** do que entrou entre a base antiga e `34be83b7b`, e do que estava em `a54efa4bb`, fica **[nao verificado]**. A cópia veio sem os objetos Git necessários à comparação. `app/ponto/turnos.py:1850`, `:1915`, `:1942`, `:3002`, `:3041`, `:3059`.

O `ARQUITETURA.mmd` bateu com a renderização em memória. A comparação integral do `MAPA.md` exige o resolvedor de URLs do Django e fica **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:911`, `:921`, `:799`; `app/core/portas_da_tela.py:130`.

## Os seis bloqueios do `ver_f4m`

| Item | Veredito na cópia |
|---|---|
| 1. Impacto | **Aberto [nao verificado].** O relato registra a colheita de `impacto2`. O DIFF pareado, o resultado por competência e a vinculação ao hash recomposto não vieram no dado. `app/docs/RELATO.md:647`, `:665`, `:18221`. |
| 2. p95 | **Aberto [nao verificado].** O comando existe e tem guarda de ensaio. O p95 comparativo não veio no dado. O tempo de `registrar_batida` é medido dentro de uma transação revertida, portanto exclui a lavra agendada em `on_commit`. Painel e fechamento da frota têm amostras próprias. `app/ponto/management/commands/medir_p95_juiz_unico.py:30`, `:54`, `:60`, `:89`, `:99`; `app/ponto/services/fechamento.py:1992`. |
| 3. `anotar` julga o antes obsoleto | **Parcial.** O cenário original usa a linha relida sob trava e o save seguinte captura seu próprio antes. A guarda de `retratar_batida` ainda consulta a instância do chamador antes da trava. Em memória, duas cópias vivas da mesma marca produziram duas trilhas e a segunda trocou o carimbo de 12h por 13h. O RED existente altera o `tipo` da cópia, e o teste de idempotência relê a linha antes de repetir. `app/ponto/registro_batida.py:284`, `:302`, `:315`; `app/ponto/signals.py:36`; `app/ponto/tests/test_juiz_unico_eventos.py:759`, `:769`; `app/ponto/tests/test_porta_batida.py:66`. |
| 4. Regularização como segundo escritor | **Curado no escopo auditado.** O lote chama `registrar_batida`, `anotar` e `apagar`. A trava dos donos antecede a verificação de disputa aberta. Os mutantes que devolvem o `save` e o `delete` diretos falharam por asserção. `app/chamados/services/regularizacao_ext.py:67`, `:104`, `:139`, `:157`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:114`; `app/ponto/tests/test_juiz_unico_eventos.py:792`, `:805`. |
| 5. C6 em lote sem corte | **Curado no C6.** O singular e o lote passam `ate=agora`. A carga filtra por `timestamp <= ate`, e o C6 recorta o resultado por `data_turno`. O RED distingue um segundo antes da saída do instante exato. `app/chamados/juizes.py:451`; `app/chamados/services/carga_pergunta_viva.py:161`; `app/ponto/turnos.py:3002`, `:3163`; `app/ponto/tests/test_juiz_unico_eventos.py:815`. |
| 6. `par_completo` por recorte civil | **Curado no singular e na janela.** O singular encontra os dias pelos turnos que contêm as duas PKs. Ambos respeitam o instante informado. Os mutantes de recorte civil e de remoção do corte falharam por asserção. `app/ponto/turnos.py:2139`, `:2187`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:129`; `app/ponto/tests/test_juiz_unico_eventos.py:831`, `:841`. |

## Dois defeitos de comportamento na árvore recomposta

- **Uma correção pode deixar uma competência sem lavra.** Reusei em memória o caso de dupla reivindicação do teste e movi a saída de 21h para 21h01. A PK continuou nos turnos de 23 e 24/10, que pertenciam a competências distintas. A porta entregou somente 24/10 e chamou somente a lavra de novembro. O mapa por PK sobrescreve o primeiro dia, e a assinatura empregada para detectar mudanças compara PKs e estado aberto. Mudar só o instante preserva essa assinatura. `app/ponto/tests/test_juiz_unico_eventos.py:282`; `app/ponto/turnos.py:2981`, `:3095`, `:3104`; `app/ponto/registro_batida.py:310`; `app/ponto/services/fechamento.py:1968`.
- **O encerramento direto e em lote leem batida posterior ao corte.** Em memória, com turno previsto 08h–17h, entrada às 08h e saída às 18h, às 17h59 tanto `dia_encerrado` como `dias_encerrados` responderam encerrado. Com a geometria cortada às 17h59, o veredito foi aberto. A variante de `CargaDaJanela` também carrega os turnos sem `ate`, e o painel consome essa resposta. `app/ponto/tests/test_juiz_unico_eventos.py:841`; `app/ponto/turnos.py:2052`, `:2115`, `:3179`; `app/core/services/painel_op.py:327`.

## Escritores, leitores e derivações

| Dado | Escritor → leitores |
|---|---|
| `Batida.colaborador`, `timestamp`, `tipo`, `origem`, `canal` e demais campos de criação | `registrar_batida` cria. `anotar` altera os campos autorizados, incluindo `timestamp`, `tipo`, aprovação, retratação, foto, justificativa e pergunta de origem. `apagar` exclui. A carga histórica lê o universo apurável pelo colaborador, instante e `retratada_em`. O censo AST de `app/` encontrou as escritas atribuídas a `Batida` na porta. `app/ponto/registro_batida.py:119`, `:174`, `:238`, `:304`, `:353`, `:415`, `:425`; `app/ponto/turnos.py:2896`, `:3002`; `app/core/censo_escritas.py:701`. |
| Versão anterior, dias afetados e projeções | `anotar` fornece `_batida_anterior_travada`, e o `pre_save` captura `_batida_anterior` quando necessário. O juiz escreve `_dias_salvamento`; o receiver de exclusão escreve `_dias_exclusao`. Núcleo, cartório e fechamento consomem os dias. O núcleo escreve `TurnoMaterializado`; o fechamento escreve o mensal e delega a lavra a `dia_pago`. `app/ponto/registro_batida.py:284`, `:369`; `app/ponto/signals.py:19`, `:36`, `:120`; `app/ponto/turnos.py:3112`; `app/ponto/nucleo.py:40`, `:61`; `app/ponto/services/fechamento.py:1051`, `:1245`, `:1300`; `app/ponto/services/dia_pago.py:394`. |
| `data_turno`, mapa por PK e estado da regularização | O pareador produz `data_turno`; a mesma carga produz o mapa para espelho, painel e adesão. A regularização lê ação, alvo e horário, chama a porta da batida e grava `batida_alvo`, `aplicada_em`, referências de entrada/saída e o estado do lote. `app/ponto/turnos.py:1951`, `:2981`, `:3060`; `app/ponto/services/espelho.py:471`; `app/core/services/painel_op.py:330`; `app/colaboradores/services/pos_vinculo.py:37`; `app/chamados/services/regularizacao_ext.py:127`, `:166`, `:192`, `:201`. |

O parecer por turno converge no mesmo pareador nesses caminhos. A dívida de juiz paralelo continua registrada em **102 sítios J, 65 escopos**, incluindo o degrau que deriva o dia civil de uma PK em `chamados/juizes.py`, no singular e no lote. O placar conserva a célula vermelha. Há ainda relógio fora da borda no `flip`, quando falta `TurnoMaterializado`, e no cartório acionado pelo signal, que lê o relógio novamente. `app/chamados/juizes.py:52`, `:202`; `app/ponto/tests/test_contract_no_batida_date.py:169`, `:497`, `:516`; `app/core/contratos_estruturais.py:225`; `app/ponto/services/flip_batida.py:54`; `app/ponto/signals.py:97`; `app/ponto/services/cartorio.py:2082`, `:2108`, `:2117`.

## REDs, exceções e catracas

- **`test_feriado_um_juiz.py:130/:138`.** O primeiro verifica a propagação das duas falhas de lavra e o rollback por meio da transação simulada. O segundo verifica que a marca restaura e que o mensal fica sem escrita fora do universo. Ambos substituem a carga histórica por `{}`, então nenhum detecta a perda de um dia julgado no save. O relógio do fechamento está fixado nos dois. Execução desses dois testes com Django **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz.py:130`, `:138`, `:163`, `:178`, `:221`, `:230`, `:243`, `:336`.
- **`test_porta_batida.py:85/:90`.** O primeiro exige a recusa de `canal`. O segundo exige que `timestamp` mude no banco, mas passa sem pedir ou verificar a lavra prometida no comentário. Os dois usam `_batida()`, que lê `timezone.now()` real. O selo estático passou porque o arquivo já consta da dívida de relógio. `app/ponto/tests/test_porta_batida.py:44`, `:85`, `:90`; `app/ponto/registro_batida.py:310`; `app/core/tests/testes_sem_relogio.txt:411`.
- **`test_contract_crons.py:227`.** O endereço correto é `app/chamados/tests/test_contract_crons.py:227`. Rodei a asserção em memória. Passou com a declaração e falhou citando `medir_p95_juiz_unico` ao retirar só essa chave. O teste cobre a declaração do comando. `app/config/crons.py:770`; `app/chamados/tests/test_contract_crons.py:214`, `:227`.
- **Exceções e mutantes.** O `except Exception` de registro foi movido para `_proteger_fechamento_por_evento`, que agora também protege o agendamento após exclusão. No fechamento, a captura existente passou a operar por dia. O `IntegrityError` da correção externa já existia no trecho antigo do anexo. Os nove mutantes F4n acessíveis em memória falharam por asserção. Os antigos `m2`, `m4` e `m5` pararam no `git show` antes do teste, portanto a mordida deles nesta cópia fica **[nao verificado]**. `app/ponto/registro_batida.py:200`, `:371`; `app/ponto/services/fechamento.py:1971`, `:1986`; `app/chamados/services/regularizacao_ext.py:156`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:61`, `:83`, `:155`, `:162`, `:165`.
- **77/74 bate.** Rodei o censo do próprio teste sobre **788 arquivos**, sem ilegíveis. Deu **9 pareadores, 77 derivações, A1=6 e B1=74**. Os **35 testes** da catraca passaram em memória, incluindo identidades, composição e linhas. **ERRO-BOBO na outra catraca:** `test_registro_por_sitio` falhou por uma entrada `E` obsoleta em `_explicar_validada`. O registro espera `_tz.localtime(ts).date()` e o código atual usa limites por instante. O teste apontou zero sítios novos. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:513`, `:553`, `:569`; `app/ponto/tests/test_contract_no_batida_date.py:199`, `:536`; `app/chamados/services/explicador.py:76`.

## 04/12 09:25 · sessao d11c4d88dd6b · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: vermelho 1 | proximo: distinguir cabeçalho de obra de dado em tabela auxiliar e ampliar o selo para três colunas | onde: bin/placar_grade.py:93

1. **A c6d cura o vermelho original e introduz uma recusa indevida.** Na grade ou na foto da fixture, o delimitador inválido agora dá rc 75, stdout vazio e `sem fonte: <fonte>:6` no stderr. As saídas da rodada ficam intactas e a segunda tabela válida não encobre o erro. Os casos existentes de tabela interrompida e de auxiliar com duas colunas passaram em memória. A regressão aparece numa tabela auxiliar válida de três colunas com a linha de dados `| id | balde | dado |`. O gerador e o PLACAR saíram 0 na base e 75 na c6d, que apontou a linha seguinte como separador inválido. [bin/placar_grade.py:90](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:90) [bin/gerar_inventario.py:577](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:577) [bin/tests/test_inventario_gerador.sh:471](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_inventario_gerador.sh:527](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:527)

2. **O caso novo falha pela regra certa na base e mata o mutante.** Executei a função do selo em memória, com armazenamento e trava simulados. A base reconstruída pelo delta, com os três hashes de blob conferidos, e o mutante que só remove o bloco de recusa falharam no mesmo `assert`. Grade e foto saíram 0 e alteraram a rodada. O PLACAR saiu 0 e gerou saída com duas obras lidas. A c6d passou nas três verificações. O selo de ponta a ponta em disco ficou [nao verificado]. [bin/placar_grade.py:93](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:93) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494) [bin/tests/test_inventario_gerador.sh:524](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:524)

3. **Leitores.** Na GRADE-MESTRA da cópia, os sete cabeçalhos de obra têm delimitador válido. O `--conferir` saiu 0 com 469 obras e zero linhas não lidas. Em memória, `--placar` gerou a saída, `--cabecalho` reproduziu os mesmos bytes e a leitura atual da ESPINHA-E retornou 77 obras. O BACKLOG da cópia não tem linha com o prefixo `id | balde`. O gerador o indexa por ID fora do parser da grade, e o leitor próprio do BACKLOG-TOPO saiu 0 em memória. [app/docs/GRADE-MESTRA.md:35](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/app/docs/GRADE-MESTRA.md:35) [bin/placar_grade.py:222](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:222) [bin/gerar_inventario.py:336](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:336) [bin/gerar_inventario.py:386](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:386) [bin/gerar_backlog_topo.py:11](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_backlog_topo.py:11)

   No `relato.sh`, o rc 75 do PLACAR sobre a grade atual vira rc 1 e interrompe o fluxo antes do gerador e da publicação. Com grade válida e foto inválida, o rc 75 vem do gerador e cai no ramo que registra `inventário retido` e segue. O selo de RELATO simula sucesso do PLACAR e, portanto, não cobre o primeiro caminho. Produção, a foto oficial de 17/11 e a publicação completa ficaram [nao verificado]. [bin/relato.sh:112](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:112) [bin/relato.sh:161](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:161) [bin/gerar_inventario.py:444](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:444) [bin/tests/test_inventario_gerador.sh:719](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:719)

4. **Contagem no delta.** Zero `try` novos e zero `except` novos. Zero palavras de remendo nas adições, na busca por `remendo`, `gambiarra`, `paliativo`, `provisório`, `contorno`, `hack`, `workaround`, `fallback`, `bypass`, `shim`, `TODO` e `FIXME`. [bin/placar_grade.py:70](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:70) [bin/gerar_inventario.py:337](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:337) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494)

5. **JUIZ-FECHADA.** A função `fechada()` devolveu `False` para os três caminhos do delta. O selo tem zero correspondências com os 12 nomes protegidos, tanto na base reconstruída quanto na c6d. [bin/codex_pergunta.sh:278](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:278) [bin/codex_pergunta.sh:332](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:332)

## 04/12 09:20 · sessao 2c9dbdc32b66 · RAZAO-DA-SOBRA · construtor · origem=Code

C6 construída na cópia. O PDF e o calendário leem os abertos publicados pelo espelho. O zero gravado retira o aviso de turno aberto das linhas da competência e governa o carimbo automático do TXT, mesmo com um turno aberto na apuração online. O rodapé `Abertos` do calendário agrega o status D4, que também inclui dias em andamento. [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:4) [nao verificado]

Os **4 REDs** falharam no HEAD por asserção e passaram na cura. Caíram os **7 mutantes locais** que retiravam a FT da tela/PDF ou do calendário, descartavam o gravado quando o online devolvia `None`, restauravam a derivação própria no PDF ou no calendário, ou faziam o carimbo do TXT voltar ao valor online no classificador ou na view. [Resultados por mutante](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:19)

**Passaram 50 de 52 testes locais.** Os dois testes HTML da c5 pararam no import de `django.template`. A suíte integral e a certificação ficam com Code e opus. Produção e custo do calendário na frota **[nao verificado]**. [Pendências](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:29) [nao verificado]

## 04/12 09:18 · sessao 05d55aafdfe2 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir os REDs e registrar a c6 | onde: bin/tests/test_suite_impacto.py:183

A volta agora inclui contratos que citam o caminho do Python tocado. O mesmo gerador da cobertura registra esses vínculos no mapa v2. Leitores cujo alcance o texto não resolve entram conservadoramente para qualquer Python tocado, o que pode ampliar o recorte. Conferi os vínculos do PDF, do B5-j e da S5b. [bin/suite_impacto_mapa.py:56](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:56) · [bin/suite_impacto.py:230](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:230) [nao verificado]

- **RED de contratos AST.** Na base `3d8f885e4`, o seletor omitiu o leitor nos três casos, por caminho literal, varredura e `inspect.getsource`. O mutante que remove a inclusão dos vínculos de fonte reproduziu as três omissões. [bin/tests/test_suite_impacto.py:217](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:217) · [bin/suite_impacto.py:230](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:230)
- **RED de memoização.** Um arquivo com `functools.lru_cache` ou `functools.cache` declarado em qualquer das versões passa a exigir `INTEIRA`. Na base e no mutante que apaga essa guarda, o teste voltou a receber um recorte. [bin/tests/test_suite_impacto.py:221](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:221) · [bin/suite_impacto.py:228](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:228) [nao verificado]

Passaram 25 testes locais do seletor e da porta direta. A suíte inteira e a certificação seguem com Code e opus. [bin/tests/test_suite_impacto.py:183](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:183) · [bin/tests/test_suite_impacto.py:389](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:389) [nao verificado]

**Commit pendente.** O diff ficou na cópia de trabalho. A regra da volta veda `git commit` e a sandbox protege os metadados do Git. [nao verificado]

Corpo preparado para o registro da c6:

```text
A c6 cobre a seleção por impacto introduzida na c4 b0062d69c.
LEI-AKITA: origem=bin/suite_impacto_mapa.py:56, testemunha=app/relatorios/tests/test_pdf_nao_calcula.py:138, RED=bin/tests/test_suite_impacto.py:183, quem-mais-le=bin/vizinhos_da_volta.py:33 e bin/volta_intermediaria.sh:42, juizes novos=0, padrao=fitness function
```

## 04/12 09:13 · sessao 9a9969c0cb3e · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: registrar o commit com a linha LEI-AKITA | onde: bin/placar_grade.py:93

- **Cura.** O leitor comum do PLACAR e da ESPINHA-E encerra com `rc 75` ao encontrar um separador inválido em tabela de obras. O diagnóstico aponta arquivo e linha, e a rodada fica retida. [bin/placar_grade.py:93](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:93) [bin/gerar_inventario.py:337](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:337)
- **RED e mutante.** Na base `e10fbd962`, o novo selo falhou porque grade, foto e PLACAR aceitaram a segunda tabela com `rc 0`. Com a cura, os três devolveram `rc 75` e preservaram as saídas. O mutante removeu apenas o bloco de recusa em `bin/placar_grade.py:93` e reproduziu a aceitação parcial nas três entradas. [bin/tests/test_inventario_gerador.sh:494](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:494)
- **Execução local.** Os selos do inventário e do PLACAR passaram, incluindo as quatro combinações da tabela auxiliar. A grade da cópia conferiu 469 obras e zero não lidas. Certificação pelo Code e pelo Opus [nao verificado]. [bin/tests/test_inventario_gerador.sh:471](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_placar_grade.sh:208](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_placar_grade.sh:208)

O commit ficou pendente pela proibição de `git commit` no brief e pela restrição de escrita no diretório Git. A linha usa `fonte unica` do glossário. [app/docs/GLOSSARIO.md:11](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/GLOSSARIO.md:11) [nao verificado]

`LEI-AKITA: origem=bin/placar_grade.py:93, testemunha=bin/tests/test_inventario_gerador.sh:498, RED=bin/tests/test_inventario_gerador.sh:524, quem-mais-le=bin/gerar_inventario.py:337 / bin/relato.sh:112, juizes novos=0, padrao=fonte unica`

## 04/12 09:10 · sessao 484557234736 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: achado 1 | proximo: levar ao opus a divergência da c21 em 21.600 s | onde: app/docs/CORTES.md:657

**DECIDIDO PELA LEI RAMO2-LEI-A-0303-0755: `< 6 h` para a herança entre pares no feriado.** Com 21.600 s, o vão por si só não transfere o segundo par para o feriado anterior. O aval de 04/12 às 08:30 reafirma o limite exclusivo. Na sonda da c21, a atribuição do dia permaneceu igual à do pai, mas a guarda converteu os 300 min pendentes em 300 min de HE100 feriado. (`app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3474`, `logs/RAMO2-HERANCA-VAO/prever_c21/r.md:9`)

### 1. Lei, cortes e avais

| Data | Texto literal e alcance |
|---|---|
| 25/11, 01:1x | **NOTURNO-A-DUAS-RESPOSTAS (2)** registra “heranca 0-6h e derivador paralelo pre-existente”. Descreve o comportamento encontrado e manda ler o juiz do turno. A expressão deixa a igualdade em aberto. `app/docs/PROMPTS.md:2928` |
| 27/11, 08:1x e 16:10 | **LEIS-MADRUGADA-2711-0825 (1)** manda corrigir “o motor sobrescrevendo o dia do juiz”. **RAMO2-HERANCA-VAO-2711-1610** libera o motor “para a heranca do vao de 6 h”. Os avais tratam da autoridade do dia e do escopo da obra. A igualdade fica sem operador explícito. `logs/AVAIS-1515/LEIS-MADRUGADA-2711-0825.txt:2`, `logs/AVAIS-1515/RAMO2-HERANCA-VAO-2711-1610.txt:1` |
| 27/11, 23:45 | **FERIADO-L097-HERANCA-D1 v2** diz “o par do dia D+1 que e FERIADO e que o vao de 6 h herda para o turno de D paga como feriado trabalhado”. Substitui o aval das 23:44 e determina o pagamento de um par já herdado. A expressão “vao de 6 h” é a candidata anterior mais próxima, mas deixa a condição de herança sem comparação explícita. `app/docs/PROMPTS.md:3186`, `app/docs/PROMPTS.md:3187`, `app/docs/RELATO.md:16949` |
| 03/12, 07:55 | **RAMO2-LEI-A-0303-0755** diz “intervalo menor que 6 h entre pares = mesma jornada”. Substitui expressamente o item (1) de **RESPOSTAS-0303-0640**. O exemplo de 240 + 300 min tem vão de **4 h**, das 02:00 às 06:00. `app/docs/CORTES.md:657` (`:656` na c21), `app/docs/CORTES.json:2475`, `logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1`, `logs/RAMO2-HERANCA-VAO/portoes22/r.md:5` |
| 04/12, 05:45 e 08:30 | **CINCO-0412-0545 (1)** reafirma “vao < 6 h no feriado = mesma jornada no dia do inicio”. **RAMO2-1621-0412-0830**, o aval mais novo sobre o ponto, estende o escopo à guarda e repete “vao < 6 h no feriado = mesma jornada”. `logs/AVAIS-0303/cinco_0412_0545.txt:1`, `app/docs/PROMPTS.md:3462`, `app/docs/PROMPTS.md:3474` |

A **L-085** atribui ao dia de início a jornada já reconhecida. A **L-097** emendada manda pagar o feriado trabalhado pelo ciclo. O **PAR-PELO-TURNO-V2** substitui os dois cortes anteriores de 23/11 e trata de ancoragem, teto cadastral e separação com vão de 11 h ou mais. Essas regras deixam a igualdade em 6 h para o corte específico do feriado. A lápide da L-084 trata de pontualidade, e o glossário identifica quem responde pela decisão. (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:640`, `app/docs/CORTES.md:641`, `app/docs/CORTES.md:644`, `app/docs/LAPIDES.md:183`, `app/docs/GLOSSARIO.md:11`)

### 2. Origem do `<= 6` e juiz de turno

- **MotorBase.** Ronald introduziu `0 <= _gap_h <= 6` em `14295177c`, em 29/07/2026 às 16:28, com a mensagem `regua semanal_44 ponta-a-ponta + fix FT por dia-jornada`. O commit cita a correção da cauda de sábado que caía como folga trabalhada no domingo. Aval específico de julho para a igualdade: **[nao verificado]**. O aval posterior **O93**, de 27/09, exige saída real do par anterior e registra a regra de julho como “periodo que comeca ate 6 h DEPOIS DA SAIDA do anterior herda o dia dele”. (`14295177c:app/ponto/motor_calculo_v2.py:375`, `14295177c:app/ponto/motor_calculo_v2.py:387`, `app/ponto/motor_calculo_v2.py:2610`, `app/docs/RELATO-ARQUIVO.md:6269`)
- **MotorTurnoPartido.** `git log -S '<= 6'` também encontra `789c2948e`, de 02/06/2026, cuja regra era `0 < gap_min <= 360`. O aval de 13/09, sob condição de DIFF zero, autorizou a troca pelo `data_turno` no commit `1296cfd43`, de 14/09. O comentário em `:3120` descreve a regra própria que saiu desse leitor. (`789c2948e:app/ponto/motor_calculo_v2.py:667`, `app/docs/TICKETS.md:1204`, `app/ponto/motor_calculo_v2.py:3120`)
- **Juiz de turno.** As buscas `-S '<= 6'` e `-S '_gap_h'` vieram vazias em `turnos.py`. `_data_do_turno` usa a data local e, quando cabe atribuir à véspera, usa os marcos e o envelope dela. O `<=` desse envelope compara a saída com um instante. Para pausa inferida por duração, o teto padrão é de **3 h** inclusivas. O juiz decide sem um limiar de vão de 6 h. (`app/ponto/turnos.py:229`, `app/ponto/turnos.py:285`, `app/ponto/turnos.py:301`, `app/ponto/turnos.py:382`, `app/ponto/turnos.py:413`, `app/ponto/turnos.py:1295`)

### 3. O que os testes afirmam [nao verificado]

- **`:346`** espera que o segundo par fique em **20/11 a 21.600 s** sem troca de vínculo, embora o juiz da fixture dê **21/11**. Com a troca de vínculo da fixture, o teste espera dois dias distintos. (`ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:343`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:350`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:364`)
- **`:827`** espera **20/11 a 21.600 s** e **21/11 a 21.601 s** quando se remove a saída de um dos pares no juízo. Os dois métodos testam o **dia atribuído** e não citam lei no corpo. O cabeçalho do arquivo cita a **L-085** para a virada de vínculo. O teste de pagamento com janela ativa cita a RAMO2-LEI-A e cobre **5 h e 7 h**. (`ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:827`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:1`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:103`, `logs/RAMO2-HERANCA-VAO/prever_c21/r.md:9`)

_10201 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
