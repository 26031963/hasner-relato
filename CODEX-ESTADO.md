# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 19:59** · publicado em **18/12/2026 19:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 19:59 · sessao bc63db3e9343 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir ordem dos ids e completar contrato | onde: x_3_brief.md:21

**A. Conferência**

- LEI-AKITA 6 aplicada corretamente. O servidor admite duas suítes de peso 8 simultaneamente. A rota também presume duas vagas. CLAUDE.md:24-25, x_5_roda.sh:24-33, bin/suite.sh:514-546.
- O teto de 8 e a certificação permanecem preservados. app/docs/PROMPTS.md:2835, bin/suite.sh:201-204.
- Confirmados os cinco pontos que simulam o ping antigo e a classificação dos dois selos fechados. x_2_texto_da_sessao.md:7, bin/codex_pergunta.sh:293-303.
- Confirmada a varredura integral de `runs`. O custo de dois processos por entrada terminada ou rodando e um por entrada na fila foi corrigido em x_2_texto_da_sessao.md:9. x_4_servidor.sh:35-40.
- Núcleos, carga, fila de CPU, memória, swap, tempos, comportamento observado do NOC, 5.566 entradas, 1,7 GB e igualdade dos arquivos de 2.632 e 3.461 bytes [nao verificado]. Não alteram a decisão sobre o defeito demonstrado pelo código.

**B. Escopo**

A retenção está autorizada pelo segundo aval. A entrega separada dos painéis preserva o escopo, permanecendo obrigatória. x_7_os_dois_avais.txt:1-2, x_2_texto_da_sessao.md:2-3.

Há uma contradição técnica restante. O ID `MMDDHHMMSS_sha8` deixa de ser crescente na virada do ano. A FIFO precisa de uma ordem persistente independente do ID público. x_3_brief.md:21,29, x_4_servidor.sh:24.

**C. Lei**

- A segunda volta dos selos fechados segue corretamente a cláusula pétrea. CLAUDE.md:293-307.
- Falta explicitar o registro de cada cancelamento também no RELATO, exigido pelo contrato anterior. app/docs/RELATO-ARQUIVO.md:45752, .claude/skills/paradas-e-avais/SKILL.md:52-53, x_3_brief.md:31.
- O contrato apresentado omite a falha por Docker sem resposta, embora o brief a discipline. Completar o registro antes da construção. app/docs/RELATO.md:10448 (anexo x_8), app/docs/PISTA.md:174-180, x_3_brief.md:30.

**D. Pronto verificável**

RED e mutantes de admissão concorrente, FIFO, morte, retenção, rota e cancelamento; acrescentar caso de virada do ano. Verificar os hashes dos dois scripts em ambas as pistas, timeout individual dos painéis e medições por pista durante duas horas antes e depois. x_3_brief.md:20-31, x_1_aval.txt:1.

Resultados desses testes e medições [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 19:59 · sessao b18a478f33ac · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar a trilha do cancela no RELATO | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência**

- Confirmados o default 8, as duas vagas fixas, a varredura integral de `runs` e a divisão por 2. `x_4_servidor.sh:15,34-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- O custo é de dois processos por job terminado ou em voo e um por job na fila. x_2 corrige a contagem ainda presente em `x_3_brief.md:24`.
- Conferidos os cinco simuladores de ping antigo e a classificação dos dois selos fechados. `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:15,59,477`, `bin/tests/test_acorda.sh:60,386`, `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`.
- A referência RELATO:3 foi atualizada para RELATO:5 no dado vivo. `x_8_contrato_e_corte.txt:3-7`.
- Os tamanhos 2632/3461 bytes, o diff entre pistas, 5566 entradas, 1,7 GB e todas as medições operacionais ficam **[nao verificado]**. Isso não altera a decisão de construir, pois a varredura está demonstrada em `x_4_servidor.sh:34-40`.

**B. Escopo**

A retenção está autorizada pela condição cumprida. A divisão da entrega entre construtor, sessão e segunda volta pétrea preserva os dois avais. A FIFO estrita concretiza a intenção da fila atual, corrigindo a corrida existente. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:2-7`, `x_5_roda.sh:10-35`.

**C. Lei**

Resta uma omissão. O contrato do cancela exige também uma linha no RELATO. A decisão 12 prevê `cancela.log`, mas omite esse registro obrigatório da sessão. x_2:13 afirma cobertura integral sem contemplá-lo. `app/docs/RELATO-ARQUIVO.md:45752`, `.claude/skills/paradas-e-avais/SKILL.md:52-53`, `x_3_brief.md:31`.

O rito pétreo e o padrão de instrumento conferem. `CLAUDE.md:293-307`, `app/docs/LEIS.md:146`.

**D. Pronto verificável**

- RED, verde e mutantes de admissão, concorrência, FIFO, retenção, rota e cancelamento. `x_3_brief.md:19-57`. [nao verificado]
- Conferência do SHA256 instalado nas duas pistas, teste dos painéis com timeout individual, selos fechados e suíte inteira verde. `x_7_os_dois_avais.txt:1`, `CLAUDE.md:171-174,301-305`. [nao verificado]
- Medição por pista durante duas horas antes e duas depois, registrada no RELATO. Resultado **[nao verificado]**. `app/docs/RELATO.md:10448` (x_8).

perguntas de lei: 0

## 18/12 19:55 · sessao e9b3ac611488 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o contrato do cancela no brief | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência factual**

- Confirmado: `estado` percorre todo `runs`, com dois processos por entrada terminada ou em voo e um por entrada na fila. A condição do aval para incluir retenção está satisfeita. `x_4_servidor.sh:34-40`.
- Confirmados o parallel padrão 8, as duas vagas fixas e a divisão por 2 na estimativa. `x_4_servidor.sh:15-26`, `x_5_roda.sh:23-34`, `bin/suite.sh:514-547`.
- Os cinco simuladores do ping antigo e a classificação dos selos conferem com a correção de x_2. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/codex_pergunta.sh:293-303`.
- Os registros vivos constam de x_8, conforme explica `x_2_texto_da_sessao.md:12`. A referência original ao RELATO:3 é [nao verificado].
- Cópia dos quatro scripts, igualdade por diff, 2632/3461 bytes, 5566 entradas, 1,7 GB, dez núcleos, carga 30, fila 29–32, 0% ocioso, memória 5,9 GB, swap, duas suítes simultâneas, 32/13 s e falha do NOC são [nao verificado]. Isso não impede a decisão de corrigir a admissão e a varredura demonstradas pelo código.

**B. Escopo**

A divisão em duas voltas, o painel entregue pela sessão, a retenção de 200 terminados e a FIFO estrita cabem no aval. O teto 8 permanece. A FIFO proposta é mais rigorosa que a implementação atual, que compara IDs e pula pedidos ainda sem PID. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:10-21`, `app/docs/PROMPTS.md:2835`.

**C. Divergência restante**

A decisão 12 corrige o rc e a limpeza dos bancos, mas especifica log com hora e ID, omitindo **quem**. O caso de cancelamento em voo exige apenas desaparecer como rodando. O contrato exige desaparecer inteiramente de `estado`, devolver rc 130 com indicação de cancelamento e registrar a medida antes/depois e quem/quando/id. `x_3_brief.md:31,41`, `app/docs/RELATO-ARQUIVO.md:45752`.

O restante do rito pétreo e o contrato de desligamento conferem. `CLAUDE.md:293-307`, `app/docs/PISTA.md:174-180`, `x_8_contrato_e_corte.txt:4`.

**D. Pronto**

Verificável pelos REDs e mutantes previstos, incluindo concorrência, morte do dono, retenção, rota e cancelamento com o contrato completo. Na instalação, conferir a versão nas duas pistas, testar os painéis com timeout individual e registrar as quatro medidas por pista durante duas horas antes e depois. Execução e resultados [nao verificado]. `x_3_brief.md:34-49`, `x_7_os_dois_avais.txt:1`, `CLAUDE.md:22-30`.

perguntas de lei: 0

## 18/12 19:55 · sessao 55176850cb2b · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o contrato de cancela no brief | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência**

- Confirmados o teto 8, as duas vagas, a divisão por 2 e o default remoto 8. `bin/suite.sh:191-204,514-547,665`; `x_4_servidor.sh:16-24`; `x_5_roda.sh:25-35`.
- Confirmadas as cinco simulações do ping antigo e a classificação dos quatro selos. A correção em x_2 procede. `bin/codex_pergunta.sh:293-303`; `bin/tests/test_suite_pista_c16.sh:89,365`; `bin/tests/test_suite_pouso_na_pista.sh:133`; `bin/tests/test_suite_rota_pista.sh:59,477`; `bin/tests/test_acorda.sh:386`.
- O estado percorre todo o histórico. A correção do custo por entrada em x_2:9 procede. `x_4_servidor.sh:35-40`.
- Horário, carga, núcleos, memória, trabalhadores simultâneos, latências, timeout do NOC, 5.566 entradas, 1,7 GB e igualdade das instalações [nao verificado]. Isso limita a comprovação quantitativa, sem invalidar o defeito identificado no código.

**B. Escopo**

- Admissão por peso, FIFO, retenção e versionamento cabem nos dois avais. A entrega separada dos painéis mantém o item 2 devido até sua instalação. `x_7_os_dois_avais.txt:1-2`; `x_2_texto_da_sessao.md:2-4`.
- A FIFO estrita exige prova adicional de ordem de chegada real. Hoje a ordem é pelo ID e pode ignorar pasta ainda sem PID. `x_5_roda.sh:11-23`.
- Paralelismo e prazos atuais dos painéis [nao verificado] diretamente, pois constam apenas do censo fornecido.

**C. Lei**

- LEI-AKITA 6 e cláusula pétrea conferem, inclusive a segunda volta após o pouso da dependência. `CLAUDE.md:24-25,293-307`; `app/docs/CORTES.md:709-710`.
- **Divergência restante:** o contrato de cancela exige que o ID desapareça do estado, resposta `cancelado` com rc 130 e trilha com quem/quando/id. O brief exige apenas hora/id no log e, para job em voo, que deixe de aparecer como rodando. Falta incorporar o contrato inteiro. `app/docs/RELATO-ARQUIVO.md:45752`; `x_3_brief.md:31,41`; `CLAUDE.md:26-28`.

**D. Pronto**

Verificável por REDs, mutantes, concorrência, cancelamento completo, certificação em parallel 8, conferência da versão dos dois scripts em ambas as pistas e teste de timeout isolado dos painéis. Medir as quatro grandezas por pista, durante 2 h antes e 2 h depois, registrando no RELATO. `x_3_brief.md:49`; `app/docs/PROMPTS.md:2835`; `x_1_aval.txt:1`. Resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:51 · sessao b7d4d46f264a · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: harmonizar os casos de admissao e o contrato de cancelamento | onde: x_3_brief.md:42

**A. Conferência factual**

- Conferem a LEI-AKITA 6, o teto de parallel 8, o padrão remoto 8 e as duas vagas atuais. `CLAUDE.md:24-25`, `bin/suite.sh:201-204`, `x_4_servidor.sh:15-23`, `x_5_roda.sh:25-30`.
- Conferem a varredura integral de `runs` e a divisão por dois na estimativa. x_2 corrige precisamente o custo por entrada do estado. `x_4_servidor.sh:35-40`, `bin/suite.sh:543-547`, `x_2_texto_da_sessao.md:9`.
- Conferem os cinco pontos de simulação do ping e a classificação dos selos fechados. A correção de x_2 procede. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/codex_pergunta.sh:293-303`.
- Carga 30, 10 núcleos, fila 29–32, 0% ocioso, 5,9 GB disponíveis, swap, execução simultânea, tempos 32/13 s, falso zero, timeout, 5566 entradas, 1,7 GB e identidade dos arquivos de 2632/3461 bytes [nao verificado]. A decisão técnica permanece fundamentada pelos limites fixos demonstrados no código. `bin/suite.sh:514-547`.

**B. Escopo**

A divisão da entrega, a retenção de 200 terminados, a versão dos dois scripts e a FIFO cabem nos dois avais. O item dos painéis continua devido até a instalação. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:2-4`.

**Duas divergências restantes**

1. O caso de pasta antiga com dono morto exige peso zero incondicionalmente, contrariando a reserva enquanto o container estiver vivo. A correção de x_2 chegou à decisão 3, mas falta harmonizar esse caso. `x_3_brief.md:22,42`.
2. O contrato escrito de cancelamento exige rc 2 para ID inexistente, retirada do estado e limpeza do banco de teste. O servidor fornecido diverge e o brief cobre apenas parte desse contrato. `app/docs/RELATO-ARQUIVO.md:45752`, `x_4_servidor.sh:35-40,47-54`, `x_3_brief.md:40`.

**C. Leis**

A segunda volta pelo Codex, condicionada ao pouso da PETREA, está correta. A prioridade do bug fundamenta a intervenção. `CLAUDE.md:24-25,293-305`. [nao verificado]

O registro do aval em CORTES e do contrato no RELATO, afirmados por x_2, está ausente na cópia examinada [nao verificado]. O contrato é exigido antes da construção. `app/docs/PISTA.md:174-179`.

**D. Pronto**

Verificável mediante RED, mutantes e selos verdes nas duas voltas, incluindo concorrência, cancelamento, retenção, rota e desligamento do container. Conferir os digests nas duas instalações, simular timeout independente nos painéis e registrar as quatro medidas por pista durante duas horas antes e depois. `x_3_brief.md:33-47`, `x_1_aval.txt:1`, `CLAUDE.md:22-23,171-173`.

Resultados dos testes, instalação e medições completas [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 19:50 · sessao 21d40580f653 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o contrato do instrumento e a reversao | onde: app/docs/PISTA.md:174

**A. Conferência**

- Confirmado o defeito: duas vagas fixas, espera dividida por 2, parallel remoto padrão 8 e varredura integral de `runs`. O custo de dois processos por job iniciado ou terminado e um por job na fila foi corretamente retificado em x_2. `bin/suite.sh:514-547,665`, `x_4_servidor.sh:15-40`, `x_5_roda.sh:10-34`.
- Os cinco simuladores de ping e o mutante conferem. A classificação dos dois selos fechados também. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:44,59,477`, `bin/tests/test_acorda.sh:60,386`, `bin/codex_pergunta.sh:293-303`.
- Cópias idênticas, 2632/3461 bytes, 5566 entradas, 1,7 GB, núcleos, carga e tempos medidos [nao verificado]. Isso não muda a decisão de incluir a retenção, cuja condição está provada pelo código. `x_4_servidor.sh:34-40`.

**B. Escopo**

A divisão em duas voltas, a entrega separada dos painéis, a FIFO e a retenção de 200 terminados cabem nos avais. FIFO é decisão técnica compatível com a ordem existente. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:11-22`, `CLAUDE.md:199-203,293-305`.

**C. Divergências restantes**

- O PAREI citado em RELATO:3 diverge da cópia, que contém aviso de disco. O corte está indexado em `app/docs/LEIS.md:557`, mas seu registro em CORTES e o contrato no RELATO estão [nao verificado]. O contrato é requisito anterior à construção. `app/docs/RELATO.md:3`, `app/docs/PISTA.md:174-180`.
- A decisão 11 informa como reverter, porém falta quem desliga. Reinstalar somente os servidores antigos deixa as pistas inelegíveis perante o novo cliente. `x_3_brief.md:27,30`.
- A segunda volta deve cumprir o rito pétreo completo, inclusive aprovação final do diff. `CLAUDE.md:293-305`.

**D. Pronto verificável**

RED, verde e mutantes do selo de admissão, selos consumidores verdes, digest conferido nas duas pistas, teste dos painéis com timeout e as quatro medidas por pista durante 2 h antes e 2 h depois, registradas no RELATO. Resultados ainda [nao verificado]. `x_3_brief.md:33-48`, `x_7_os_dois_avais.txt:1`, `CLAUDE.md:22-23,171-174`. [nao verificado]

perguntas de lei: 0

## 18/12 19:50 · sessao 0070aae5d413 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite, RED e cinco mutantes | onde: app/templates/core/_drawer_generico.html:30

## Cura s15

Cada abertura recebe uma identidade própria. A resposta e o erro só produzem efeitos enquanto essa abertura for a vigente. Fechar a gaveta invalida a busca pendente. A promessa superada resolve com `undefined`. (`app/templates/core/_drawer_generico.html:12-48`, `:83-89`)

### RED esperado na BASE

| Teste novo | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_raiox_gaveta_descarta_abertura_superada` | N1 e N2: E sobrescreve F. N3: HTTP 500 sobrescreve F. (`app/folha/tests/test_fechamento_para_folha.py:567-603`) |
| `test_raiox_gaveta_fechar_supera_busca_e_abertura_unica_funciona` | N4: a resposta escreve após fechar. N5: controle positivo de conteúdo, ordem, promessa e erro vigente. (`app/folha/tests/test_fechamento_para_folha.py:605-652`) |

Relógio fixo em dezembro, empresas E e F, fragmentos da rota real e navegador pelo molde `_sonda_htmx`. (`app/folha/tests/test_fechamento_para_folha.py:17-31`, `:127-163`, `:567-574`)

Sintaxe Python e JavaScript conferida estaticamente. Suite, RED, morte dos mutantes, N6 e produção [nao verificado]. [nao verificado]

## Censo dos chamadores

| Chamador | Efeito da cura |
|---|---|
| Folha, Raio-X e Rescisão | Vigora o último clique. `app/templates/folha/index.html:16,37-38` |
| Retrato, Raio-X e ficha do colaborador | Vigora a última abertura. `app/templates/folha/_retrato_barra.html:74`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_raiox.html:70` |
| Retrato, editor | O script do editor é ativado quando sua abertura continua vigente. `app/templates/folha/_retrato_o_que_fazer.html:79-86` |
| Atendimento, Arquivados e busca | O fragmento vigente prevalece. `app/templates/chamados/meu_atendimento.html:45`, `app/templates/chamados/painel_gestao.html:435` |
| Atendimento, validação em lote | A última prévia solicitada prevalece. `app/templates/chamados/painel_gestao.html:17` |
| Atendimento, Raio-X e troca de empresa | Os eventos das linhas são instalados pelo `onload` vigente. `app/templates/chamados/painel_gestao.html:647-660`, `app/templates/chamados/partials/_raiox_lente.html:5` |
| Holerites, quadrinhos e publicação em lote | Prevalece o último fragmento solicitado. `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/lista_dp.html:12` |
| Ausências e férias | Prevalece a última ficha solicitada. `app/templates/ponto/ausencias.html:229`, `app/templates/ferias/lista.html:81` |
| Benefícios e diagnósticos | Prevalece o último painel solicitado. `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/pendencias_disputa.html:10` |
| Cadastro de colaboradores | O `then` já verifica a existência do corpo antes de restaurar o calendário. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/core/_drawer_generico.html:124-132` |
| Postos | O mapa é inicializado pelo callback da abertura vigente. `app/templates/colaboradores/postos.html:65-73` |

Os mapas possuem escrita direta no corpo, fora da autoridade de `abrirDrawer`. A concorrência com esses escritores permanece [nao verificado]. (`app/templates/chamados/fio_colaborador.html:317-318`, `app/templates/chamados/painel_gestao.html:611-612`, `app/static/js/geo-colab-map.js:38-44`)

As buscas internas de arquivados, a reinjeção de postos e o POST HTMX do lote também possuem caminhos próprios de escrita. (`app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`, `app/templates/colaboradores/postos.html:96`, `app/templates/holerite/_lote_drawer.html:19`)

## Smoke de clique

1. Casca administrativa: selecionar E, 11/2026, no Fechamento e acessar Folha pelo menu. Conferir empresa e competência. (`app/templates/base.html:345-356`)
2. Abrir Raio-X, atrasar E, fechar, selecionar F em 10/2026, reabrir e entregar F antes de E. Conferir título e fragmento de F. (`app/templates/folha/index.html:30-38`)
3. Repetir sem fechar e com HTTP 500 atrasado. Conferir que F permanece. (`app/templates/core/_drawer_generico.html:30-48`)
4. Casca aplicativo: acessar Meu Atendimento com `?app=1` e clicar Arquivados. (`app/core/context_processors.py:194-210`, `app/templates/chamados/meu_atendimento.html:45`)
5. Atrasar a resposta, fechar e entregá-la. Reabrir e conferir o fragmento da abertura vigente. (`app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:30-48,83-89`)

Smoke [nao verificado].

## Mutantes

Cada diff deve ser aplicado individualmente sobre a cura. Resultados de execução [nao verificado]. [nao verificado]

### nome: s15_atrasada_escreve

Permite a escrita atrasada. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:598`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,8 +27,8 @@
       return r.text();
     })
     .then(function(html){
+      corpo.innerHTML = html;
       if (abertura !== aberturaDrawerAtual) return;
-      corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
       // nao alcanca este caminho. Sem processar aqui, todo hx-post injetado no
```

### nome: s15_erro_atrasado_escreve

Permite que o HTTP 500 antigo sobrescreva F. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:598`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -43,7 +43,6 @@
       if (abertura === aberturaDrawerAtual) return corpo;
     })
     .catch(function(e){
-      if (abertura !== aberturaDrawerAtual) return;
       corpo.innerHTML = '<div style="padding:24px;color:#dc2626;font-size:12px;">'+e.message+'</div>';
     });
 };
```

### nome: s15_fechar_nao_supera

Retira a invalidação no fechamento. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:637`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -81,7 +81,6 @@
   if (f) { f.style.display = 'none'; document.getElementById('hx-lightbox-img').src = ''; }
 };
 window.fecharDrawer = function(){
-  aberturaDrawerAtual = null;
   var drawer = document.getElementById('drawer-geral');
   document.getElementById('drawer-geral-backdrop').style.display = 'none';
   drawer.style.transform = 'translateX(100%)';
```

### nome: s15_onload_da_superada

Executa o callback antigo sobre o corpo vigente. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:600`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,7 +27,10 @@
       return r.text();
     })
     .then(function(html){
-      if (abertura !== aberturaDrawerAtual) return;
+      if (abertura !== aberturaDrawerAtual) {
+        if(typeof onload==='function'){ try{ onload(corpo); }catch(e){ console.error(e); } }
+        return;
+      }
       corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
```

### nome: s15_promessa_entrega_corpo

Entrega o corpo vigente à promessa antiga. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:603`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,7 +27,7 @@
       return r.text();
     })
     .then(function(html){
-      if (abertura !== aberturaDrawerAtual) return;
+      if (abertura !== aberturaDrawerAtual) return corpo;
       corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
```



## 18/12 19:50 · sessao 884a061a4de9 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

**Achado.** A fixture criava a disputa sem chamado-container, fazendo o filtro de disponibilidade excluir a pergunta (`app/chamados/services/fio.py:149,433`).

Corrigi a montagem dos dois testes, preservando as asserções originais e o C19 (`app/folha/tests/test_dono_cadastral_do_dia.py:87-110,193,260`).

Entreguei o [r.md](./r.md) com a prova da origem, o mutante e os testes relacionados. A sintaxe e a aplicabilidade do mutante foram verificadas.

**Próximo passo:** certificação pelo Code. Execução dos RED, suite e mutante [nao verificado]. [nao verificado]

## 18/12 19:44 · sessao 7c5dee27a0e8 · ORFAS-VOLTOU · construtor · origem=Code

**Achado 1.** Acrescentei o [teste do reate histórico real](./chamados/tests/test_emissao_reata_orfa.py:310), preservando os testes existentes.

O mutante x_2 remove a releitura em `app/chamados/services/disputa_emissao.py:499-500`. A falha esperada é `materializada_apos_reate=False` na comparação com a pergunta materializada no banco.

O caminho completo e a justificativa do RED estão em [r.md](./r.md:1).

Sintaxe conferida por AST. Controle e RED pendentes de certificação pelo Code [nao verificado].

## 18/12 19:44 · sessao e5de2180c68a · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os 13 casos | onde: app/r.md:1

Entrega em [r.md](/home/ronald/wt-codex-previsto-zerado-sem-guarda-192330/app/r.md).

As 13 falhas têm causas na montagem dos casos ou em referências a funções antigas. As correções ficaram exclusivamente nos dois arquivos de testes. O relatório contém o censo e a justificativa individual. [nao verificado]

- **18 testes sem banco passaram.** `app/r.md:80`
- Dois mutantes preparados, omitindo a `saida` do aviso e da trilha separadamente. Ambos passaram por `git apply --check`. `app/r.md:42`, `:61`
- PostgreSQL, execução dos mutantes e certificação pelo Code [nao verificado].

## 18/12 19:43 · sessao a52eed4773e4 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief e o rito dos selos fechados | onde: CLAUDE.md:297-305

**A. Conferência**

- A condição do aval complementar procede. `estado` percorre todo o `runs` e exibe os últimos oito terminados. `x_4_servidor.sh:34-40`.
- O brief exagera o custo da fila. Entradas enfileiradas não executam `cat`, e a busca da vez pode terminar antecipadamente. `x_4_servidor.sh:37-38`, `x_5_roda.sh:13-22`.
- Conferem o limite individual de oito, as duas vagas atuais e a estimativa dividida por dois. `x_4_servidor.sh:15-23`, `x_5_roda.sh:25-35`, `bin/suite.sh:201-204,514-547`.
- Quatro cópias, tamanhos de 2632/3461 bytes, identidade por diff, ausência de credenciais, 5566 entradas, 1,7 GB e todas as medições das pistas são [nao verificado]. Isso não altera a decisão técnica.
- `RELATO:3` contém aviso de disco na cópia disponível. O registro das 19:07 está [nao verificado].

**B. Escopo**

- A divisão das entregas em x_2 respeita os dois avais. O item dos painéis continua obrigatório para fechar a obra. `x_2_texto_da_sessao.md:2-5`, `x_7_os_dois_avais.txt:1-2`.
- FIFO estrita, retenção de 200 terminados e reserva atômica cabem como decisões técnicas. A fila atual já expressa intenção de ordem de chegada, embora tenha brechas. `x_5_roda.sh:10-23`, `.claude/skills/paradas-e-avais/SKILL.md:40-47`.
- A estimativa deve considerar peso oito quando o cliente omite `--parallel`. O default local é quatro. `bin/suite.sh:191,665`, `x_4_servidor.sh:15`.

**C. Lei viva**

- **Bloqueio:** x_3 manda o opus aplicar a alteração do selo fechado. A cláusula vigente atribui essa construção ao Codex após o pouso do wrapper e disjuntor. `CLAUDE.md:297-305`, `bin/codex_pergunta.sh:293-303`.
- O censo perdeu outros selos que simulam o ping antigo, inclusive outro fechado. `bin/tests/test_suite_pista_c16.sh:89`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_acorda.sh:60,386`.
- O corte consta em `app/docs/LEIS.md:557`. Seu registro correspondente no CORTES está [nao verificado].

**D. Pronto**

- Selo adversarial deve provar capacidade, FIFO, cancelamento, morte do executor, arquivo histórico e compatibilidade da rota. Deve cobrir também dois pedidos do mesmo SHA no mesmo segundo, pois atualmente compartilham o ID. `x_3_brief.md:29-39`, `x_4_servidor.sh:24-26`.
- Conferir a versão instalada nas duas pistas, testar timeout independente dos painéis e registrar as quatro medidas por pista, duas horas antes e duas depois. `x_7_os_dois_avais.txt:1`, `x_3_brief.md:23-26`. Resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:43 · sessao 82bf65446916 · O317 · leitura · origem=Code

RESUMO: achado | proximo: medir o impacto causal na sombra pelas portas reais | onde: app/ponto/services/fechamento.py:2261

## 1. ALCANCE

**O risco apontado em x_1 é procedente pela leitura do código.** Uma alteração financeira da CCT pode confirmar entre a leitura dos insumos pela REGEN e a conferência do callback, mantendo iguais os dois insumos conferidos. `app/core/views_config.py:300-324`, `app/ponto/services/fechamento.py:636-645,963-993,2261-2264`.

A ocorrência em produção, sua frequência e o impacto financeiro resultante estão [nao verificado].

### 1.1. Caminho da supressão

1. `materializar_passivo_validado` chama `reparar`, que abre um atomic por par colaborador/competência. `app/chamados/management/commands/materializar_passivo_validado.py:104-114`, `app/chamados/services/passivo_validado.py:431-449`.
2. Para competência exportada, `_trabalhar_o_par` instala o mapa compartilhado de lavras nas instâncias dos colaboradores, planta as batidas e chama `regenerar_em_exportada`. `app/chamados/services/passivo_validado.py:534-550`.
3. A batida criada agenda o mensal em `on_commit`, levando a referência desse mapa. `app/ponto/registro_batida.py:222-229,255-277`, `app/ponto/services/fechamento.py:2282-2287`.
4. A REGEN recalcula o mensal e retrata a diária. Publica a chave somente quando houve lavra completa e os três campos da grade estão preenchidos. `app/ponto/portas/regen_exportada.py:284-306`.
5. Após o commit, o callback adquire Empresa e Colaborador, relê o cadastro, deriva a competência e confere a lavra. Se conferir, pula o recálculo. `app/ponto/services/fechamento.py:2242-2267,2314-2334`.

A chave contém exatamente estes fatos:

| Componente | Conteúdo | Fonte |
|---|---|---|
| Identidade | Empresa, colaborador, mês, ano | `app/ponto/services/fechamento.py:1566` |
| Janela | Datas inicial e final | `app/ponto/services/fechamento.py:640-642,1567` |
| Feriados | Lista ordenada de data, abrangência, UF e município, incluindo um dia de margem em cada ponta | `app/ponto/services/fechamento.py:627-645`, `app/ponto/janelas.py:9` |

A mesma REGEN baixa os pedidos duráveis que nasceram no seu próprio atomic e correspondem à chave lavrada. Pedidos independentes permanecem sujeitos ao consumidor financeiro. `app/ponto/portas/celula.py:1525-1545`, `app/chamados/reconciliador.py:1644-1659`.

### 1.2. Fronteira das travas

Há duas oportunidades distintas de interposição.

- **A — Durante o atomic da REGEN.** O plantio trava Colaborador, Disputa, Chamado e Pergunta. A trava do colaborador é `FOR NO KEY UPDATE`. A REGEN das células adquire também Empresa quando há cobrança viva no recorte. `app/chamados/services/materializacao.py:2367-2376`, `app/chamados/models.py:3239-3306`, `app/ponto/portas/celula.py:267-282`.
- **B — Depois do commit e antes da conferência.** As travas do ato já foram liberadas e o callback precisa adquiri-las novamente. Uma transação concorrente pode vencer essa aquisição. `app/chamados/models.py:3249`, `app/ponto/services/fechamento.py:2282-2287,2314-2334`.

A aquisição de Empresa durante a REGEN depende do caminho percorrido. O mensal possui aquisição explícita dessa trava no ramo da competência guardada. O callback serializado sempre adquire Empresa e Colaborador. `app/ponto/portas/celula.py:267-282`, `app/ponto/services/fechamento.py:1106-1138,2314-2334`.

### 1.3. Censo dos fatos e escritores

| Fato financeiro | Escritor e porta de produção | Possibilidade de interposição |
|---|---|---|
| CCT, cláusulas e vigência | Administração, `form_sindicato`, grava `Sindicato` e trilha. `app/core/views_config.py:260-347` | A e B. A escrita ocorre em linha própria, sem aquisição das travas do plantio. |
| Aplicação de CCT por empresa/praça | Administração, `form_aplicacao` → serviço de cadastro, ativação e desativação. `app/core/views_config.py:390-433`, `app/core/services/aplicacao_convencao.py:100-159` | A e B. O atomic trava a aplicação, permitindo concorrência com a lavra do colaborador. |
| Regime CLT/CCT e corte | Administração, `form_empresa` → `atualizar_empresa`. `app/colaboradores/views.py:540-579`, `app/colaboradores/services/estrutura.py:18-22` | A quando Empresa estiver livre. B mesmo quando a REGEN a tiver travado. O corte está coberto pela chave. O regime pode passar. |
| Janela de HE da empresa | Django admin e comando `aplicar_janela_he_total`. `app/colaboradores/admin.py:7-20`, `app/ponto/management/commands/aplicar_janela_he_total.py:115-146` | A condicional à trava da Empresa e B. |
| Template de escala | Wizard → `cadastro_tipo`, com propagação de células. Admin de escala usa a porta de futuras. `app/escala/views_wizard.py:108`, `app/escala/services/cadastro_tipo.py:309-383`, `app/escala/admin.py:27-28` | A depende das células e cobranças alcançadas. B possível. |
| Vínculo, vigência, tipo, posto e trabalho em feriado | Tela de vínculo → `executar_vinculo` e portas de alteração do vínculo. `app/colaboradores/views.py:428-478`, `app/colaboradores/services/vinculo.py:198-204,355-374,896-952` | A pode ocorrer nas escritas de vínculo sem trava comum, condicionado à propagação. B possível. |
| Cadastro do colaborador, admissão, desligamento e isenção | Tela de cadastro e isenção → serviços de `colaborador`. `app/colaboradores/views.py:183-184,1431-1463`, `app/colaboradores/services/colaborador.py:72-91,126-161` | B pelas portas que travam Colaborador. Mudança de empresa também altera a identidade da chave. |
| Praça e município do posto | `form_posto` → `atualizar_posto`, em atomic. `app/colaboradores/views.py:899-929`, `app/colaboradores/services/estrutura.py:53-79` | A possível quando a propagação não exige trava comum. B possível. |
| Ausência individual, inclusive abono e crédito parcial | Portas de lançamento, edição, aprovação e cancelamento. `app/ponto/views.py:2566-2616,2836-2841,2909-3016` | B. O serviço comum trava Empresa, Colaborador e a linha da ausência. `app/ponto/services/ausencia.py:75-102,437-448`. |
| Férias espelhadas em ausência | Agendamento, cancelamento e remarcação. `app/ferias/services.py:273-318,636-675`, `app/ponto/services/ausencia.py:1524-1591` | B possível. O espelho de férias tem exceção na aquisição das travas dos donos. A depende das travas tomadas pelas etapas seguintes. |
| Justificativa aprovada | DP individual e lote, `aprovar_justificativa_dp`. `app/ponto/views.py:1870-1915,1999-2004`, `app/ponto/services/justificativa.py:117-174,232-245` | B, pois adquire a trava do colaborador. |
| Catálogo de ausência, efeito, parcialidade e duração | `salvar_tipo_ausencia` → `gravar_tipo_ausencia`. `app/ponto/views_tipos_ausencia.py:57-98`, `app/ponto/services/ausencia.py:1946-1960` | A e B. Grava cadastro global em linha própria. |
| Decisão de HE | Gestão de HE → `decidir_he` e revogação. `app/ponto/views.py:506-527`, `app/ponto/portas/he.py:151-250,460-550` | B, pois a porta trava o colaborador. |
| Folga e edição de célula | Plano de Folgas e portas da célula. `app/escala/views_plano_folgas.py:115-175,181-252`, `app/ponto/portas/celula.py:726-737` | B no Plano, que trava Empresa e Colaborador. Outros caminhos dependem das travas da edição. |
| Batida independente | API de batida → `registrar_batida`. `app/api/views.py:393-395,661-675`, `app/ponto/registro_batida.py:171-230` | A possível no INSERT em autocommit. B possível. A batida independente agenda seu próprio mensal. |

O uso observado dessas portas durante uma REGEN em produção está [nao verificado].

### 1.4. O que o mensal efetivamente lê

A apuração carrega batidas, células, vínculos, justificativas aprovadas, ausências que intersectam a janela, efeitos do catálogo, créditos parciais e a régua do motor de cada fatia. `app/ponto/services/fechamento.py:839-939,963-993,1260-1268`.

Há quatro distinções importantes:

- **CCT.** A régua depende de `Empresa.regime_trabalhista`, aplicação ativa, praça do vínculo do dia e vigência da convenção. A fábrica injeta os parâmetros efetivos de excedente, prorrogação noturna, hora reduzida e dobra de feriado. `app/core/regua_cct.py:230-274,298-381,428-489`.
- **Hora noturna.** A janela 22h–5h e o fator 60/52,5 são constantes. A prorrogação e o afastamento da hora reduzida são fatos efetivamente consumidos. O percentual cadastrado de adicional noturno integra a lista de campos sem leitor financeiro no motor. `app/ponto/motor_calculo_v2.py:44-46,1110-1112`, `app/core/regua_cct.py:73-88,460-479`.
- **Parâmetro global.** `ParametroSistema.regua_cct_ativa` é lido pela fábrica. A tela antiga de parâmetros recusa POST. Uma porta vigente de escrita desse switch está [nao verificado]. `app/core/regua_cct.py:428-455`, `app/core/views_config.py:442-501`.
- **Feriado local.** A lista global pode continuar idêntica e o feriado aplicável mudar pela alteração do município do posto do vínculo. O cálculo resolve esse alcance por dia. `app/core/feriados.py:124-167`, `app/ponto/services/fechamento.py:627-645,884-885`.

O relógio também alimenta a apuração de furo encerrado e turnos abertos. A assinatura atual não o considera. O efeito de cruzar esse limite durante o ato está [nao verificado]. `app/ponto/services/fechamento.py:488-501,850,1143,1273-1277`.

## 2. CONSEQUÊNCIA

### 2.1. Recálculo próprio por fato

| Fato que pode passar | Entrega financeira posterior |
|---|---|
| CCT e aplicação de convenção | As portas gravam cadastro e trilha, sem agendamento financeiro próprio. O gravado pode permanecer velho até um evento independente ou recálculo manual. `app/core/views_config.py:323-346`, `app/core/services/aplicacao_convencao.py:100-159` |
| Regime de empresa, corte e janela de HE | A edição normal salva a empresa. O comando específico de janela HE chama o recálculo da competência indicada. Para a edição normal, prazo de correção [nao verificado]. `app/colaboradores/services/estrutura.py:18-22`, `app/ponto/management/commands/aplicar_janela_he_total.py:115-146` |
| Template da escala | A propagação em frota invalida a projeção das competências tocadas. A invalidação escreve `derivado_em=NULL`, deixando os valores financeiros gravados. `app/escala/services/cadastro_tipo.py:334-373`, `app/ponto/portas/celula.py:118-132`, `app/ponto/services/fechamento.py:2028-2073` |
| Vínculo | A regeneração normal agenda o mensal dos dias tocados, diretamente após commit ou por pedido durável. A competência exportada possui veto próprio na REGEN ordinária. `app/ponto/portas/celula.py:151-158,410-421,567-581,611-626` |
| Município do posto | Regera o dia de hoje e futuras existentes. Os dias tocados podem provocar seu recálculo próprio. A troca somente de praça não aciona esse evento. `app/colaboradores/services/estrutura.py:53-79`, `app/colaboradores/services/vinculo.py:962-999`, `app/ponto/portas/celula.py:609-626` |
| Cadastro pessoal e isenção | O escritor grava cadastro. O evento de isenção silencia chamados. Recálculo financeiro obrigatório dessas alterações [nao verificado]. `app/colaboradores/services/colaborador.py:126-161`, `app/chamados/signals.py:302-313` |
| Ausência, férias e justificativa | Invalidam a projeção. A relavra da célula pode agendar o mensal quando os campos financeiros mudam. Uma nova batida materializada também entrega evento próprio. `app/ponto/services/ausencia.py:192-233,1285,1524-1591`, `app/ponto/services/justificativa.py:218-245`, `app/ponto/portas/celula.py:1563-1577` |
| Catálogo de ausência | A escrita invalida o cache do processo. O cache tem TTL de 60 segundos. A expiração muda a leitura futura, enquanto o mensal gravado pode permanecer velho. `app/ponto/models.py:1281-1284`, `app/ponto/catalogo/ausencias.py:241-281` |
| Decisão HE | Agenda mensal próprio em `on_commit`. A revogação possui recálculo no atomic do ato. `app/ponto/portas/he.py:249-251,547-550` |
| Folga corrigida pelo Plano | A própria porta conclui o recálculo, com tratamento da competência guardada e Pauta DP. `app/escala/views_plano_folgas.py:175,252`, `app/escala/folgas.py:794-856` |
| Batida independente | Agenda callback próprio, sem compartilhar a prova da REGEN de outro ato. `app/ponto/registro_batida.py:267-277` |

O prazo dos callbacks é o próprio pós-commit. O consumidor durável está declarado para execução a cada minuto. O tempo real de espera, execução e recuperação de falhas está [nao verificado]. `app/ponto/services/fechamento.py:2282-2288`, `app/config/crons.py:429`, `app/chamados/reconciliador.py:1644-1659`.

O recálculo integral da folha possui porta manual e comando. O pré-fechamento diário produz pauta de bloqueios, e o contador de projeções vencidas detecta invalidações. Nenhum deles garante uma relavra periódica de todo mensal desatualizado. `app/config/crons.py:1239-1269`, `app/folha/management/commands/pre_fechamento.py:3-14`.

### 2.2. Consequência concreta da CCT

O R13 do HEAD especifica o seguinte cenário:

- Antes da alteração, 10,29 horas noturnas.
- Depois da edição real da CCT, o motor já lê a regra nova e o mensal continua com 10,29 horas.
- O consumidor do pedido já baixado entrega somente a etapa da célula.
- Um novo pedido independente leva o mensal a 8 horas.

Fonte: `app/chamados/tests/test_o317_b1_lavra_unica.py:669-712`.

São aproximadamente **137 minutos de diferença na fixture**. O teste edita a CCT após o commit que executou a lavra única. A interposição precisa entre lavra e callback ainda carece de RED próprio. `app/chamados/tests/test_o317_b1_lavra_unica.py:651-690`.

Por construção, essa mesma edição interposta antes do callback satisfaz a conferência de janela e feriados. A consequência dedutível é o mensal permanecer com a régua anterior. `app/core/views_config.py:323-324`, `app/ponto/services/fechamento.py:636-645,2261-2264`.

**O erro pode ficar em silêncio financeiro.** A supressão executa `continue` antes da lavra e da sua geração de pauta. A edição da CCT registra trilha cadastral. `app/ponto/services/fechamento.py:2259-2279`, `app/core/views_config.py:323-324`.

### 2.3. Aberta e exportada

| Estado | Consequência |
|---|---|
| Aberta | O mapa da fatia 1/2 não é instalado nesse fluxo. Pode existir defasagem comum por alteração de cadastro sem recálculo próprio. `app/chamados/services/passivo_validado.py:534-545`, `app/ponto/services/fechamento.py:2028-2048` |
| Exportada fora da guarda | A corrida estudada alcança esta classe. Uma relavra posterior pode corrigir o gravado e publicar Pauta DP se houver diferença. `app/ponto/services/fechamento.py:613-625,1186-1199,1559-1561` |
| Exportada guardada | A guarda vigente no código é 09/2026, nas empresas que exportaram. Sem lavra efetiva, a REGEN não publica a prova que permite a supressão. `app/ponto/services/fechamento.py:39-54,855-856,1932-1944`, `app/ponto/portas/regen_exportada.py:300-306` |

Há uma rede adicional no ato do TXT. A porta deriva as rubricas pela apuração em memória e usa o gravado para a informação de turnos abertos do carimbo. Assim, mensal desatualizado, TXT incorreto e pagamento incorreto exigem medidas distintas. A ocorrência destas duas últimas consequências está [nao verificado]. `app/folha/views.py:176-188,234-238`.

## 3. FREQUÊNCIA

**A trilha disponível é insuficiente para contar historicamente essa corrida.**

| Modelo | Campo disponível | Limite da prova |
|---|---|---|
| `LogAuditoria` da REGEN | `acao='regen_em_exportada'`, `objeto_id` do colaborador, `criado_em`, competência na descrição, hashes, campos, régua e vínculos nos JSONs | Registra o ato após a lavra, dentro do atomic. Falta o instante da leitura de cada insumo, do commit e da conferência. `app/ponto/portas/regen_exportada.py:271-328`, `app/core/models.py:285-316` |
| `LogAuditoria` de CCT e aplicação | Valores anteriores/posteriores e `criado_em` | Permite localizar alterações auditadas. O timestamp é o da criação da trilha. A auditoria é best-effort. `app/core/views_config.py:235-257,323-343`, `app/core/services/aplicacao_convencao.py:84-97,100-156`, `app/core/observ.py:128-153` |
| Empresa | Cadastro atual | A porta normal salva a instância sem trilha própria dos campos anteriores. `app/colaboradores/services/estrutura.py:18-22` |
| `EventoCelula` | `criado_em`, `recalculado_em`, `processado_em`, `pedido_recalculo`, colaborador e data | Há representante por competência. A baixa da REGEN usa o relógio da borda do ato. Eventos processados são eliminados após sete dias. `app/escala/models.py:2018-2035`, `app/ponto/portas/celula.py:1525-1545`, `app/chamados/reconciliador.py:1434,1631` |
| `DiaPago` | `versao_motor`, `versao_dna`, `lavrado_em` | Foto substituída pela lavra seguinte. A trilha da REGEN guarda distribuição de réguas e máximo de `lavrado_em`. `app/ponto/models.py:378-385`, `app/ponto/services/dia_pago.py:394-395`, `app/folha/porta_export.py:286-293` |
| `CelulaDia` e trilha de regeneração de vínculo | `regenerada_em`, `editada_em`, intervalo solicitado | O intervalo descreve dias do cadastro que o ato alcançou. Falta a janela temporal do callback financeiro. `app/escala/models.py:1876-1890`, `app/escala/services/regeneracao.py:37-127` |

A decisão de suprimir o callback não gera registro individual. Portanto, uma junção de logs por proximidade de horário contaria candidatos, com falsos positivos e falsos negativos desconhecidos. `app/ponto/services/fechamento.py:2261-2264`.

### Medida na sombra

A medida responderia ao efeito causal e ao universo potencialmente atingido mediante:

1. Reprodução da REGEN pela porta real, com relógio controlado e interposição de um commit pela porta real de cada alteração identificada. O helper de R10/R11 já oferece referência para interpor alterações antes do callback. `app/chamados/tests/test_o317_b1_lavra_unica.py:473-508`.
2. Comparação do gravado após a supressão com a apuração devida pela função real `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Para as diárias, comparação das fotografias da lavra real em base descartável. `app/ponto/services/fechamento.py:649-679`.
3. Resultado por competência, causa, colaboradores distintos, dias e minutos por rubrica. Validação do filtro causal no universo inteiro e na competência anterior. `app/docs/CORTES.md:717,724`.

Para responder à **frequência histórica real**, ainda faltam os instantes correlacionados da leitura do fato, do commit da alteração e da conferência da mesma REGEN. Esses dados permanecem [nao verificado]. [nao verificado]

Por essa razão, não cabe fornecer uma sonda Python que apresente contagens causais históricas.

## 4. ENTRADA-DE-OBRA — PARADA 3

### Já faz?

**Parcialmente.** A conferência existente cobre alteração da janela e do calendário global. Existe uma lacuna demonstrável na conferência da régua financeira da CCT. `app/ponto/services/fechamento.py:627-645`, `app/chamados/tests/test_o317_b1_lavra_unica.py:509-558,669-712`.

### Quanto afeta?

| Competência | Pares da sonda fornecida | Colabs diferentes entre duas lavras consecutivas | Colabs afetados pela corrida |
|---|---:|---:|---|
| 10/2026 | 697 | 0 | [nao verificado] |
| 11/2026 | 653 | 0 | [nao verificado] |
| 12/2026 | 602 | 0 | [nao verificado] |

Fonte dos pares: anexo `x_1_decide_f2.md`, seção 1, citando `x_1_medida.txt:4-7`.

A sonda mede estabilidade consecutiva. Seus 1.952 pares não estabelecem o impacto da alteração concorrente.

### Cabe na origem?

**Sim, caso a medida autorize a cura.** O menor sítio é o contrato existente entre a publicação de `lavras_completas` e `_insumos_da_lavra_conferem`. `app/ponto/services/fechamento.py:636-645,1563-1568`.

Para CCT, o escritor já produz a impressão dos quatro parâmetros efetivos por fatia e por dia. A conferência pode aproveitar essa representação e a mesma resolução de vínculo, fatia e motor, incluindo a fatia órfã. `app/core/regua_cct.py:396-425`, `app/ponto/services/fechamento.py:327-348,1000-1003,1055-1067`.

O RED mínimo é combinar a fixture noturna de R13 com a interposição de R10/R11:

- Executar `materializar_passivo_validado` pela porta real.
- Após a leitura da régua pela REGEN, confirmar o POST de `editar_sindicato` antes da conferê

[truncado em 20000 de 21348 caracteres]

## 18/12 19:42 · sessao 5786c2880856 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief e reconferir | onde: bin/tests/test_suite_pista_c16.sh:89

**A. Conferência**

- Confirmados o limite individual 8, as duas vagas atuais, a divisão da espera por dois e a varredura integral de `runs`. `bin/suite.sh:201-204,514-546`, `x_5_roda.sh:11-35`.
- O `estado` abre dois processos por entrada terminada ou iniciada e um por entrada na fila. O x_2 confirma corretamente a varredura integral. `x_4_servidor.sh:34-40`.
- Carga 30, 10 núcleos, fila 29–32, memória, tempos de 32/13 s, falso zero, 5566 entradas, 1,7 GB, tamanhos 2632/3461 e igualdade dos arquivos instalados [nao verificado]. Isso não altera a necessidade da cura demonstrada pelo código.
- O corte consta em `app/docs/LEIS.md:557`. Seu registro literal no CORTES e a coleta anterior [nao verificado].

**B. Escopo**

- FIFO, retenção, versionamento dos dois scripts e entrega separada dos painéis cabem nos dois avais. A FIFO preserva a intenção da fila existente. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:10-23`.
- **Divergência:** o brief prevê corrigir somente um selo antigo. Há outros três simulando ping sem os campos obrigatórios. O C16 também contém um mutante ancorado na divisão por dois. `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_pista_c16.sh:89,365`.
- A liberação por morte do dono precisa garantir o encerramento efetivo da execução Docker. A morte do lançador, isoladamente, não comprova isso. `x_3_brief.md:19`, `x_5_roda.sh:58-73`.

**C. Lei viva**

- A obra cabe na LEI-AKITA 6. A cura na origem e o escopo estão amparados. `CLAUDE.md:11-25,30-31`.
- O veto do wrapper confere. Para os selos fechados entregues ao Codex em obra nova, permanece o pré-requisito do pouso da PETREA. Corrigir o encaminhamento previsto no brief. `bin/codex_pergunta.sh:293-303`, `CLAUDE.md:297-305`.
- O contrato do instrumento consta no brief. Seu registro obrigatório no RELATO está [nao verificado]. `app/docs/PISTA.md:174-179`.

**D. Pronto**

Verificável pelo selo de concorrência, FIFO, cancelamento, morte do executor, retenção e rota, pelos selos consumidores atualizados, pela conferência dos hashes instalados e pelo teste de timeout independente dos painéis. Fechamento com as quatro medidas por pista, duas horas antes e depois, registradas no RELATO. `x_3_brief.md:29-42`, `x_7_os_dois_avais.txt:1`. Resultados posteriores [nao verificado]. [nao verificado]

**perguntas de lei: 0** — as pendências são técnicas, resolvíveis pela lei existente. `CLAUDE.md:199-203`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

## 18/12 19:41 · sessao 139c1476bd11 · - · - · origem=Ronald (tmux)

- **CCT, AplicaçãoConvenção, regime e corte da empresa:** portas de cadastro escrevem sem solicitar relavra própria. CCT e aplicação têm linhas próprias, enquanto a escrita da empresa disputa a trava de Empresa quando adquirida. `app/core/views_config.py:260-346,390-420`, `app/core/services/aplicacao_convencao.py:100-157`, `app/colaboradores/services/estrutura.py:18-22`.
- **Ausência e justificativa:** travam o colaborador, invalidam a projeção e podem acordar recálculo pelo cartório/célula ou pela criação de batida. Sem mudança de célula ou batida, não há correção financeira garantida. `app/ponto/services/ausencia.py:75-102,192-233`, `app/ponto/services/justificativa.py:117-174,232-245`, `app/ponto/portas/celula.py:1567-1577`.
- **Tipo de ausência:** cadastro global pode confirmar durante a REGEN. O cache local tem TTL de 60 segundos e sua invalidação não relavra o mensal. `app/ponto/views_tipos_ausencia.py:57-94`, `app/ponto/services/ausencia.py:1953-1959`, `app/ponto/catalogo/ausencias.py:241-281`, `app/ponto/models.py:1281-1284`.
- **Template:** regeneração dos vínculos ativos e futuras, com invalidação do carimbo das competências abertas tocadas. O recálculo depende de evento posterior ou ação do DP. `app/escala/services/cadastro_tipo.py:309-373`, `app/ponto/portas/celula.py:118-132`.
- **Vínculo:** regeneração e mensais dos dias efetivamente tocados, com guarda de exportadas na regeneração ordinária. A trava de Empresa/Colaborador dentro da REGEN de células depende de cobrança viva. `app/colaboradores/services/vinculo.py:198-204,355-374`, `app/ponto/portas/celula.py:151-158,267-282,567-581`.
- **Folgas:** Plano de Folgas confirmado trava Empresa, Colaborador e vínculo, recalcula no próprio atomic. A competência guardada recebe cálculo devido em leitura e pauta. `app/escala/views_plano_folgas.py:115-175,181-252`, `app/escala/folgas.py:794-848`.
- **HE:** decisão humana trava Colaborador e agenda recálculo independente. A revogação relavra no ato. A recusa automática de ponta pequena preserva os valores previstos. `app/ponto/portas/he.py:151-167,214-251,336-339,549-550`.
- **Batida independente:** agenda callback próprio após gravar a marca, sem compartilhar o dicionário da REGEN de outro ato. `app/ponto/registro_batida.py:221-229,267-277`.
- **Cadastro do posto:** mudança de município regenera hoje e futuras, com mensal dos dias tocados. Alteração de praça sem troca de município não dispara esse caminho. `app/colaboradores/services/estrutura.py:53-79`, `app/colaboradores/services/vinculo.py:962-999`.

O cron de consumo durável está declarado a cada minuto. A efetiva latência de correção em produção está [nao verificado]. O comando de recálculo mensal não tem cron. O contador de projeções vencidas apenas alarma e recorta, por padrão, a competência corrente. `app/config/crons.py:429,1239-1269`.

Nenhum arquivo foi alterado.

## 18/12 19:40 · sessao 4df8ce87d035 · - · - · origem=Ronald (tmux)

**Risco técnico confirmado no código.** A assinatura da lavra abrange empresa, colaborador, competência, limites da janela e feriados globais da janela acrescida de um dia em cada ponta. A conferência não relê a CCT efetiva. `app/ponto/services/fechamento.py:627-645,1563-1568,2261-2264`, `app/ponto/janelas.py:9`.

- A supressão específica da REGEN acontece no plantio exportado, cujo mapa chega ao callback da batida criada. A publicação exige lavra efetiva e grade completa. `app/chamados/services/passivo_validado.py:534-550`, `app/ponto/registro_batida.py:255-277`, `app/ponto/portas/regen_exportada.py:284-306`.
- CCT, aplicação de convenção e catálogo de tipos de ausência podem confirmar alterações em linhas diferentes das travadas pela REGEN. As portas não possuem recálculo mensal próprio. `app/core/views_config.py:260-347,390-433`, `app/core/services/aplicacao_convencao.py:100-159`, `app/ponto/services/ausencia.py:1946-1960`.
- As travas do plantio incluem colaborador, disputa, chamado e pergunta. A aquisição da empresa pela regeneração de células é condicional. Após o commit, o callback adquire novamente empresa e colaborador, deixando possível uma escrita interposta inclusive para produtores que compartilham essas travas. `app/chamados/services/passivo_validado.py:431-449`, `app/chamados/services/materializacao.py:2367-2376`, `app/ponto/portas/celula.py:267-281`, `app/ponto/services/fechamento.py:2314-2334`.
- O restante dos fatos, portas, recálculos e limites está detalhado nas mensagens de consolidação enviadas ao agente principal.

A cura localizada, quando admitida pela medida, pode aproveitar a impressão efetiva dos quatro parâmetros CCT e a assinatura existente. A lavra já produz a régua por fatia e por dia. Reutilizar a mesma resolução de fatias e `get_motor_cct` na conferência preserva a autoridade existente. `app/core/regua_cct.py:396-489`, `app/ponto/services/fechamento.py:327-348,440-444,1000-1003`.

O RED deve interpor o POST de CCT antes do callback real, combinando o cenário noturno R13 com o helper de R10/R11, e exigir a correção para 8 horas noturnas. Os testes existentes documentam os componentes, mas a execução e incidência em produção permanecem [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:473-508,606-712`.

Nenhum arquivo foi alterado.

## 18/12 19:40 · sessao c36e37d484b3 · MOTOR-LE-O-TURNO · construtor · origem=Code

Registros atualizados conforme o censo.

- Composição com 56 integrantes, incluindo `_identidade_batida` no índice 30. [Registro](/home/ronald/wt-codex-motor-le-o-turno-193300/app/core/tests/test_medida_turno_do_par.py:166)
- Sítio de data registrado como classe P. O contrato agora apresenta zero divergências. [Registro](/home/ronald/wt-codex-motor-le-o-turno-193300/app/ponto/tests/test_contract_no_batida_date.py:402)
- Contadores preservados em 9 e 54. [Medição](/home/ronald/wt-codex-motor-le-o-turno-193300/app/r.md:8)

Os mutantes em memória, removendo separadamente cada inclusão, reproduziram as duas divergências originais. [Evidências](/home/ronald/wt-codex-motor-le-o-turno-193300/app/r.md:29)

Certificação Django pendente do Code [nao verificado].

**Entrega:** [r.md](/home/ronald/wt-codex-motor-le-o-turno-193300/app/r.md:1).

## 18/12 19:39 · sessao 90979a1452b3 · - · - · origem=Ronald (tmux)

**Frequência histórica [nao verificado].** A trilha permite contar REGENs registradas e alterações auditadas, mas não correlacioná-las com a janela crítica entre a leitura dos insumos e a conferência do callback.

- A REGEN registra `LogAuditoria` com ação `regen_em_exportada`, PK do colaborador, competência, recorte, hashes, campos, régua e vínculos. A auditoria ocorre após a lavra, dentro do atomic. `app/ponto/portas/regen_exportada.py:271-328`.
- `LogAuditoria.criado_em` registra a criação da linha, sem instante de início, commit ou callback. A auditoria é best-effort. `app/core/models.py:285-316`, `app/core/observ.py:94-110,128-153`.
- A supressão do callback não registra decisão individual. `app/ponto/services/fechamento.py:2261-2264`.
- CCT tem trilha dos valores anteriores e posteriores, mas alterações dos vínculos de praça ocorrem depois dessa trilha. Empresa, pela tela normal, grava diretamente sem registrar auditoria própria. `app/core/views_config.py:235-257,323-343`, `app/colaboradores/services/estrutura.py:18-22`.
- A régua gravada inclui a distribuição de `DiaPago.versao_motor` e seu máximo `lavrado_em`. As linhas atuais substituem as anteriores. `app/folha/porta_export.py:286-293`, `app/ponto/services/dia_pago.py:394-395`.
- Os eventos duráveis guardam solicitação e baixa, mas a baixa da REGEN usa o relógio da borda do ato. Eventos processados expiram após sete dias. `app/escala/models.py:2018-2035`, `app/chamados/tests/test_o317_b1_lavra_unica.py:643-665`, `app/chamados/reconciliador.py:1434,1631`.

Não cabe entregar sonda histórica com números causais. A medida na sombra deve interpor commits pelas portas reais, após a leitura financeira e antes do callback, e confrontar o gravado com `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True)` por competência, colaborador, dia e rubrica. `app/ponto/services/fechamento.py:649-672`. A incidência histórica em produção permaneceria [nao verificado].

**Decisão pela ENTRADA-DE-OBRA e LACO-MEDE-IMPACTO: medir antes de reentrar.** A medida de duas lavras consecutivas não estabelece a incidência da corrida. Se o impacto justificar cura, ampliar a conferência dos insumos existente, aproveitando a régua efetivamente lida pelo motor por fatia. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717,724`, `app/ponto/services/fechamento.py:1563-1568`, `app/core/regua_cct.py:396-425`.

O RED de CCT deve interpor a edição real da tela antes do callback e exigir a correção de 10,29 h para 8 h. R13 atual edita a CCT após o commit, e demonstra que o pedido independente corrige o gravado. `app/chamados/tests/test_o317_b1_lavra_unica.py:651-712`.

**Perguntas de lei: 0.** `CLAUDE.md:193-203`, `app/docs/LEIS.md:59-61,161`.

## 18/12 19:36 · sessao 69dd5e82d736 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: impedir que uma resposta antiga do Raio-X sobrescreva a gaveta da Folha | onde: app/templates/core/_drawer_generico.html:12-39

## 1. Conferência do laudo s13

| Item anterior | Resultado s14 | Evidência |
|---|---|---|
| Bloqueio 1 — Raio-X antigo em Exportar | **Fechou** | A troca limpa as duas caixas e cancela o Raio-X pendente. `app/templates/folha/exportar.html:23-27,56` |
| Fila 1 — Navegação e recortes parciais | Aberta | `app/templates/ponto/fechamento.html:37-60` `app/folha/views.py:99-105` |
| Fila 2 — Visibilidade e sanitização | Aberta | `app/folha/views.py:134-145,348-361,622-626` |
| Fila 3 — Custo da prévia automática | Aberta | `app/folha/fora_da_folha.py:150-178` |
| Fila 4 — Fixture sem produtor vivo | Aberta | `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:968-972` |
| Fila 5 — Limites do selo | Aberta, com melhora | Os testes novos usam fragmentos reais, mas o POST efetivo continua interceptado nos testes anteriores. `app/folha/tests/test_fechamento_para_folha.py:127-134,361-379,419-426` |
| Fila 6 — Competência civil e relógio | Aberta | `app/folha/views.py:93-105` `app/folha/fora_da_folha.py:141-144` |
| Fila 7 — Comentário falso | Aberta | `app/templates/folha/retrato_folha.html:26` `app/templates/base.html:153` |

## 2. PRONTO — Navegação

| Caminho | Resultado |
|---|---|
| Fechamento → atalho Exportar | Preserva o trio vigente no seletor. `app/templates/ponto/fechamento.html:88` `app/templates/base.html:345-356` |
| Fechamento → menu Folha | Preserva o mesmo trio. `app/templates/ponto/fechamento.html:3-4` `app/templates/base.html:259,345-356` |
| Retrato → menu Folha | Preserva o recorte inicial e aquele escolhido após troca HTMX. `app/templates/folha/retrato_folha.html:28-50` |
| Fechamento → Voltar à Folha | Recupera o recorte empacotado na ida. `app/templates/folha/index.html:18-24,44-57` `app/core/respostas.py:97-120` |
| Fechamento → Voltar a Exportar | Recupera os filtros empacotados, condicionado à existência da seta de origem. `app/folha/views.py:405-414,738-745` |

Os quatro bloqueios de s12b permanecem fechados. O clique específico do aval, para empresa visível em 11/2026, está atendido pelo código. `app/folha/views.py:95-105` `app/folha/tests/test_fechamento_para_folha.py:136-165,207-310`

O teste desse clique com a empresa J.A em produção permanece [nao verificado]. [nao verificado]

**FILA 1 — Recortes e modalidades de navegação.** Permanecem os seguintes contraexemplos.

- Todas as empresas em 11/2026 abre Folha em 12/2026, sem empresa, conforme o fallback e o teste existente. `app/folha/views.py:99-105` `app/folha/tests/test_fechamento_para_folha.py:292-294`
- Filtrar no Fechamento perde o envelope de volta. As setas de competência herdam o envelope original. `app/templates/ponto/fechamento.html:37-60`
- Abrir em outra aba pelo menu de contexto pode usar o endereço anterior à troca, pois a atualização ocorre durante o clique. `app/templates/base.html:345-356`
- Abrir Fechamento inicialmente em Todas as empresas e selecionar E deixa o atalho Raio-X ausente até Filtrar. Sua existência depende da empresa recebida pelo servidor. `app/templates/ponto/fechamento.html:53-60,89`

## 3. SEMÂNTICA — Do GET ao TXT

| Etapa | Autoridade |
|---|---|
| Chegada | `_seletores_folha` resolve empresa, mês e ano. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem o trio resolvido. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX transmite o trio para `dias_que_seguram`. `app/folha/views.py:348-361` |
| POST | A prévia gera campos ocultos com seu recorte. Folha também possui formulário próprio com os seletores vigentes. `app/folha/views.py:465-475` `app/templates/folha/index.html:87-137` |
| TXT | O POST é sanitizado e utilizado na classificação, montagem e registro da exportação. `app/folha/views.py:134-158,204-210,257-303` |

Competência significa o mês de encerramento da janela. Com corte 21, 11/2026 corresponde a 21/10–20/11. Na chegada sem recorte permanece o mês civil como valor padrão. `app/ponto/janelas.py:22-45,66-76` `app/folha/views.py:93-105`

O contraexemplo do formulário antigo da prévia, capaz de submeter a empresa anterior, continua corrigido. Os testes conferem os campos efetivamente submetidos após respostas fora de ordem. `app/templates/folha/exportar.html:23-27` `app/templates/folha/index.html:86-99` `app/folha/tests/test_fechamento_para_folha.py:324-379`

Geração de TXT incorreto em produção [nao verificado].

## 4. VISIBILIDADE

| Entrada na Folha ou Exportar | Resultado |
|---|---|
| Usuário sem a ação exigida | Redirecionamento ao dashboard |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia e competência civil |
| Empresa textual ou ID excessivo | Empresa vazia e competência civil |
| Empresa válida, mês 0 ou 13 | Mês civil |
| Empresa válida, ano fora de 2000–2100 | Ano civil |
| Somente empresa válida | Mês e ano civis |
| Somente mês e ano | Empresa vazia e competência civil |

`app/folha/views.py:88-122,480-493` `app/core/sanitiza.py:11-35` `app/colaboradores/queries.py:78-87`

**FILA 2 — Portas diretas com validações diferentes.**

- A prévia aceita empresa excluída do dropdown. Um mês 13 passa pela conversão inteira e pode falhar na construção da janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O Raio-X sanitiza mês e ano, mas entrega o ID bruto ao ORM antes dessa validação. `empresa=lixo` pode provocar erro de conversão. `app/folha/views.py:622-626`
- O POST e o Retrato consultam o gerente geral de empresas. `app/folha/views.py:134-145` `app/folha/views_retrato.py:149-166`

A visibilidade do dropdown é definida por atividade e CNPJ de diagnóstico. A autorização RBAC julga ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

A configuração SaaS utiliza isolamento por schema. Vazamento efetivo entre clientes e eventual restrição adicional por empresa [nao verificado]. `app/config/settings/saas.py:34-95`

## 5. CHEGADA SEM RECORTE

Entrar pelo menu de outra tela conserva o comportamento da main descrito em x_1. A empresa permanece vazia, mês e ano são civis, e a prévia automática exige empresa selecionada. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:30`

**FILA 3 — Custo da prévia automática.** Abrir com empresa válida passa a classificar a competência e detalhar os dias dos colaboradores retidos. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

A prévia consulta a porta de exportação. O disparo de medição e o registro da exportação pertencem ao caminho POST. `app/folha/porta_export.py:1367-1459` `app/folha/views.py:127-158,298-303`

Tempo e carga para J.A em produção [nao verificado].

## 6. CASCAS

- `base.html` e `base_app.html` são cascas distintas, escolhidas por `base_tpl` nas telas que utilizam essa variável. As telas desta fatia estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/ponto/fechamento.html:1` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1`
- As demais telas administrativas recebem os blocos vazios. O ouvinte retorna quando inexiste formulário vinculado. `app/templates/base.html:259,345-348`
- A troca parcial HTMX do Retrato preserva o formulário consultado pelo ouvinte. O teste confere sucessivas trocas de empresa e competência. `app/templates/folha/retrato_folha.html:36-55` `app/folha/tests/test_fechamento_para_folha.py:245-294`
- Voltar pelo navegador pode recuperar o recorte original da URL, pois há recarga no `pageshow` e a URL tem precedência sobre a preferência. Permanece na fila 1. `app/static/pwa.js:431` `app/folha/views_retrato.py:155-159`

Smoke integral no WebView, restauração real pelo navegador e inserção de página inteira via HTMX [nao verificado].

## 7. RAIO-X

### Bloqueio anterior — Fechou

Em Exportar, a s14 resolve os casos identificados na s13.

| Caso | Resultado |
|---|---|
| Troca de empresa, mês ou ano | Limpa prévia e Raio-X. `app/templates/folha/exportar.html:23-27` |
| Resposta antiga pendente | Cancela a requisição antiga. `app/templates/folha/exportar.html:26` |
| Raio-X durante a prévia | Cada caixa possui sincronização independente. `app/templates/folha/exportar.html:24,56` |
| Dois cliques consecutivos | `hx-sync="…:replace"` substitui a requisição anterior, conforme o HTMX local. `app/templates/folha/exportar.html:56` `app/core/tests/vendor/htmx-1.9.10.min.js:1` |
| Atalho após trocar E por F | Consulta o seletor no clique. `app/templates/ponto/fechamento.html:89` `app/templates/base.html:345-356` |
| Atalho após trocar para Todas | A empresa vazia recebe a mensagem de seleção. `app/folha/views.py:622-626` |

A execução independente de dois cliques consecutivos no navegador permanece [nao verificado].

### BLOQUEIA 1 — Resposta atrasada na gaveta do Raio-X da Folha

Contraexemplo pelo caminho normal da interface:

1. Em Folha, selecionar E, 11/2026, e abrir Raio-X. A gaveta inicia um `fetch`. `app/templates/folha/index.html:30-38` `app/templates/core/_drawer_generico.html:12-20`
2. Antes da resposta, fechar a gaveta. O fechamento oculta a gaveta, sem cancelar a requisição. `app/templates/core/_drawer_generico.html:74-79`
3. Selecionar F, 10/2026, e abrir novamente. A segunda chamada atualiza o título e utiliza o mesmo elemento de conteúdo. `app/templates/core/_drawer_generico.html:12-20`
4. Se a resposta de F chegar primeiro e a de E chegar depois, E sobrescreve o conteúdo de F. Ambas escrevem incondicionalmente em `corpo.innerHTML`. `app/templates/core/_drawer_generico.html:26-37`

O resultado é uma gaveta intitulada 10/2026 com o fragmento e os dados de E em 11/2026. O produtor dos dados é a rota efetiva `raiox_export`, que consulta a empresa e competência recebidas. `app/folha/views.py:622-636,674-678`

O caminho já existia na main. Permanece o descumprimento do contrato de acompanhar o recorte sob respostas atrasadas. O selo da Folha intercepta `fetch` para verificar a URL e não entrega duas respostas concorrentes à gaveta. `app/folha/tests/test_fechamento_para_folha.py:381-412`

Incidente observado em produção [nao verificado].

### Cabeçalho escapado — Fechou

A razão social passa por `escape` na produção do fragmento. Exportar, o atalho do Fechamento e a gaveta da Folha recebem esse mesmo fragmento. `app/folha/views.py:674-678,747` `app/templates/folha/exportar.html:56` `app/templates/ponto/fechamento.html:89` `app/templates/folha/index.html:34-38`

O teste verifica `Empresa E &amp; &lt;Filial&gt;` e a ausência do nome bruto. `app/folha/tests/test_fechamento_para_folha.py:523-528`

## 8. SELO

O anexo x_3 informa controle com **48 testes verdes**, RED com seis falhas e **cinco mutantes mortos**. `x_3_red_mutantes.txt:1-7` [nao verificado]

Há mordida pela regra nos testes de recorte, esvaziamento, cancelamento, independência das requisições e parâmetros enviados. `app/folha/tests/test_fechamento_para_folha.py:442-458,475-521`

**FILA 4 — Órfãos com fixture impossível.** A seta condicionada a `nao_aprovado` continua sendo exercitada por um mock. O juiz vivo declara que aprovação é consequência da geração e as condições de entrada já não produzem esse motivo. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972` `app/folha/views.py:405-414,738-745`

**FILA 5 — Limites do selo.** As empresas criadas são representáveis pelo modelo e os testes novos utilizam respostas reais das views. `app/colaboradores/models.py:40-44` `app/folha/tests/test_fechamento_para_folha.py:20-26,419-426,462-470`

Persistem a elegibilidade fabricada, o POST interceptado e a preferência testada com chave artificial. `app/folha/tests/test_fechamento_para_folha.py:127-134,137,167-170,361-379` `app/folha/views_retrato.py:59,155-159`

## 9. CLASSES HISTÓRICAS

**FILA 6 — Competência civil e relógio fora da borda.** Em 25/12/2026, com corte 21, o GET contendo somente empresa seleciona 12/2026, enquanto `janela_atual` responde 01/2027. A divergência permanece registrada no cadastro de juízes. `app/folha/views.py:93-105` `app/ponto/janelas.py:36-45,72-75` `app/core/juizes.py:757,837`

A classificação também conserva leitura independente do relógio, conforme o resíduo declarado pelo serviço. `app/folha/fora_da_folha.py:141-144` `app/folha/export.py:1432-1439`

**FILA 7 — Comentário falso.** O Retrato afirma estar fora do menu, embora seja o destino do botão Fechamento. `app/templates/folha/retrato_folha.html:26` `app/folha/views_retrato.py:255` `app/templates/base.html:153`

| Classe | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas. Fila 6. |
| Derivação paralela | Fila 1. |
| Relógio lido fora da borda | Fila 6. |
| Selo sem mordida | Filas 4 e 5. |
| Campo com dois significados | Bloqueia 1 e fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Fila 7. |

**Veredito:** o item específico do aval está atendido e o bloqueio de Exportar foi fechado. Resta a concorrência na gaveta da Folha, cujo conteúdo ainda pode ser sobrescrito pelo Raio-X do recorte anterior. `app/folha/views.py:95-105` `app/templates/folha/exportar.html:23-27,56` `app/templates/core/_drawer_generico.html:12-39`

Identidade Git do hash, execução independente dos testes e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 19:12 · sessao 3fae24b31737 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o DIFF das fatias 2 e 3 na sombra e resolver o credito da fatia 4 | onde: app/ponto/motor_calculo_v2.py:2836-2857

- **Fatia 2.** Troca financeira nos ramos contínuos, alimentada pelo juiz de batida, leitor cadastral e geometria reais. (`app/ponto/motor_calculo_v2.py:3068-3093,3530-3550`; `app/ponto/juiz_batida.py:136,225`)
- **Fatia 3.** Troca no desconto intraperíodo e na agregação do déficit entre períodos do Partido. (`app/ponto/motor_calculo_v2.py:3198-3208,3253-3297`; `app/docs/LEIS.md:154`)
- **Fatia 4.** O juiz atual ainda carece da resposta financeira necessária à migração. A main já admite o crédito pela geometria real e transporta trabalhado e base HE. O efeito financeiro independente depende das decisões numeradas abaixo. O script entrega o censo desse caminho. (`app/ponto/juiz_batida.py:431-441`; `app/ponto/motor_calculo_v2.py:2796-2857`)

O script mede as rubricas através do fechamento real, da projeção do escritor de DiaPago e dos eventos do exportador. As classes sem julgamento suficiente ficam identificadas no resultado. A equivalência exata da classificação com o instrumento original de x₂ e a execução dos REDs na sombra permanecem [nao verificado].

**Perguntas de lei**

1. Fatia 4. Quando a pausa do par creditado produz déficit indenizável em jornada ainda aberta, como distribuir esse déficit considerando períodos já indenizados? E qual resposta financeira prevalece quando a pausa reconhecida está dentro de um par anteriormente pago? (`app/ponto/motor_calculo_v2.py:2813-2825,2847-2857`; `app/docs/LEIS.md:80,154,158`)
2. Fatia 2. Quando a pausa é exclusivamente por duração e existe cauda depois da base HE, quanto da dedução escalar pertence à base? (`app/ponto/motor_calculo_v2.py:1950-1975,3065-3083`)
3. Fatia 3. Quando o último gozo reconhecido está dentro de um período fundido, qual é o destinatário do déficit pela L-131? (`app/ponto/motor_calculo_v2.py:3198-3208`; `app/docs/LEIS.md:154`)

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import inspect
import logging
import textwrap

from collections import Counter, defaultdict
from contextlib import ExitStack
from decimal import Decimal
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import DecisaoPergunta, PerguntaDisputa
from escala.alimentacao import celulas_do_ato
from escala.models import (
    CelulaDia,
    EscalaColaborador,
    TipoEscala,
    piso_intervalo_art71,
)
from folha.models import ExportacaoDominio
from folha.export import eventos_do_fechamento_da_competencia
from ponto.models import Batida, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services import dia_pago
from ponto.services.fechamento import (
    apurar_por_fatia,
    empresas_exportadas_no_escopo,
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
    universo_da_competencia,
)
from ponto.janelas import janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.turnos import (
    _borda_posicional,
    _pares_marcados,
    intervalos_do_turno,
    PISO_INTERVALO_SEGUNDOS,
)

import ponto.motor_calculo_v2 as m


# ================================================================
# ENVELOPE X_3
# app/ponto/services/fechamento.py:648-676,1389
# app/ponto/services/dia_pago.py:393-396
# ================================================================

db = connection.settings_dict

if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
FATIAS = (2, 3)
EPS = Decimal('0.0000001')

MB = m.MotorBase

REAL_MES = MB.calcular_mes
REAL_12 = m.Motor12x36.calcular_periodo
REAL_COM = m.MotorComercial.calcular_periodo
REAL_PART_P = m.MotorTurnoPartido.calcular_periodo
REAL_PART_M = m.MotorTurnoPartido.calcular_mes
REAL_P = m._periodos_pelo_marco
REAL_F = recalcular_fechamento_mes
REAL_LAVRA = dia_pago.lavrar

MODELOS = (
    Batida,
    CelulaDia,
    EscalaColaborador,
    TipoEscala,
    DiaPago,
    FechamentoMensal,
    PeriodoFechado,
    ExportacaoDominio,
    PerguntaDisputa,
    DecisaoPergunta,
)

CAMPOS_DIA = tuple(dia_pago.CAMPOS_DIA)
CAMPOS_GRADE = set(dia_pago.CAMPOS_GRADE)
CAMPOS_MENSAL = tuple(dia_pago.CAMPOS) + ('horas_extras',)


class FimSonda(Exception):
    pass


class FimProjecao(BaseException):
    pass


class ErroSonda(BaseException):
    pass


class EstadoIncomparavel(Exception):
    pass


class Pendente(Exception):
    """Classe para a qual faltam dados ou julgamento aplicavel."""
    pass


def conferir(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    i = numero - inicio

    if not (0 <= i < len(linhas) and trecho in linhas[i]):
        raise RuntimeError(
            'sitio divergente %s:%d' % (funcao.__name__, numero)
        )


conferir(REAL_12, 3068, 'if _liq > 360:')
conferir(REAL_12, 3093, 'periodo.minutos_trabalhados')
conferir(REAL_COM, 3530, 'if _liq > 240:')
conferir(REAL_COM, 3550, 'periodo.minutos_trabalhados')
conferir(REAL_PART_P, 3205, 'periodo.minutos_trabalhados')
conferir(REAL_PART_M, 3268, 'import intervalos_do_turno')
conferir(REAL_PART_M, 3286, '_min2 = self._intra_minima')
conferir(REAL_PART_M, 3298, '# Zona 5:')
conferir(REAL_MES, 2839, '_pc.minutos_trabalhados')
conferir(REAL_MES, 2847, '_abs[0].minutos_trabalhados')
conferir(REAL_P, 664, 'periodos_do_dia')
conferir(REAL_F, 1389, 'leitura[colab.pk]')
conferir(REAL_LAVRA, 393, 'with transaction.atomic()')

for nome in (
    'somente_leitura', 'calcular_devido', 'propagar_falha',
    'lavrar_dias_pagos', 'retornar_objeto', 'agora',
):
    if nome not in inspect.signature(REAL_F).parameters:
        raise RuntimeError('assinatura divergente: ' + nome)


def contagens():
    return {model._meta.label: model.objects.count() for model in MODELOS}


def negar_lavra(*args, **kwargs):
    raise ErroSonda('tentativa de lavra')


def datas(ini, fim):
    return tuple(
        ini + dt.timedelta(days=i)
        for i in range((fim - ini).days + 1)
    )


def dec(valor):
    return Decimal(str(valor))


def minutos(a, z):
    return (z - a).total_seconds() / 60


def em_minutos(campo, valor):
    if valor is None:
        return None

    fator = (
        60 if campo.startswith('horas_')
        or campo == 'saldo_banco_horas' else 1
    )
    return dec(valor) * fator


def ler_campos(obj, campos):
    return {
        campo: em_minutos(campo, getattr(obj, campo))
        for campo in campos
    }


def delta(a, b):
    out = {}

    for campo in a.keys() | b.keys():
        x, y = a.get(campo), b.get(campo)

        if x is None or y is None:
            if x != y:
                raise EstadoIncomparavel()
            continue

        if abs(y - x) > EPS:
            out[campo] = y - x

    return out


def publicado(valores): [nao verificado]
    return {
        k: round(float(v), 4)
        for k, v in sorted(valores.items())
    }


# ================================================================
# ESTADO DA INSTRUMENTACAO
# Cada passada recebe objetos e estado novos.
# app/ponto/services/fechamento.py:1035-1045
# ================================================================

ATUAL = None


def novo_estado(modo):
    return {
        'modo': modo,
        'classes': defaultdict(set),
        'pendencias': defaultdict(set),
        'aplicados': defaultdict(set), [nao verificado]
        'credito4': defaultdict(set),
        'erro': False,
    }


def marcar(fatia, dia, *classes):
    if dia is not None:
        ATUAL['classes'][fatia, dia].update(classes)


def pendencia(fatia, dia, classe):
    marcar(fatia, dia, classe)
    ATUAL['pendencias'][fatia, dia].add(classe)


def ativa(fatia):
    return ATUAL['modo'] == fatia


def contexto(motor, entrada, dia_jornada=None):
    """
    app/ponto/services/fechamento.py:266-276,413-418
    app/ponto/motor_calculo_v2.py:2663-2743,2838
    """
    geo, origem = motor._dia_do_turno_do_par(entrada)
    pagamento = dia_jornada or geo

    frame = sys._getframe(1)
    dono = None
    laco = None
    credito = False

    while frame is not None:
        if frame.f_code is REAL_MES.__code__:
            laco = frame.f_locals

            if frame.f_lineno == 2838:
                credito = True
                pagamento = laco['_d_a']

        if frame.f_code is apurar_por_fatia.__code__:
            dono = frame.f_locals.get('carregar_dono')
            break

        frame = frame.f_back

    return geo, origem, pagamento, dono, laco, credito


# ================================================================
# EXCLUSOES COMUNS
# x_4 A.1/A.2
# L-084: app/docs/LEIS.md:118
# L-099: app/docs/LEIS.md:124
# app/ponto/motor_calculo_v2.py:1719-1790,2186-2201
# ================================================================

def classificar_l084(motor, entrada, saida):
    entrada, saida = m.localizar(entrada), m.localizar(saida)
    dia, origem = motor._dia_do_turno_do_par(entrada)

    if getattr(motor, '_folga_do_par', {}).get(entrada):
        return 'FOLGA_SEM_MARCO'

    md = getattr(motor, '_marcos_do_dia_fn', None)

    if not callable(md):
        return 'L084_SEM_MARCOS'

    def julgar(a, z, d, referencia):
        if a is None or z is None:
            return None

        hi, hf = (md(d) or (None, None))[:2]

        if hi is None or hf is None:
            return None

        ms = marco_de_saida(z, hi, hf, a, referencia)

        if ms is None:
            return None

        return motor._cadastro_nao_descreve(
            -minutos_ate_o_marco(a, hi, referencia),
            minutos(z, ms),
        )

    resposta_par = julgar(entrada, saida, dia, origem)

    if resposta_par is True:
        return 'L084'

    turnos = sorted(
        (
            t for t in (
                getattr(motor, '_turnos_juiz_calc', None) or ()
            )
            if origem is not None
            and t.data_turno == origem
            and t.entrada is not None
        ),
        key=lambda t: t.entrada.timestamp,
    )

    resposta_dia = None

    if turnos:
        pos = _borda_posicional(turnos)
        ultimo = turnos[-1]

        a = m.localizar(turnos[0].entrada.timestamp)
        z = (
            m.localizar(pos[1].timestamp) if pos is not None
            else m.localizar(ultimo.saida.timestamp)
            if ultimo.saida is not None else None
        )

        resposta_dia = julgar(a, z, origem, origem)

    if resposta_dia is True:
        return 'L084'

    if resposta_par is False or resposta_dia is False:
        return 'L084_NEGATIVA'

    return 'L084_SEM_MARCOS'


def elegibilidade(fatia, motor, entrada, saida, ctx, bruto):
    geo, origem, dia, dono, laco, credito = ctx

    if credito:
        marcar(fatia, dia, 'CREDITO_FATIA_4')
        return False

    ec = getattr(motor, '_ec', None)

    if ec is None:
        marcar(
            fatia, dia,
            'SEM_VINCULO_MAIS_240' if bruto > 240 else 'SEM_VINCULO',
        )
        return False

    if callable(dono):
        vinculo = dono(geo)

        if vinculo is None:
            marcar(fatia, dia, 'SEM_VINCULO')
            return False

        if vinculo.pk != ec.pk:
            pendencia(fatia, dia, 'VINCULO_DA_GEOMETRIA_DIVERGENTE')
            return False

    classe = classificar_l084(motor, entrada, saida)

    if classe == 'L084':
        marcar(fatia, dia, 'L084_COM_PAUSA')
        return False

    if classe != 'L084_NEGATIVA':
        pendencia(fatia, dia, classe)
        return False

    return True


# ================================================================
# CADASTRO E MINIMO
# app/ponto/juiz_batida.py:136-188
# app/escala/models.py:6-21,594-625,713-720,1313-1355
# app/docs/LEIS.md:80
# app/docs/PROMPTS.md:3744-3759
# x_4 A.3, D
# ================================================================

def cadastro_do_dia(motor, geo):
    ec = motor._ec
    te = ec.tipo_escala
    cels = getattr(motor, 'celulas_alimentadas', None)

    if cels is None:
        raise Pendente('CELULAS_SEM_ALIMENTACAO')

    cel = cels.get((ec.colaborador_id, geo))
    pausas = tuple(ec.pausas_do_dia(geo, celulas=cels) or ())
    hi, hf = ec.marcos_do_dia(geo, celulas=cels)[:2]

    if not hi or not hf:
        raise Pendente('CADASTRO_SEM_BORDAS')

    if cel is None:
        livre = te._intervalo_livre()
    else:
        dna = cel.dna or {}

        if dna.get('intervalo_livre') not in (True, False):
            raise Pendente('DNA_SEM_MODO_DE_INTERVALO')

        livre = dna['intervalo_livre']

    if livre and pausas:
        raise Pendente('MODO_DURACAO_COM_MARCOS_FIXOS')

    nominal, fonte = intervalo_cadastrado(
        te,
        dia=geo,
        cadastro=True,
        pausas=None if livre else pausas,
    )

    bruto_cad = te._jornada_bruta_cadastro(hi, hf)

    if nominal <= 0:
        raise Pendente('SEM_PAUSA_POSITIVA_DECLARADA')

    janelas = []

    if not livre:
        marcos = {
            p['chave']: m.localizar(
                dt.datetime.fromisoformat(p['instante'])
            )
            for p in montar_lampadas(geo, hi, hf, pausas=pausas)
        }

        inicio = marcos['hi']
        fim = inicio + dt.timedelta(minutes=bruto_cad)

        if len(pausas) > len(CelulaDia.PARES_PAUSA_DNA):
            raise Pendente('PAUSAS_SEM_CHAVE_CANONICA')

        for chave, pausa in zip(CelulaDia.PARES_PAUSA_DNA, pausas):
            a, z = (marcos[k] for k in chave)

            if not inicio <= a < z <= fim:
                raise Pendente('PAUSA_FORA_DO_CADASTRO')

            n, _ = intervalo_cadastrado(
                te, dia=geo, cadastro=True, pausas=(pausa,),
            )

            janelas.append((chave, n, a, z))

        if janelas and any(
            anterior[3] > posterior[2]
            for anterior, posterior in zip(janelas, janelas[1:])
        ):
            raise Pendente('PAUSAS_CADASTRADAS_SOBREPOSTAS')

    return {
        'ec': ec,
        'te': te,
        'cel': cel,
        'livre': livre,
        'nominal': nominal,
        'fonte': fonte,
        'bruto_cad': bruto_cad,
        'janelas': janelas,
    }


def devido_do_cadastro(motor, cad):
    nominal = cad['nominal']
    te = cad['te']
    bruto = cad['bruto_cad']
    piso = piso_intervalo_art71(bruto)

    perfil = getattr(motor, '_intra_do_perfil', None)

    if perfil is not None and perfil != nominal:
        raise Pendente('PERFIL_DIVERGE_DO_NOMINAL')

    if nominal >= piso:
        return nominal

    violacao = te._validar_intervalo_piso_legal(bruto, nominal)

    # Cadastro abaixo de 30, piso de 60 e violacao reconhecida
    # pela propria validacao da origem.
    # app/docs/PROMPTS.md:3744-3759
    if piso == 60 and nominal < 30 and violacao == 60:
        return 60

    # L-031 admite devido de 30 por ajuste. O dado fornecido
    # nao prova a existencia desse ajuste para cada vinculo.
    # app/docs/LEIS.md:80
    raise Pendente('MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO')


# ================================================================
# EVIDENCIA REAL DA PAUSA
# app/ponto/juiz_batida.py:109-122,225-441
# app/ponto/motor_calculo_v2.py:683-769
# app/ponto/turnos.py:485-550,781
# app/chamados/models.py:5149-5163
# app/docs/CORTES.md:460
# ================================================================

def ao_minuto(instante):
    return m.localizar(instante).replace(second=0, microsecond=0)


def instante_real(instante, raw):
    encontrados = [
        x for x in raw
        if ao_minuto(x) == ao_minuto(instante)
    ]

    if len(encontrados) != 1:
        raise Pendente('LUZ_SEM_BATIDA_UNIVOCA')

    return encontrados[0]


def turnos_do_dia(motor, geo):
    return [
        t for t in (getattr(motor, '_turnos_juiz_calc', None) or ())
        if t.data_turno == geo and t.entrada is not None
    ]


def validar_par_unico(motor, entrada, saida, geo, laco):
    if laco is None:
        raise Pendente('SEM_CONTEXTO_DO_PAR')

    pares = [
        (m.localizar(a), m.localizar(z))
        for a, z in laco.get('periodos', ())
        if motor._dia_do_turno_do_par(a)[0] == geo
    ]

    if pares != [(m.localizar(entrada), m.localizar(saida))]:
        raise Pendente('SEM_DESTINATARIO_UNICO_DA_PAUSA')


def raw_do_par(entrada, saida, laco):
    entrada, saida = m.localizar(entrada), m.localizar(saida)

    raw = sorted(
        m.localizar(b.timestamp)
        for b in laco['batidas_limpas']
        if getattr(b, 'timestamp', None) is not None
        and getattr(b, 'retratada_em', None) is None
        and entrada <= m.localizar(b.timestamp) <= saida
    )

    if not raw or raw[0] != entrada or raw[-1] != saida:
        raise Pendente('BORDAS_SEM_TESTEMUNHA_CRUA')

    if len(set(raw)) != len(raw):
        raise Pendente('BATIDAS_CRUAS_AMBIGUAS')

    return raw


def resposta_validada_sem_par(cad, geo, motivo):
    cid = cad['ec'].colaborador_id

    if cid is None:
        return False

    perguntas = PerguntaDisputa.objects.filter(
        colaborador_id=cid,
        data_evento=geo,
        motivo=motivo,
        conversa=False,
    )

    # A RECUSA desfaz a validacao na leitura vigente do ato.
    # app/chamados/models.py:5003-5006,5149-5163
    return any(
        DecisaoPergunta.composta(q).validada_em is not None
        for q in perguntas
    )


def evidencia_fixa_pela_ata(cad, geo, entrada, saida, raw):
    cel = cad['cel']

    r = periodos_do_dia(
        cel,
        cad['te'],
        vinculos_por_id={cad['ec'].pk: cad['ec']},
    )

    if r['desalinhado'] or r['em_aberto'] or r['orfas']:
        raise Pendente('ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA')

    if (
        instante_real(r['entrada'], raw) != m.localizar(entrada)
        or instante_real(r['saida'], raw) != m.localizar(saida)
    ):
        raise Pendente('ATA_E_PAR_DIVERGENTES')

    papeis = {p['chave']: p for p in r['papeis']}

    testemunhas = [
        instante_real(p['instante_luz'], raw)
        for p in papeis.values()
        if p['acesa'] is True and p['instante_luz'] is not None
    ]

    if sorted(testemunhas) != raw:
        raise Pendente('BATIDAS_NAO_EXPLICADAS_PELA_ATA')

    evidencias = []

    for chaves, nominal, a, z in cad['janelas']:
        pi, pf = (papeis.get(k) for k in chaves)

        if pi is None or pf is None:
            raise Pendente('PAUSA_SEM_LAMPADAS')

        li, lf = pi['acesa'], pf['acesa']

        if li not in (True, False) or lf not in (True, False):
            raise Pendente('LAMPADA_SEM_ESTADO_LAVRADO')

        if not li and not lf:
            evidencias.append(('B1', nominal, ((a, z),)))
            continue

        if li != lf:
            motivo = 'intervalo_volta' if li else 'intervalo_saida'

            if resposta_validada_sem_par(cad, geo, motivo):
                # Duas pausas ainda compartilham a identidade
                # nominal da pergunta.
                # chamados/services/declaracao_texto.py:49-58
                raise Pendente(
                    'VALIDADA_SEM_PAR_APURAVEL' if len(cad['janelas']) == 1
                    else 'VALIDADA_SEM_IDENTIDADE_DA_PAUSA'
                )

            evidencias.append(('UMA_PONTA', nominal, ()))
            continue

        ri = instante_real(pi['instante_luz'], raw)
        rf = instante_real(pf['instante_luz'], raw)

        if rf < ri:
            raise Pendente('PONTAS_DA_PAUSA_INVERTIDAS')

        # O piso e o da autoridade de turno.
        # app/ponto/turnos.py:482,527-530
        if (rf - ri).total_seconds() < PISO_INTERVALO_SEGUNDOS:
            evidencias.append(('ABAIXO_PISO', nominal, ()))
        else:
            evidencias.a

[truncado em 20000 de 66076 caracteres]

## 18/12 19:11 · sessao 0df06c3c46cd · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a ultrapassagem na fila e obter a fonte do servidor | onde: x_3_aval.txt:1

leitores:

- **Rota:** `bin/suite.sh:496-549,594-606` consulta disponibilidade, estima espera e escolhe a pista. `bin/suite.sh:665-809` pede, espera e recolhe o resultado.
- **Certificação:** `bin/pista_certifica.sh:48-119` julga as provas do job recebido.
- **Disjuntor:** `bin/disjuntor.py:4035-4040,4234-4239,4260-4300` interpreta comandos de consulta e espera.
- **Impacto:** `bin/suite_impacto_estado.py:26-60` lê recibos. `bin/suite_impacto_mapa.py:449-527` executa a suíte instrumentada da pista3.
- **Painéis:** `x_1_vercodex.py:83-105,248` consulta as pistas. `x_2_vernoc.py:37,44-49,100-101` consome o vercodex.
- **Selos:** `bin/tests/test_suite_rota_pista.sh:58-145`, `bin/tests/test_suite_pouso_na_pista.sh:128-142`, `bin/tests/test_suite_pista_c16.sh:89-163`, `bin/tests/test_acorda.sh:386-401` simulam o servidor.

escritores:

- Servidor das pistas. Deve ser a autoridade sobre admissão, reserva de peso, fila e encerramento dos jobs. Implementação atual [nao verificado]. `x_3_aval.txt:1`, `CLAUDE.md:11-15,26-28`.
- `bin/suite.sh:636,678` publica a referência Git do job e registra o aceite.
- `bin/suite_impacto_mapa.py:504` publica o mapa após execução válida. Escritor operacional de `logs/suites.log` [nao verificado].
- RELATO recebe a medição de duas horas antes e duas depois, conforme `x_3_aval.txt:1`.

DECISOES:

### 1. JA FAZ?

- **Não foi encontrado freio pela soma dos pesos no código da cópia.** Existe teto individual de `--parallel 8`, com valores aceitos de 1 a 8. O servidor efetivo está ausente. `bin/suite.sh:191-204`.
- A rota considera vaga imediata quando `rodando + fila < 2`. O peso do job solicitado, dos jobs em execução e a quantidade de núcleos sequer entram nessa comparação. `bin/suite.sh:499-516`.
- Quando cheia, calcula `D` como a maior duração válida dos últimos cinco jobs terminados. A estimativa é:

  `espera = (soma do restante estimado dos jobs em voo + quantidade na fila × D) / 2`

  O limite é 1.800 segundos ou `--espera`, quando menor. Prioriza vaga na pista3, depois na pista2, ou a menor estimativa admissível. `bin/suite.sh:518-547,553,589-606`.

- Sob admissão por peso, um job de peso 8 em execução pode impedir outro de peso 8 mesmo com uma única suíte rodando. Dois jobs leves podem deixar capacidade para outros, apesar da rota declarar a pista cheia. A divisão fixa por dois também perde o fundamento. `bin/suite.sh:514-546`, `x_3_aval.txt:1`.
- A disponibilidade deve vir do servidor, considerando o peso efetivamente solicitado. A rota precisa consumir essa informação antes de escolher o host. A admissão definitiva precisa ocorrer atomicamente no servidor. `CLAUDE.md:11-15,26-28`.
- Atenção à omissão de `--parallel`. O cliente usa 4 localmente, mas só envia a opção remota quando explicitamente fornecida. O default remoto [nao verificado]. `bin/suite.sh:191,665-668`.

### 2. CONTRATO DO SERVIDOR

O contrato abaixo é o observado pelos consumidores e pelos selos da cópia. A implementação instalada [nao verificado].

| Verbo | Formato e rc exigidos | Consequência da quebra |
|---|---|---|
| `ping` | rc 0. Linha `pista ok <campos> AAAA-MM-DD HH:MM:SS`, com data válida no final. O selo exemplifica `pista ok srv-glpi nucleos=16 2026-11-26 12:00:00`. | Host eliminado da rota. `bin/suite.sh:431-434,501-504`, `bin/tests/test_suite_rota_pista.sh:59`. |
| `estado` | rc 0. Linhas `<id> fim rc=N`, `<id> rodando desde AAAA-MM-DD HH:MM:SS`, `<id> na fila`, ou linhas brancas. ID com dez dígitos, `_` e oito hexadecimais minúsculos. | Qualquer linha não reconhecida torna a pista inelegível. A ordem dos terminados determina as cinco amostras da estimativa. `bin/suite.sh:505-524`. |
| `pede` | `pede <sha-40> [--parallel N] --only <labels...>`. Aceite pela última linha **que casa** exatamente com `<10 dígitos>_<8 primeiros hex do SHA>`. Mesmo rc 255 com ID válido significa aceite. | Sem ID, considera recusa e tenta a outra pista elegível. Com ID, coleta o job aceito. `bin/suite.sh:429,637-678`. |
| `espera` | `espera <id>`, bloqueante, rc da suíte. Recibo conforme detalhamento abaixo. | Recibo ausente, contraditório, incompleto ou rc divergente produz infra 71. `x_4_contrato_pista2.txt:1`, `bin/suite.sh:685-754`. |
| `log` | `log <id> 1000000`, rc 0, log bruto integral do mesmo job e host. | Falha após três tentativas produz infra. Log incompatível impede certificação. `bin/suite.sh:756-797`. |
| `cancela` | Contrato escrito para `cancela <id>` de volta superada da mesma obra. ID inexistente retorna 2, `espera` do cancelado retorna 130. O contrato prevê retirada do ID de `estado`, encerramento do container e limpeza do banco de teste. | Nenhum consumidor dos seis arquivos solicitados depende da resposta textual de `cancela`. Formato textual atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45752`. |

**Recibo de espera.** Forma dos selos e do contrato do cliente:

```text
id=<id> sha=<sha-40> rc=<N> inicio=AAAA-MM-DD HH:MM:SS fim=AAAA-MM-DD HH:MM:SS
imagem=<imagem> pg=<texto> nucleos=<N> oom=<N>
```

- A linha `imagem=` marca publicação do corpo. `Ran ...` e `OK`/`FAILED (...)`, quando presentes no recibo, devem coincidir com o log. Para a estimativa histórica, `inicio` e `fim` precisam ser únicos, válidos e ordenados. `bin/suite.sh:435-461,523-537,725-753,779-785`, `bin/tests/test_suite_rota_pista.sh:75-126`.
- São feitas até três esperas, com intervalo de três segundos. Rc 71 interrompe a coleta. No pouso, uma releitura com rc 255 vazio ou recibo idêntico pode preservar o recibo rc 0 já recolhido. `bin/suite.sh:688-739`.
- O certificador exige exatamente um token de cada chave `id=`, `sha=`, `rc=` e `oom=` no bloco bruto. O cabeçalho deve começar literalmente com `id=<id> sha=<sha> `, com `rc=0` nele. Exige `oom=0`. No recorte também é obrigatório um `oom=0` nas linhas `imagem=`. `bin/pista_certifica.sh:58-79`, `bin/suite.sh:751-753`.

**Log e certificação.**

- Recorte verde exige `Ran N tests in ...`, com N positivo, e `OK` ou `OK (...)`. Vermelho real com `FAILED (`, `Ran` positivo e SHA correto retorna 1. Rc remoto 3 ou 75 vira 1 fora do pouso. `bin/suite.sh:779-809`.
- Pouso preserva as três provas: `AMBIENTE imagem_camadas=<camadas da VM>`, `AMBIENTE sha=<sha pedido>` e run inteiro. Exige também `AMBIENTE job=<id>`, `AMBIENTE argv=<labels da régua e opções permitidas>`, `Found N test(s).` e `Ran N tests in ...`, com `Found − QUARENTENA-PODADO = Ran`. Campos de prova únicos. `bin/pista_certifica.sh:41-111`.
- Opções com valor permitidas no argv são `--settings`, `--parallel`, `-v`, `--verbosity`. As opções sem valor vêm de `_FLAG_SO` e `--noinput`. Rc do certificador 0 certifica, 1 recusa, 2 indica uso ou ambiente. `bin/pista_certifica.sh:26-31,80-119`.
- Vermelho real do pouso não repete em outra pista. Infra de coleta, de identidade ou certificação segue as condições específicas da rota. Pouso sem pista sai 71. `.claude/skills/suite-e-pistas/SKILL.md:18,46`.

**Demais consumidores.**

- `disjuntor.py` não interpreta stdout nem rc remoto. Reconhece literalmente `ssh pista espera` e `ssh pista estado`. Nega espera isolada sem `> arquivo` e a terceira sondagem do mesmo alvo em 600 segundos. A expressão atual nomeia `pista`, deixando `pista3` fora desse reconhecimento específico. `bin/disjuntor.py:4002-4003,4035-4040,4234-4239,4260-4300`, `bin/tests/test_agente_no_modelo.sh:266,279-281,303-304`.
- `suite_impacto_estado.py` exige cinco campos TSV por linha de `logs/suites.log`: `epoch_fim`, `pista3|pista|vm`, `job`, `inteira|recorte`, `0|1`. Deduplica por executor/job. Recibo inválido ou divergente retorna `nao sei`. Também exige `janelas.tsv` com dois timestamps e janelas completas de 24 h. `bin/suite_impacto_estado.py:14-60`, `bin/tests/test_suite_impacto.py:1172-1200`.
- `suite_impacto_mapa.py` exige `HASNER_SHA`, app materializado, `--motivo "pre-opus <OBRA>"`, labels da régua e `--parallel` de 1 a 8, default 4. Só publica mapa com descoberta, cobertura, veredito verde e identidade de fonte válidos. Seu peso também precisa entrar na admissão se executar na pista. Invocação pelo servidor [nao verificado]. `bin/suite_impacto_mapa.py:449-527`.

### 3. PAINÉIS

- **x_1:** consulta `pista` e depois `pista3`, em série, com `ConnectTimeout=8` e prazo de 25 s por comando. `x_1_vercodex.py:83-85`.
- `sh()` devolve apenas stdout, ignora o rc e transforma exceção em string vazia. A ausência de linhas não incrementa `pi_n`. O falso zero aparece expressamente no `pi_n.get('2', 0)` e `pi_n.get('3', 0)` da linha **248**. O denominador `/2` também é fixo. `x_1_vercodex.py:8-12,81-105,248`.
- **Menor cura:** usar duas consultas concorrentes, com resultado individual contendo rc, stdout e condição de timeout. Resposta válida vazia pode representar zero jobs. Falha ou timeout deve render `sem resposta`. Retirar o denominador fixo de vagas e indicar total incompleto quando uma pista falhar. `x_1_vercodex.py:8-12,81-85,248`, `x_3_aval.txt:1`.
- **x_2:** já executa os cinco quadros concorrentemente, com `ThreadPoolExecutor(5)`. Cada um possui timeout de 50 s. Ao exceder o prazo, devolve `ERRO ao rodar ...`. `x_2_vernoc.py:37,44-50,100-101`.

**Os prazos não cabem garantidamente.** Hoje, só as duas consultas podem consumir 50 s. Mesmo paralelas, 25 s de pistas mais os 30 s de `rc_sem_colher.py` chegam a 55 s, sem contar Git, processos locais e filesystem. Mantidos os 25 s individuais, o prazo externo do vercodex precisa superar 55 s mais uma margem medida para o restante. Se os 50 s forem mantidos, será necessário limitar o orçamento total do x_1. `x_1_vercodex.py:8-12,46-49,83-85,237,261`, `x_2_vernoc.py:47`.

### 4. FONTE E VERSÃO

- **Caminho proposto:** `bin/pista.sh`. O nome `pista.sh` já consta no registro do instrumento. O encaixe em `bin/` é decisão técnica. `app/docs/BACKLOG.md:2662-2663`, `.claude/skills/paradas-e-avais/SKILL.md:40-42`.
- **Versão proposta no `ping`:**

  ```text
  pista ok srv-pista3 nucleos=10 versao=<sha256> AAAA-MM-DD HH:MM:SS
  ```

  O campo entra antes da data final, preservando a gramática atual. Acrescentar campos ao `estado` quebraria seu parser estrito. `bin/suite.sh:501-512`.

- A VM compara o `versao=` de cada pista com o resultado de `git show <revisao-implantada>:bin/pista.sh | sha256sum`. O servidor deve informar o digest do código efetivamente executado. Reutiliza `ping`, Git, `sha256sum` e os selos da rota. `bin/suite.sh:501-504`, `bin/recursos.sh:172-174`.
- Conferir **ambas** as instalações separadamente, pois a rota pode encerrar a busca na primeira vaga. Ausência ou divergência do campo impede afirmar que a pista roda a versão do repositório. Caminho de instalação, configuração SSH e versão efetiva [nao verificado]. `bin/suite.sh:594-605`, `x_3_aval.txt:1`.
- A conferência pertence à instalação e à rota. O certificador continua com suas três provas previstas. `.claude/skills/suite-e-pistas/SKILL.md:46`.

### 5. CASOS DE ADMISSÃO, ANTES DO CÓDIGO

Casos segundo `x_3_aval.txt:1` e `CLAUDE.md:39-45`, para pista com dez núcleos.

| Caso | Resposta esperada |
|---|---|
| 8 sozinho | Entra. `0 + 8 = 8 ≤ 10`. |
| 8 em voo + 8 | Aguarda. `16 > 10`. |
| 8 em voo + 2 | Cabe. `10 = 10`, observada a ordem de fila. |
| Job maior que a capacidade | Jamais será admissível. Proposta técnica de recusa imediata sem ID, permitindo à rota tentar outra pista (`bin/suite.sh:637-650`). |
| Pesado na frente, leves atrás | **Lacuna de lei.** Capacidade definida, política de ultrapassagem indefinida. `x_3_aval.txt:1`, `x_4_contrato_pista2.txt:1`. |
| Job morto sem recibo | Comprovado o fim dos executores, liberar o peso e registrar falha terminal pelo escritor canônico. Recibo ausente ou contraditório é infra 71 no cliente. Mecanismo remoto [nao verificado]. `CLAUDE.md:26-28`, `bin/suite.sh:741-748`. |

- A propriedade a provar adversarialmente é `soma dos pesos reservados <= núcleos`, inclusive diante de pedidos simultâneos, cancelamento e morte. `x_3_aval.txt:1`, `CLAUDE.md:22-28`.
- **Pergunta de lei única:** qual ultrapassagem é permitida? A FIFO estrita admite zero ultrapassagens, podendo deixar núcleos ociosos até o pesado caber. A alternativa é admitir leve que caiba, com limite explícito de ultrapassagens e reserva posterior para o pesado. Exemplo contestável de limite: uma ultrapassagem por pesado. O aval estabelece capacidade e o contrato anterior estabelece fila própria, ambos sem definir essa prioridade. `x_3_aval.txt:1`, `x_4_contrato_pista2.txt:1`, `CLAUDE.md:199-203,218-221`.

### 6. ENTRADA-DE-OBRA

As três perguntas são obrigatórias em `CLAUDE.md:233-238`.

- **JA FAZ?** A rota atual decide por quantidade fixa de jobs. A contenção observada demonstra o defeito de capacidade. `bin/suite.sh:514-546`, `x_3_aval.txt:1`.
- **QUANTO AFETA?** Duas suítes de peso 8 em dez núcleos, carga 30, fila de CPU de 29 a 32, 0% ocioso, estado de 32 s na pista3 e 13 s na pista2, falso zero e timeout do NOC. Colaboradores, dias e valores financeiros afetados [nao verificado]. O corte caracteriza bug no caminho de toda obra. `x_3_aval.txt:1`, `CLAUDE.md:24-25,163-165`.
- **CABE NA ORIGEM?** Sim, na admissão do servidor e na representação da resposta pelos painéis. Aviso isolado não resolveria a saturação. `CLAUDE.md:11-15`, `x_3_aval.txt:1`.

**Arquivos previstos e classificação.**

| Arquivo | JUIZ-FECHADA |
|---|---|
| `bin/pista.sh` (proposto), `bin/suite.sh` | Fora da lista atual. |
| `x_1_vercodex.py`, `x_2_vernoc.py` | Caminhos reais de instalação [nao verificado]. |
| `bin/tests/test_suite_rota_pista.sh` | Selo fechado, nomeia `pista_certifica.sh`. `bin/tests/test_suite_rota_pista.sh:15,44,92`. |
| `bin/tests/test_suite_pista_c16.sh`, `bin/tests/test_suite_pouso_na_pista.sh`, `bin/tests/test_acorda.sh` | Selos consumidores da rota a conferir conforme o diff. |
| `bin/pista_certifica.sh`, `bin/disjuntor.py` | Fechados. Preservar contratos evita sua alteração. |
| `app/docs/RELATO.md` | Registro da medida exigida. `x_3_aval.txt:1`. |

A classificação definitiva dos selos considera o conteúdo da base e da cópia, conforme `bin/codex_pergunta.sh:293-303`. Uma alteração em selo fechado segue a cláusula pétrea vigente e depende do pouso da fatia wrapper/disjuntor para construção pelo Codex. `CLAUDE.md:293-305`.

**Sobreposição no BACKLOG.**

- PETREA-CODEX-1212-0945: fatia wrapper, disjuntor e selo aberta. `app/docs/BACKLOG.md:2966`.
- SELOS-LENTOS-CENSO-300: puxada, toca disjuntor e selos pétreos. `app/docs/BACKLOG.md:1528`.
- ESMERIL-DA-FABRICA: registro do job nos lançadores atuais e migração de leitor. Conferir sobreposição antes de alterar a coleta. `app/docs/BACKLOG.md:2965`, `app/docs/PROMPTS.md:3999`.
- ROTA-D-POR-TAMANHO: mesma estimativa de `bin/suite.sh`, aberta, com destino ao runner. `app/docs/BACKLOG.md:2444`.
- TRAVA-MENOS-FILA-COM-SELO: registro antigo aberto, toca `bin/suite.sh` e o selo de motivo. Execução atual [nao verificado]. `app/docs/BACKLOG.md:3322`.
- ROTA-PISTA-PRIMEIRO já pousou em `e4dc3c948`. SUITE-POR-IMPACTO consta pousada em `08928f59b`. `app/docs/PROMPTS.md:3480`, `app/docs/BACKLOG.md:1193`.

**Fechamento da obra:** medir por pista, duas horas antes e duas depois, suítes/hora, duração média, tempo de `estado` e carga. O anexo dá uma fotografia anterior. Séries completas e resultados posteriores [nao verificado]. `x_3_aval.txt:1`.

perguntas de lei: 1

_4488 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
