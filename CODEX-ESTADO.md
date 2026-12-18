# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 20:03** · publicado em **18/12/2026 20:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 20:03 · sessao 19f7d443f1e3 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao entre os servidores antigo e novo e a corrida do cancela | onde: x_3_brief.md:22-23,31

**A. Conferência**

- LEI-AKITA 6 e teto de `parallel 8` conferem. `CLAUDE.md:24-25`, `app/docs/PROMPTS.md:2835`, `bin/suite.sh:201-204`.
- Confirmados o padrão remoto 8, as duas vagas fixas, a divisão por 2 e a varredura integral de `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. x_2 corrigiu essas referências. `x_4_servidor.sh:15-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- Os cinco simuladores de ping e a classificação dos dois selos fechados conferem com `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:59,477` e `bin/tests/test_acorda.sh:386`.
- Horário, núcleos, carga, fila de CPU, memória, tempos, queda do NOC, 5.566 entradas, 1,7 GB, tamanhos e igualdade dos scripts [nao verificado]. Esses números não mudam a decisão.

**B. Escopo**

A divisão em duas voltas, a retenção, a FIFO estrita e a entrega separada dos painéis cabem nos avais. O item dos painéis continua devido. `x_1_aval.txt:1`, `x_7_os_dois_avais.txt:2`, `x_2_texto_da_sessao.md:2-4,7`.

Restam dois furos técnicos:

- **Transição:** um runner antigo já na fila ainda pode adquirir `.trava.2` e iniciar sem respeitar a reserva nova. O brief cobre o antigo em voo, mas precisa garantir a admissão também durante instalação e reversão. `x_5_roda.sh:11-37`, `x_3_brief.md:22-23,30`.
- **Cancela:** existe intervalo entre a última leitura de `rc` e o `docker run`. O cancelamento precisa impedir que o runner lance posteriormente o container cujo peso foi liberado. Falta esse caso adversarial. `x_5_roda.sh:54-63`, `x_3_brief.md:31`.

**C. Lei**

O contrato e o corte fornecidos em x_8 são compatíveis com o rito pétreo e o contrato do cancela. Os dois furos acima exigem correção técnica pela admissão literal e pelo escritor único. `CLAUDE.md:24-32,293-307`, `app/docs/LEIS.md:140,557`, `app/docs/RELATO-ARQUIVO.md:45752`.

**D. Pronto**

Verificável por RED e mutantes, incluindo transição e cancelamento concorrente, soma dos pesos ≤ núcleos, versão instalada nas duas pistas, certificação em 8, painel com timeout individual e as quatro medidas por pista nas duas janelas de 2 h. `x_3_brief.md:20-31`, `x_1_aval.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

## 18/12 20:03 · sessao a24ad9eb4f5a · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao dos executores antigos | onde: x_3_brief.md:23

**A. Conferência**

- A condição da retenção está comprovada. `estado` percorre todo `runs`, com dois processos por entrada terminada ou em voo e um por entrada na fila. `x_4_servidor.sh:35-40`.
- Uma imprecisão permanece. A fila pode interromper a varredura no primeiro antecessor vivo. `x_3_brief.md:24`, `x_5_roda.sh:14-22`.
- Conferem o padrão 8, o teto 8 e as duas vagas atuais. `x_4_servidor.sh:15,23`, `x_5_roda.sh:25-35`, `bin/suite.sh:201-204,514-546`.
- Conferem os cinco pings simulados e a classificação dos dois selos fechados. `bin/codex_pergunta.sh:293-303`, `bin/disjuntor.py:4105-4119`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pista_c16.sh:89`, `bin/tests/test_suite_pouso_na_pista.sh:133`.
- Horários, arquivos copiados, tamanhos, igualdade por diff, 5566 entradas, 1,7 GB e demais medições das pistas [nao verificado]. Isso não muda a decisão, pois a varredura está comprovada.
- O PAREI respondido, o contrato e o corte constam de x_8, em `app/docs/RELATO.md:5,10450` e `app/docs/CORTES.md:361,780`. Presença na árvore viva [nao verificado].

**B. Escopo**

Cabe nos dois avais, inclusive FIFO estrita, retenção sem exclusão e contrato do cancela. O item dos painéis continua devido. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:3`, `app/docs/RELATO-ARQUIVO.md:45752`.

**Bloqueio:** a troca admite jobs antigos em voo, mas executores antigos ainda na fila podem obter `.trava` e iniciar ignorando a nova reserva por peso. Falta exigir a drenagem desses executores na instalação e na reversão, ou provar sua migração segura. `x_3_brief.md:23,30`, `x_5_roda.sh:11-35`.

**C. Lei**

O contrato e o rito pétreo conferem. `app/docs/PISTA.md:174-180`, `app/docs/CORTES.md:709-710`, `CLAUDE.md:293-305`. O bloqueio acima é técnico e compromete a admissão literal do aval. `app/docs/LEIS.md:62,65`.

**D. Pronto**

Verificável pelo selo adversarial previsto, acrescentando a transição com executor antigo enfileirado. Conferir os hashes instalados nas duas pistas, os painéis e as quatro medidas por pista, duas horas antes e depois, registradas no RELATO. `x_3_brief.md:52`, `x_7_os_dois_avais.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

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

_4490 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
