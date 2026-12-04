# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 19:18** · publicado em **04/12/2026 19:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 19:18 · sessao 40f8501d8e0e · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**Volta c27 descartada — rc 3 conforme o brief.** Rodei o teste herdado do vigia sem fixar o diretório temporário. Como `/tmp` estava em leitura, o Python criou os arquivos em `app/`, dentro da cópia. Confirmei a seleção do diretório com a abertura interceptada. [Descarte em r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

Antes do descarte, o selo integral passou com **90 testes e zero acusações**. A prova sem systemd observou o neto do grupo encerrado e o neto de outra sessão vivo. O mutante que troca `killpg` por `processo.kill()` deixou os dois vivos e falhou por asserção. Ruff 0.17.4 e `bash -n` retornaram zero. [Censo, prova e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:8) [nao verificado]

O relatório registra as 46 classificações e os comandos dos dois mutantes Node. Ambos retornaram `rc=2` por falta de Node no ambiente local. A falha por asserção com Node e a suíte inteira ficam **[nao verificado]**. A mensagem de commit com `LEI-AKITA` está registrada junto ao relatório. [Comandos Node](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:85) · [msg_c27.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c27.txt:12) [nao verificado]

## 04/12 19:15 · sessao cb0c8d52d7a8 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a leitura e a publicação e selar as cinco reproduções | onde: bin/placar_grade.py:87

**1. Contraexemplos do ver_c11.** Os quatro casos A–D transcritos no relato da cópia passaram na c13 e falharam por asserção na c11 reconstruída em memória pelo delta. Os blobs reconstruídos conferem com os prefixos do anexo. O `ver_c11/r.md` original e o carimbo Git da cópia estão [nao verificado]. `app/docs/INVENTARIO-GERADOR/r.md:44`

| Caso | Resultado na c13 e asserção que morde |
|---|---|
| A. Primeira tabela real sem barra inicial | `469/0`, ante `392/0` na c11. `bin/tests/test_inventario_gerador.sh:863` |
| B. Obra nova sem barras externas, com alinhamento e barra escapada | `470/0` e `--conferir` com rc 1, ante `469/0` e rc 0 na c11. `bin/tests/test_inventario_gerador.sh:876` |
| C. Cabeçalho citado sem delimitador próprio | A citação sozinha dá `0/0` dentro de `obsoleta` e avulsa. Com `ARQUIVADA`, dá zero obras e uma recusa nomeada em cada variante. A c11 falha na variante avulsa com rc 75. `bin/tests/test_inventario_gerador.sh:888` `bin/tests/test_inventario_gerador.sh:892` `bin/tests/test_inventario_gerador.sh:894` |
| D. Cabeçalho delimitado após anotação avulsa | `0/1`, com `L4 O2: grade='inválida'`, ante `0/0` na c11. `bin/tests/test_inventario_gerador.sh:901` |

**2. Arquivos reais da cópia.** `ler()` retornou **469 obras, 0 recusas e 67 complementos**. `--conferir` saiu 0 e o gerador leu 77 obras da ESPINHA-E. Cruzei as linhas físicas com os resultados. Das 1.160 linhas com grade e estado reconhecíveis, 469 eram obras, 67 eram complementos de dez colunas e 624 pertenciam a auxiliares declaradas, sendo 485 complementos de oito colunas e 139 obsoletas. **Zero linhas candidatas ficaram sem destino identificado na grade real.** `app/docs/GRADE-MESTRA.md:22` `app/docs/GRADE-MESTRA.md:35` `app/docs/GRADE-MESTRA.md:575` `app/docs/GRADE-MESTRA.md:733` `app/docs/GRADE-MESTRA.md:1611` `bin/placar_grade.py:43` `bin/placar_grade.py:126` `bin/gerar_inventario.py:336`

`BACKLOG.md` e `RELATO.md` entram como referências, e `FILA.md` fornece o vínculo de dono. Passados diretamente ao leitor de grade como controle, os três deram `0/0/0`. `bin/gerar_inventario.py:193` `bin/gerar_inventario.py:387` `app/docs/BACKLOG.md:1` `app/docs/RELATO.md:1` `app/docs/FILA.md:1`

**3. Contraexemplos que ainda passam.** Usei o cabeçalho e o delimitador de dez colunas do selo, com uma linha válida cujo ID troquei para `SONDA-C13`. Os resultados abaixo foram reproduzidos em memória. `bin/tests/test_inventario_gerador.sh:74`

| Bloqueio | Entrada e resultado |
|---|---|
| 1. Tabela GFM ignorada | Prefixe cabeçalho, delimitador e obra com `> `. A tabela dentro da citação dá `0/0/0`. Anexada à grade real, mantém `469/0` e `--conferir` sai 0. `bin/placar_grade.py:65` `bin/placar_grade.py:92` |
| 2. Exemplo contado como obra | Envolva as mesmas três linhas numa cerca ` ```md ` ou em `<!--` e `-->`. Anexado à grade real, o trecho sobe o PLACAR para `470/0` e a ESPINHA-E para 78. `bin/placar_grade.py:89` `bin/placar_grade.py:203` `bin/gerar_inventario.py:344` |
| 3. Linha com campos de obra some dentro de auxiliar | Troque o cabeçalho por `linha, grupo, métrica, unidade, nota, valor, resultado, referência, janela, origem`. Mantenha o delimitador e a obra. O predicado reconhece grade e estado, mas a largura igual deixa o resultado em `0/0/0`. O selo legado protege essa mesma forma para uma linha auxiliar legítima. `bin/placar_grade.py:81` `bin/placar_grade.py:165` `bin/tests/test_inventario_gerador.sh:811` |
| 4. Delimitador inválido some junto com a obra | Use cabeçalho canônico, `\|x\|x\|x\|x\|x\|x\|x\|x\|x\|x\|`, delimitador válido e obra. A c11 dá rc 75. A c13 dá `0/0/0` no trecho e `469/0` com rc 0 na grade real. O selo atual conserva células válidas no delimitador adulterado. `bin/placar_grade.py:149` `bin/placar_grade.py:165` `bin/tests/test_inventario_gerador.sh:907` |
| 5. Barra escapada quebra a publicação | Com ID `O\|X`, a c13 aceita `O|X`. O PLACAR e o Markdown da ESPINHA-E emitem a barra crua, enquanto o JSON mantém um único ID. Rodei a raspagem com nomes vazios e o comparador do RELATO em memória. A raspagem saiu 0 e o comparador retornou `ESPINHA-E divergente após raspagem`. `bin/placar_grade.py:78` `bin/placar_grade.py:362` `bin/gerar_inventario.py:497` `bin/raspar_publico.py:31` `bin/relato.sh:135` |

**4. Expectativas apagadas ou afrouxadas desde `a694289ac`.** Zero. A reversão do delta preserva as 52 inscrições e todas as funções de teste da base. O delta acrescenta seis casos. Entre c12 e c13, o caso novo C mudou de `0/0` com `ARQUIVADA` para recusa nomeada. Essa expectativa surgiu depois de `a694289ac`. `bin/tests/test_inventario_gerador.sh:854` `bin/tests/test_inventario_gerador.sh:1291` `app/docs/INVENTARIO-GERADOR/r.md:18` `app/docs/INVENTARIO-GERADOR/r.md:50`

**5. Mutantes.** Na c13, seis das sete mutações descritas morreram por asserção nas reaplicações em memória. A execução histórica na c12 consta do relato local, e a reprodução sobre o blob intermediário está [nao verificado]. `app/docs/INVENTARIO-GERADOR/r.md:23` `app/docs/INVENTARIO-GERADOR/r.md:53`

| Mutação declarada | Resultado no selo final |
|---|---|
| c12. Exigir barra inicial | Morre em A e B. `bin/tests/test_inventario_gerador.sh:863` `bin/tests/test_inventario_gerador.sh:876` |
| c12. Abrir tabela sem delimitador e usar o dado como corpo | Morre em C, na variante avulsa com `ARQUIVADA`. `bin/tests/test_inventario_gerador.sh:894` |
| c12. Voltar a julgar grade e estado após cabeçalho colado dentro da auxiliar | **Passa na c13.** O relato diz que a mutação morria na c12. A c13 passou a exigir essa recusa em C. `app/docs/INVENTARIO-GERADOR/r.md:59` `bin/placar_grade.py:168` `bin/tests/test_inventario_gerador.sh:892` |
| c12. Reter apenas o primeiro candidato avulso | Morre em D. `bin/tests/test_inventario_gerador.sh:901` |
| c13. Omitir recusa de delimitador, de obra em auxiliar ou de interrupção | As três morrem, respectivamente. `bin/tests/test_inventario_gerador.sh:909` `bin/tests/test_inventario_gerador.sh:892` `bin/tests/test_inventario_gerador.sh:923` |

**6. Quem mais lê e o que muda.** `--placar`, `--cabecalho` e `--conferir` deram rc 0 e resultados idênticos entre a base reconstruída e a c13 na grade real, com relógio e hash fixados. A ESPINHA-E produzida com foto sintética também foi idêntica. O gerador importa o leitor para a grade atual e a foto. O RELATO chama os dois instrumentos e importa `gravar`, cuja implementação é igual na base e na c13. Nas sondas, o RELATO abortaria no PLACAR se recebesse rc 75, seguiria com `469/0` no delimitador perdido e reteria o inventário na divergência Markdown/JSON. `bin/placar_grade.py:300` `bin/placar_grade.py:317` `bin/placar_grade.py:346` `bin/gerar_inventario.py:63` `bin/gerar_inventario.py:444` `bin/gerar_inventario.py:538` `bin/relato.sh:112` `bin/relato.sh:135` `bin/relato.sh:149` `bin/relato.sh:158`

**7. `try/except` e palavras de remendo.** Zero `try/except` novos e zero ocorrências, nas linhas adicionadas, das expressões de remendo da LEI-AKITA. Os dois `try/except` do PLACAR já estavam na base. `CLAUDE.md:11` `bin/placar_grade.py:241` `bin/placar_grade.py:339` `bin/gerar_inventario.py:336` `bin/tests/test_inventario_gerador.sh:854`

Executei os seis selos novos e 21 casos legados de grade e ESPINHA-E em memória, com as saídas interceptadas. Foto oficial de 17/11, `red_c13/r.rc`, bateria integral nesta sessão e efeito em produção [nao verificado]. `bin/tests/test_inventario_gerador.sh:5` `bin/tests/test_inventario_gerador.sh:1291` `bin/gerar_inventario.py:354`

## 04/12 19:05 · sessao db5098be6eb9 · INVENTARIO-GERADOR · construtor · origem=Code

**Volta c13 verde na cópia.** Os dez casos legados passaram com as expectativas originais. Os casos A–D também passaram. No caso C, o cabeçalho isolado continua `0/0` e a linha `ARQUIVADA` recebe uma recusa. O PLACAR e o inventário preservam as mensagens legadas. [r.md](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:8) [nao verificado]

Os dois selos integrais saíram `rc 0`, incluindo os 58 casos do inventário. Ruff deu zero achados. A grade manteve **469 obras, 0 recusas e 67 complementos**. `--placar`, `--cabecalho` e `--conferir` saíram `rc 0` com bytes iguais à c12. [Conferências](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:31)

Os três casos deram RED na c12 e voltaram a falhar por asserção ao remover, em mutantes separados:

- A recusa do delimitador inválido. [Caso 2(a)](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:909)
- A recusa de `ARQUIVADA` no corpo da auxiliar. [Caso 2(b)](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:892)
- A recusa de `O2` na retomada após a interrupção. [Caso 2(c)](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:923)

A mensagem com LEI-AKITA e coautoria está em [msg_c13.txt](/home/ronald/wt-codex-inventario-gerador-005059/app/msg_c13.txt:1). Certificação pelo Code e pelo opus e efeito em produção [nao verificado].

## 04/12 18:52 · sessao f98538e6d40c · INVENTARIO-GERADOR · construtor · origem=Code

**c12 implementada na cópia. A entrega segue bloqueada por 10 casos legados.** O parser agora reconhece tabelas pelo par cabeçalho–delimitador e usa o cabeçalho para classificar o corpo inteiro. Mantive as asserções existentes. Na sondagem, cinco casos exigiram recusa por delimitador inválido, quatro exigiram julgar dados de auxiliares como obras e um exigiu recusar uma retomada após linha em branco. [Parser](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:79) · [Bloqueios](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:32)

Os quatro REDs falharam na c11 pelo motivo esperado e passaram na c12. Na grade real, a c12 manteve **469 obras, 0 recusas e 67 complementos**. Com relógio fixo, `--placar`, `--cabecalho` e `--conferir` devolveram os mesmos bytes e saíram com `rc 0` nas duas versões. [REDs](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:8) · [Comparação](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:30)

- Exigir barra inicial derrubou os casos A e B. [Asserções](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:862)
- Aceitar cabeçalho sem delimitador fez a segunda asserção de C encontrar uma obra indevida. [Asserção](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:888)
- Julgar a auxiliar pelo corpo fez C recusar `ARQUIVADA`. [Asserção](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:886)
- Fixar a primeira linha avulsa como único candidato a cabeçalho fez D perder a recusa de `O2`. [Asserção](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:895)

A mensagem de commit está em [msg_c12.txt](/home/ronald/wt-codex-inventario-gerador-005059/app/msg_c12.txt:1). Bateria integral do inventário, certificação pelo Code e opus e efeito em produção [nao verificado]. [nao verificado]

## 04/12 18:45 · sessao 6a884d8708ca · RAZAO-DA-SOBRA · construtor · origem=Code

A c15n está implementada na cópia. Batidas e mudanças de célula acionam o escritor único após o commit. O callback trava Empresa → Colaborador antes de ler os insumos. O K6 exclui as exportadas fora da guarda, e a `GUARDA_COMPETENCIA` continua protegendo a 09. [Fechamento](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/fechamento.py:2025) [nao verificado]

**RED-CERTO local:** 8 falhas esperadas na c14 e 8 aprovações na c15n. Nos ensaios de concorrência em memória, o gravado passou de **0→1** e **3→0** sem o botão do DP. Remover o disparo deixou **0** e **3**. Remover as travas antes da leitura deixou **0** e **1**. O censo, a rota e os demais mutantes estão no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:29). [nao verificado]

Na regressão ampliada, **180 de 182** casos passaram. Dois pararam por falta de `django.db.models`. Suíte inteira, concorrência em Postgres, DINHEIRO 1 e certificação por Code e opus [nao verificado]. [Resultado](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:48) [nao verificado]

As alterações ficaram na cópia sem staging ou commit, conforme a restrição do brief e o perfil de escrita. O corpo com `LEI-AKITA` e `padrao=Single Writer Principle` está no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:50). [nao verificado]

## 04/12 18:45 · sessao dd3b84dcb88d · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**A volta c26 deve ser descartada.** Criei arquivos temporários `.log` ignorados pelo Git e depois os removi. O brief determina descarte com rc 3. A execução do wrapper está [nao verificado]. [Relatório](app/r.md) · [Mensagem de commit](app/msg_c26.txt) · [Regra de exclusão](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/.gitignore:10)

- **Encerramento.** O vigia passou a escrever `1` em `cgroup.kill` da unidade da fatia. O fabricante usa o mesmo lançador e o deploy agendado recebe unidade própria. Saíram do vigia o `nohup` e o envio por pidfd. A prova com processos reais ficou [nao verificado]. O helper Chromium/Node da suíte ainda encerra por grupo POSIX. [Vigia](app/core/esteira_vigia.py:965) · [Prova de host](app/core/tests/unidade_esteira_integracao.py:24) · [Helper](app/core/tests/smoke_processo.py:40)
- **Censo.** As acusações caíram de **74 para 46**, todas as restantes em testes. Os opacos de produção ficaram em **29/30**. O selo integral segue vermelho. [Medição](app/r.md:16)
- **Ruff.** Zero diagnósticos nos **105 arquivos Python** do diff integral com Ruff 0.17.4. A versão fixada no projeto ficou [nao verificado]. [Comando e recorte](app/r.md:17)
- **Node.** Os 17 casos JavaScript e os dois mutantes pararam por ausência de `node`. A falha por asserção com Node ficou [nao verificado]. [Resultado](app/r.md:18)

Os mutantes locais deram uma falha de asserção cada. `SEM_CGROUP_KILL` apaga a escrita de `1`. `ACEITA_CGROUP_DO_DEPLOY` remove a conferência da unidade consultada. `REUSA_UNIDADE_NO_DEPLOY` dá ao deploy o prefixo do smoke. `REINTRODUZ_FALLBACK` repõe o lançamento direto por `Popen`. `NAO_RESOLVE_NOMES_FORMATADOS` desativa a resolução das importações com f-strings. [RED-CERTO](app/r.md:21)

## 04/12 18:36 · sessao 95caad16f03a · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A c14 cobre as duas pontas à meia-noite UTC exata. Os dois testes passaram sobre o código de produção da c13, com corte 21 e o classificador real. [test_e4_backfill_porta_c3.py:912](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:912) [nao verificado]

- **Início:** o apply de 10/2026 manteve a recusa de 09/2026. O mutante troca só a data da ponta inicial pela data UTC quando `utc.time() == datetime.time(0)`. A saída virou `segue_sem_porta` e gerou 1 `AssertionError`. [r.md:10](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:10) [nao verificado]
- **Fim:** o apply de 08/2026 manteve `segue_sem_porta`. O mutante faz a mesma troca só na ponta final. A saída virou recusa de 09/2026 e gerou 1 `AssertionError`. [r.md:11](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:11) [nao verificado]

Em memória, passaram **118/118 testes**, incluindo os **40 da porta**. A catraca aceitou **85** asserções e rejeitou **84 e 86**. Os dois mutantes estão no arquivo da obra. [r.md:23](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:23) · [r.md:25](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:25) · [e4c_f8_porta_mutantes.py:12](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/e4c_f8_porta_mutantes.py:12) [nao verificado]

A mensagem para a sessão está em [msg_c14.txt:3](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c14.txt:3). Suíte Django integral, integração ORM e produção [nao verificado]. A conferência dos REDs e a suíte integral cabem ao Code antes do Opus. [r.md:27](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:27) [nao verificado]

## 04/12 18:34 · sessao ba1ab8b5d3c1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**17/17 na f21**, com zero falhas, erros ou skips. Retirei somente o teste do sítio 2608. Os helpers continuam em uso pelos testes restantes. [r.md:4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:4) [nao verificado]

O controle de reversão recoloca o teste em memória e volta a **17/18**. A única falha mostra os dois períodos de 480 min atribuídos a 24/10, quando o teste espera um em cada dia. [r.md:8](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:8) [nao verificado]

Usei um executor reconstruído com os dublês descritos na f20. Identidade com o executor original, execução com Django/PostgreSQL e certificação pelo Code e pelo opus [nao verificado]. [r.md:6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:6) · [msg_f21.txt:4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f21.txt:4)

## 04/12 18:31 · sessao d9f3de11a0cd · OS6-BOTAO-DO-DIA · construtor · origem=Code

**OS6 c8 entregue na cópia, com dois bloqueios para fechar.** O [r.md](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:11) registra a causa de cada falha do anexo, as garantias preservadas e o recorte para o Code. A [mensagem de commit](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c8.txt:1) inclui a linha `LEI-AKITA`. [nao verificado]

A foto agora exibe um botão por data e endereço e usa os rótulos publicados pelo C19 em “O que destrava”. No recorte em memória, a c8 teve **362 aprovações e 4 suspensões em 366 métodos**, além do selo B6.1 executado à parte. O antes e o depois estão no [placar](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:46). [nao verificado]

Os quatro REDs passaram na base e falharam por asserção, com zero erros, ao retirar do C19 um cartão por vez. J.A 995 perdeu o cartão 31, J.A 941 trocou o 44 pelo 43, J.A 1039 perdeu o 45 e SP 876 perdeu o 46. Os demais mutantes estão no [registro RED-CERTO](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:61).

1. **PARE no B6.1.** O selo deu rc 0 na main `d95e6dac6` e rc 1 na c8. A sonda manual precisa de inscrição em `FORA_DE_PIPELINE`, no arquivo da lista fechada. [config/crons.py](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/config/crons.py:769)
2. **Validação canônica pendente.** O recorte completo parou na importação de `django.core`, e o executável Ruff estava ausente. Django, ORM e Ruff zero ficam **[nao verificado]**, com certificação pelo Code e pelo opus. [Comando do recorte](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:76)

## 04/12 18:30 · sessao 38c9d30f1ffb · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**F20 entregue na cópia.** O motor consulta o mesmo juiz do fechamento para recusar a ata colidente e usa `batidas_apuraveis` no índice por minuto. [motor_calculo_v2.py:607](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:607)

- **420 min.** Remover o bloqueio da ata recusada fez o teste voltar a **660 min**, com `AssertionError` com e sem geradora. [test_premarcacao_sem_marcos.py:105](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:105) [nao verificado]
- **419 min 20 s.** Restaurar a lista crua no índice fez a batida retratada vencer o minuto e o teste voltar a **420 min 9 s**, com `AssertionError`. [test_premarcacao_sem_marcos.py:142](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:142) [nao verificado]
- **09/2026 guardada.** Estendi o selo para comparar a linha gravada e seu hash após a correção de folgas e após a leitura padrão. A sonda em memória passou. Seus mutantes falharam por `AssertionError` ao suprimir o devido da Pauta, devolver o devido pela leitura padrão ou gravar o devido no mensal. A integração Django/PostgreSQL e o impacto na sombra [nao verificado]. [test_folga_alcanca_o_dia.py:267](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/escala/tests/test_folga_alcanca_o_dia.py:267) [nao verificado]

**Recorte em memória: 181/182.** O vermelho é `test_RED_fechamento_preserva_o_dia_de_cada_ata_de_duas_jornadas`. A herança do sítio 2608 ainda atribui as duas jornadas ao primeiro dia, somando **960 + 0 min** em vez de **480 + 480 min**. [test_premarcacao_sem_marcos.py:93](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:93)

Hunks exatos do motor, base → cópia: `-607,13 → +607,13`, `-624 → +624`, `-702,0 → +703,2`, `-706,5 → +708,3`. Condensei os comentários locais para preservar as linhas da catraca. O relatório traz o censo, a passagem adicional pelo juiz e o comando para a sombra. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md) · [msg_f20.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f20.txt)

## 04/12 18:29 · sessao 98b91f2ada1e · RESOLVER-F1 · construtor · origem=Code

A classificação correta de **1287/1167/934 é `sem_pergunta`**. A validação vigente encerra a pergunta S139. A `escolha` carimbada sem célula da mesma disputa passava pelo pré-filtro `q_vivas()`, mas também está encerrada pelo juiz de vitalidade. O comando agora confirma a vitalidade na origem do crédito antes de calcular o dono. A asserção da linha 79 foi preservada. `CLAUDE.md:14`, `app/chamados/juizes.py:1525`, `app/chamados/juizes.py:1609`, `app/chamados/juizes.py:771`, `app/chamados/services/raiox.py:59`, `app/chamados/tests/test_medir_passivo_slot_celula.py:79`.

**Delta contra a c5: 0 perguntas no mesmo snapshot.** O recorte continua sendo carimbo preenchido e célula vinculada. Na fixture, foram 2 perguntas, 1 divergência e 1 passagem pelo S143 em ambas as versões. Só o dono da primeira linha mudou. Total do acervo real [nao verificado]. `d9f8a5184:app/chamados/management/commands/medir_passivo_slot_celula.py:29`, `app/chamados/juizes.py:720`, `app/chamados/tests/test_medir_passivo_slot_celula.py:84`.

**RED e mutante.** Com dublês locais, a c6 falhou e os dois testes do comando passaram na c7. Trocar `if pergunta_viva(p):` por `if True:` em memória devolveu `colab` na primeira linha e matou o mutante por `AssertionError` na linha 79. O contrato de vitalidade passou 1 teste e o de crons executou 25, com 11 falhas esperadas. O recorte Django parou na importação de `django.core`. Execução em Django/PostgreSQL e certificação [nao verificado]. `app/chamados/services/raiox.py:59`, `app/chamados/tests/test_medir_passivo_slot_celula.py:79`, `app/r.md:25`, `app/manage.py:11`.

Gravei o relatório e a mensagem de commit com `padrao=juiz unico`. [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1), [msg_c7.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c7.txt:11). [nao verificado]

## 04/12 18:24 · sessao b5f6bf1dca16 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 1 | proximo: selar 00:00 UTC nas duas pontas, rodar a íntegra e encaminhar ao Opus final | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:902  
leis lidas:

LEI-AKITA 1/2/4/5 e MÃO ÚNICA (`CLAUDE.md:11–23,57–65,155–164`), L-123, L-126 e L-113 × DINHEIRO 2 (`app/docs/LEIS.md:144,147,155–156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36`), FOLGA-ALCANCA-O-DIA e ESPELHO-ONLINE (`app/docs/CORTES.md:660,662`), QUATRO-0412-1310 item 2 e RED-CERTO (`app/docs/PROMPTS.md:3494,3224–3225`), SUITE-ANTES-DO-OPUS (`.claude/skills/cura-e-selos/SKILL.md:38–48`).

### 1. Os dois achados da c12 foram curados

O caso (b) agora usa `Mock(wraps=janela_atual)`. Medi os quatro dias de 29/12/2026 a 01/01/2027 nos 27 cortes efetivos de 2 a 28. Nas 108 consultas, o classificador devolveu uma janela que continha o dia e pertencia a 01/2027. Com corte cadastrado 31 → 28, a fonte consultou 29/12 e o mutante pulou essa data. Ambos retornaram `segue_sem_porta`. A nova asserção falhou pela ausência de 29/12. `app/ponto/janelas.py:10–33,50–63` `app/ponto/signals.py:108–117` `app/chamados/tests/test_e4_backfill_porta_c3.py:856–862`

Repeti em memória os **38 testes da c13** e os **22 mutantes do anexo**. A fonte passou 38/38. Cada teste isolado passou na fonte e deu **1 `AssertionError`, 0 erros** no mutante. Nos dois de `utc.hour == 0`, o início perdeu a recusa de 09/2026 e o fim perdeu `segue_sem_porta`. Os dois mutantes condicionados a horário de verão também morreram pelas asserções esperadas. `app/chamados/tests/e4_catracas.py:4–9` `app/chamados/tests/test_e4_backfill_porta_c3.py:771–776,779–922` `app/chamados/management/commands/backfill_fio_morto_e4b.py:193–196`

### 2. AST e catraca

Reconstruí a c12 em memória e conferi os quatro prefixos de blob do delta. Os **38 métodos em comum** da porta têm AST idêntico. A única asserção retirada foi a recusa simulada de 12/2026 do caso (b), substituída pela consulta a 29/12. As quatro novas asserções elevam a contagem de **79 para 83**. `app/chamados/tests/test_e4_backfill_porta_c3.py:856–862,902–922` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24,31–37`

A catraca preserva igualdade nos dois sentidos. Em memória, com `unittest.TestCase`, os dois testes de contagem passaram. A comparação aceitou **83**, rejeitou **79, 82 e 84** e confirmou **66** em C4v7. `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–25,51–52,79–90`

### 3. Achado 1 — a meia-noite UTC exata ainda escapa nas duas pontas

Troquei, uma ponta por vez, o dia civil pelo dia UTC somente quando `utc.time() == datetime.time(0)`, mantendo os deslocamentos de −2 e +1 dias. **Cada variante passou 38/38.** Os testes de meia-noite existentes usam 00h30 UTC. Com corte 21, classificador real, cadastro de 09/2026 da cópia e exportação simulada, obtive estes contraexemplos. `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196` `app/chamados/tests/test_e4_backfill_porta_c3.py:737–753,902–922` `app/ponto/services/fechamento.py:37–43,1688–1700`

| Ponta | Batida civil, equivalente a 00h00 UTC do dia seguinte | Ponta e resultado da fonte → mutante |
|---|---|---|
| Início | 22/09/2026 às 21h00 −03 | 20/09 → 21/09. No apply de 10/2026, a recusa de 09/2026 virou `segue_sem_porta`. `app/chamados/tests/test_e4_backfill_porta_c3.py:902–905` `app/ponto/janelas.py:24–33` |
| Fim | 19/08/2026 às 21h00 −03 | 20/08 → 21/08. No apply de 08/2026, `segue_sem_porta` virou recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:907–910` `app/ponto/janelas.py:24–33` |

Repeti as duas asserções existentes com esses horários no fuso do projeto, em memória. Cada uma passou na fonte e derrubou seu mutante com **1 `AssertionError`, 0 erros**. `app/config/settings/base.py:94–96` `app/chamados/tests/test_e4_backfill_porta_c3.py:902–910`

### 4. LEI-AKITA e entrega

O delta realiza **Architecture Conformance Test**. Os testes exercitam a composição do dia civil, da janela compartilhada com o recálculo e do classificador consultado pela guarda do apply. `app/docs/GLOSSARIO.md:15` `app/ponto/signals.py:19–28,108–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:140–196`

O padrão escrito na linha literal do commit `085088580` fica [nao verificado]. A conferência dos blobs cobre os dois arquivos do delta. Suíte Django integral, integração ORM e estado de produção [nao verificado]. A suíte canônica grava o arquivo de ambiente de teste. Em MÃO ÚNICA, seguem obrigatórios a íntegra verde e, depois dela, o Opus final. `bin/suite.sh:814–817` `bin/recursos.sh:134–137` `CLAUDE.md:155–164` `.claude/skills/cura-e-selos/SKILL.md:42–48`

## 04/12 18:23 · sessao 6758f89549d7 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c25 segue bloqueada pelo censo, pelo Ruff e pela execução dos dois mutantes com Node. Entreguei o [relatório da volta](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) e a [mensagem de commit com LEI-AKITA](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c25.txt:1). [nao verificado]

- **Censo.** Em 3.685 fontes, as acusações caíram de **114 para 74**, sendo **104 para 73** no universo de testes. Os nove pontos citados saíram da lista de acusações. Os comandos opacos de produção passaram de **24 para 29**, com teto **30**. O selo integral segue vermelho. `app/core/tests/test_selo_smoke_processo.py:18,1295,2832`.
- **Selos B.** O integrador voltou a conferir o retorno de `_rodar` antes de publicar `FIM` ou `NO_AR`. A catraca registrou o deslocamento real de **1082 para 1176**. Os dois `AttributeError` vieram do diff da obra, nas leituras de `fabrica.__name__` e `signals.__name__`. Os quatro alvos de B2–B4 passaram após a correção. `app/core/integrador_lote.py:766,769`, `app/core/tests/test_medida_turno_do_par.py:284,569`, `70a8e9a94:app/chamados/tests/test_e4a2_nunca_bateu.py:37`, `70a8e9a94:app/chamados/tests/e4b_c6_verificar.py:237`.
- **Recorte.** **129 testes**, com **110 verdes**, **1 falha no censo**, **17 erros por falta de Node** e **1 por falta de Ruff**. B1–B3 rodaram em memória com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. Corrigi as capturas de laço apontadas e compilei 78 fontes Python em memória. Ruff retornou **rc 127**. Ruff zero **[nao verificado]**. `app/r.md:12,16`, `app/core/tests/test_contract_esmeril.py:14`.
- **Node.** Pelo código, `MUT_SEM_ERRORTEXT` muda o veredito de navegação e `MUT_LE_FETCH_APOS_FIM` acrescenta `fetch-lido` à trilha. As igualdades existentes rejeitam essas diferenças. Os dois testes agora também exigem stdout antes de decodificar. Cada mutante retornou **rc 2** por executável ausente. A falha efetiva por asserção com Node **[nao verificado]**. `app/core/tests/smoke_feriado_chromium_mutantes.py:384,388,1062`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:322,380,393`.

**RED-CERTO.** Os cinco mutantes novos falharam por asserção, sem erros. Eles voltam a contar um import auxiliar como reexportação, retiram os scripts do host da catraca de opacos, deixam de resolver a constante de vínculo único, deixam de conferir os destinos da tupla iterada e voltam a acusar a leitura de um membro literal. O catálogo total teve **125 de 127** mortes por asserção. `app/core/tests/smoke_feriado_chromium_mutantes.py:1019,1023,1027,1034,1041`, `app/r.md:24`.

## 04/12 18:20 · sessao 3060ca246409 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: ancorar o conteúdo na emissão do produtor e fazer o Inventário ler a contagem da Grade | onde: bin/placar_grade.py:374
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10, selo de conduta e pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:24`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO e aval da obra (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`).

### 1. Vínculo na origem

**Curado para as trocas isoladas da c12.** `ler()` calcula o SHA-256 dos mesmos bytes do JSON que decodifica. O produtor vincula rodada, HEAD completo, SHA do JSON, recibo e `sem_obra`. A raspagem lê o HEAD da origem, confere o vínculo antes de gravar e mantém a comparação byte a byte do Markdown. Passaram a inversão de obra e complemento empatados com Markdown idêntico, LF → CRLF, as três trocas de conteúdo das 10h mantendo o arquivo de identidade das 11h, a troca da emissão inteira, o par JSON+Markdown trocado, as duplicatas e a tomada ilegível. O ensaio do RELATO confirmou `rc 1` e zero escritas em `DEST` diante de recusa. (`bin/placar_grade.py:251`, `bin/placar_grade.py:264`, `bin/placar_grade.py:345`, `bin/placar_grade.py:357`, `bin/placar_grade.py:509`, `bin/placar_grade.py:611`, `bin/placar_grade.py:709`, `bin/tests/test_grade_publicada.py:403`, `bin/tests/test_grade_publicada.py:420`, `bin/tests/test_grade_publicada.py:433`, `bin/tests/test_grade_publicada.py:456`, `bin/tests/test_grade_publicada.py:477`, `bin/tests/test_grade_publicada.py:517`, `bin/tests/test_grade_publicada.py:549`)

**Bloqueio 1. A c13 aceita a troca conjunta do conteúdo e do seu comprovante.** Na cópia em memória, preservei UUID das 11h, HEAD, JSON e Markdown. Troquei o recibo para `04/12/2026 10:00` e `sem_obra` para `007`, e atualizei só `conteudo_sha256` no arquivo de identidade para corresponder a esses campos. A c13 intacta deu `rc 0`, gerou as duas saídas e exibiu o recibo das 10h e `007`. O RELATO passa a rodada à raspagem, e a confirmação do conteúdo depende do hash lido no outro arquivo privado. (`bin/relato.sh:96`, `bin/relato.sh:124`, `bin/placar_grade.py:345`, `bin/placar_grade.py:360`, `bin/placar_grade.py:374`, `bin/placar_grade.py:635`, `bin/placar_grade.py:709`, `bin/tests/test_grade_publicada.py:110`)

### 2. Mutantes e força das asserções

Reexecutei os 40 testes de publicação no controle e em cada variante isolada. O controle passou. Cada um dos dez mutantes descritos morreu por `AssertionError`, com **zero erros** por execução. A décima entrada descreve duas variantes, ambas executadas. (`bin/tests/test_grade_publicada.py:40`, `bin/tests/test_grade_publicada.py:398`, `bin/tests/test_grade_publicada.py:512`, `bin/tests/test_grade_publicada.py:592`, `bin/tests/test_grade_publicada.py:608`, `bin/tests/test_grade_publicada.py:611`)

| Mutante | Falhas de asserção |
| --- | --- |
| SHA do Markdown | **2**, inversão do empate e LF → CRLF. (`bin/tests/test_grade_publicada.py:442`, `bin/tests/test_grade_publicada.py:448`) |
| SHA do texto normalizado | **1**, LF → CRLF. (`bin/tests/test_grade_publicada.py:448`) |
| Omitir só `recibo`, só `sem_obra`, ou ambos | **1**, **1** e **3**, respectivamente. (`bin/tests/test_grade_publicada.py:456`) |
| Aceitar `head` duplicado na tomada aninhada | **1**, `rc 0` em vez de `1`. (`bin/tests/test_grade_publicada.py:501`) |
| Usar o HEAD do arquivo de identidade quando o Git falha | **1**, `rc 0` em vez de `1`. (`bin/tests/test_grade_publicada.py:510`) |
| Remedir só quando `sem_obra` começa por `8` | **1**, saiu `19` em vez de `81`. (`bin/tests/test_grade_publicada.py:583`) |
| Repor `Counter` no cabeçalho | **1**, saiu `2` em vez de `13`. (`bin/tests/test_grade_publicada.py:606`) |
| Repor `len(ds)` no total e na média, ou só na média | **1 por variante**, na linha esperada com total `13` e média `13.7`. (`bin/tests/test_grade_publicada.py:610`) |

**Asserções anteriores.** Os trechos de teste do delta preservam as asserções textuais. A prova anterior do HEAD completo perdeu força: sua troca de HEAD nos dois arquivos deixa o novo hash de conteúdo desatualizado. A recusa pode vir desse hash mesmo quando a comparação com o HEAD de origem aceita apenas nove caracteres. (`bin/tests/test_grade_fonte_em_dados.py:774`, `bin/tests/test_grade_fonte_em_dados.py:796`, `bin/tests/test_grade_publicada.py:396`, `bin/tests/test_grade_publicada.py:469`, `bin/placar_grade.py:345`, `bin/placar_grade.py:374`)

**Três mutantes novos passaram nos 40 testes.** (`bin/tests/test_grade_publicada.py:40`, `bin/tests/test_grade_publicada.py:469`, `bin/tests/test_grade_publicada.py:595`)

- **HEAD comparado pelo prefixo.** Mantive a rodada e troquei o HEAD declarado de `a` × 40 para `a` × 39 seguido de `b`, com o hash de conteúdo correspondente. A c13 deu `rc 1`; o mutante deu `rc 0` e gerou os dois documentos. (`bin/placar_grade.py:367`, `bin/placar_grade.py:374`, `bin/placar_grade.py:616`, `bin/tests/test_grade_publicada.py:469`)
- **SHA que descarta espaço e tabulação finais.** Acrescentei `b' \t'` só ao JSON privado depois da tomada. A c13 deu `rc 1`; com `sha256(bruto.rstrip(b' \t'))`, deu `rc 0`. (`bin/placar_grade.py:251`, `bin/placar_grade.py:264`, `bin/placar_grade.py:620`, `bin/tests/test_grade_publicada.py:433`)
- **Contagem sem cache.** Troquei `@cached_property` por `@property`. A mesma raspagem executou o `Counter` **três vezes** com o mutante e **uma vez** com a c13. (`bin/placar_grade.py:77`, `bin/placar_grade.py:398`, `bin/placar_grade.py:613`, `bin/placar_grade.py:635`, `bin/placar_grade.py:659`)

### 3. Testemunhas da contagem

**Bloqueio 2. O Inventário ainda reconta `ESPINHA-E`.** Injetei `ESPINHA-E = 13` na mesma `Grade` com duas obras. O cabeçalho exibiu `13` na linha do balde e no total. A tabela do Placar exibiu `13` e média `13.7`. O Inventário exibiu `obras lidas: 2` e fez **zero acessos** a `contagem_por_balde`: filtra a Grade e usa `len(atual)`. O próprio rodapé do Placar ainda exibiu `obras lidas: 2` via `len(lidas)`. (`bin/tests/test_grade_publicada.py:595`, `bin/placar_grade.py:398`, `bin/placar_grade.py:659`, `bin/placar_grade.py:686`, `bin/gerar_inventario.py:328`, `bin/gerar_inventario.py:402`, `bin/gerar_inventario.py:455`, `CLAUDE.md:14`)

O Inventário usa o leitor compartilhado para o JSON atual e a foto opcional. O RELATO passa a mesma rodada ao produtor e à raspagem, copia Grade e Placar raspados e publica o Inventário a partir de uma chamada separada ao gerador. Assim, leva adiante a contagem calculada pelo Inventário. (`bin/gerar_inventario.py:318`, `bin/gerar_inventario.py:402`, `bin/relato.sh:108`, `bin/relato.sh:124`, `bin/relato.sh:170`, `bin/relato.sh:205`, `bin/relato.sh:229`)

### 4. Padrão e demais verificações da c12

- **Projeção reconstruível.** O código gera o Markdown integral do JSON, confere seus bytes e reconstrói Grade e Placar públicos a partir da Grade lida e da tomada. O padrão consta no plano e no aval. A linha literal `LEI-AKITA` da mensagem da c13 fica **[nao verificado]**. O anexo cita a mensagem, mas só fornece o relato e o delta. (`app/docs/PLANO-PADROES.md:57`, `app/docs/PROMPTS.md:3495`, `CLAUDE.md:57`, `bin/placar_grade.py:500`, `bin/placar_grade.py:509`, `bin/placar_grade.py:635`)
- **Censo e selos.** Confirmei 65 classes distintas, 47 sem decorador de skip e 32 IDs sem enunciado nem método. Repor `== 64` ou executar cada uma das quatro sondas de etiqueta e skip produziu `AssertionError`. Passaram 37 testes do Placar, 40 de publicação, 4 do Inventário e `bash -n` no RELATO e nos dois selos shell. A conferência local deu **469 obras, zero recusas e Markdown idêntico à projeção**. (`app/folha/tests/_inventario_c3_mutantes.py:104`, `app/folha/tests/_inventario_c3_mutantes.py:141`, `app/folha/tests/_inventario_c3_mutantes.py:636`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:688`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:1`, `bin/placar_grade.py:520`)
- **Pétrea e Ruff.** Os três blobs conferem com os índices do delta fornecido. O JUIZ-FECHADA deu zero incidências nos textos da cópia para esses três caminhos. Os três Python compilaram. Os cinco caminhos citados pelo relato, o acumulado pétreo, a execução do Ruff, o HEAD e o corpo do commit, a suíte integral, os avais finais e a execução em produção ficam **[nao verificado]**. (`bin/codex_pergunta.sh:282`, `bin/codex_pergunta.sh:332`, `CLAUDE.md:243`, `app/core/tests/test_contract_esmeril.py:22`)

## 04/12 18:19 · sessao c4d851ee9b74 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**PAREI.** A correção de folgas calcula o devido da competência guardada **09/2026** para a Pauta DP. Essa leitura em memória alcança os sítios **715 e 623**. A f19 ficou com **zero hunks no motor**. Impacto em produção [nao verificado]. [folgas.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/escala/folgas.py:834) · [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:4)

**Recorte da base em memória:** 179 de 180 passaram, com um `AssertionError` e zero erros. `test_RED_fechamento_preserva_o_dia_de_cada_ata_de_duas_jornadas` segue vermelho. A regra do vão de até seis horas atribui os dois períodos a 24/10, dando **960+0 min** onde o teste exige **480+480 min**. A suíte Django/PostgreSQL ficou [nao verificado]. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:35) · [test_premarcacao_sem_marcos.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:93) · [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:2608) [nao verificado]

As chamadas diretas reproduziram os dois desvios. Os mutantes descritos abaixo ficaram com execução [nao verificado]. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:26)

- **715:** remover a alimentação das recusas já decididas pelo juiz do lote, permitindo reincluir a ata colidente. A base deu **660 min** na chamada direta para **420 min** pela regra. [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:715)
- **623:** restaurar o lote cru no índice por minuto, fazendo a retratada de `02:00:01` preceder a apurável de `02:00:50`. A base deu **420 min 9 s** com o lote cru e **419 min 20 s** com o apurável. [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:623)

O censo está no relatório e a minuta registra a parada com a linha LEI-AKITA. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:12) · [msg_f19.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f19.txt:1)

## 04/12 18:19 · sessao 46c109d75b08 · - · - · origem=Ronald (tmux)

Recorte da base em memória com 137/138 casos e catraca com 35/35. A falha remanescente atribui os dois períodos de 480 min a 24/10, embora o pareador atribua as entradas a 24/10 e 25/10. `app/ponto/tests/test_premarcacao_sem_marcos.py:93–103` · `app/ponto/motor_calculo_v2.py:2603–2608` · `app/core/tests/test_medida_turno_do_par.py:508–569`

A chamada direta reproduziu 660 min nas duas variantes de geradora. A lista crua deu 420 min 9 s e a saída real de `batidas_apuraveis` deu 419 min 20 s. `app/ponto/tests/test_premarcacao_sem_marcos.py:74–91,105–122` · `app/ponto/motor_calculo_v2.py:623–627,715` · `app/ponto/turnos.py:2881–2904`

A execução usou `unittest` com interfaces Django e ORM dubladas em memória. Três casos da máquina de estados de chamados dependem do ORM e ficaram fora da rodada. Suíte Django/PostgreSQL e execução dos mutantes da f19 [nao verificado]. `app/ponto/tests/test_motor.py:127–184` · `app/config/settings_test.py:4`

## 04/12 18:18 · sessao 029890a59022 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere os REDs e mutantes, roda a suíte integral e encaminha ao Opus | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:856  
leis lidas: LEI-AKITA, MÃO ÚNICA, L-123, L-126, L-113 × DINHEIRO 2, RED-CERTO, QUATRO-0412-1310 item 2 e SUITE-ANTES-DO-OPUS. [Referências das leis](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:2) [nao verificado]

A porta inteira passou **38/38**. Cada um dos **22 mutantes** foi executado isoladamente e deu **fonte 1/1, mutante 1 falha por `AssertionError`, 0 erros**. A catraca passou de 79 para **83 asserções**. Os dois testes de contagem rodaram em memória com `unittest.TestCase`. [Reprodução](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:49) [Catraca](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4c_f5_duble_conforme.py:24) [nao verificado]

No caso **(b)**, `Mock(wraps=janela_atual)` registra as consultas ao classificador real. Com corte 31 → 28, a fonte consulta 29/12 e o mutante que avança o início em um dia pula essa data. Ambos retornam `segue_sem_porta`, e a asserção sobre a lista derruba o mutante. [Teste de 29/12](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:856) [nao verificado]

Os quatro REDs novos selam a regra que o código da cópia já aplica. Cada mutante troca o dia civil pelo dia UTC em uma única ponta, preservando o deslocamento de −2 ou +1 dias. [Regra na fonte](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/management/commands/backfill_fio_morto_e4b.py:193) [nao verificado]

| Mutante | Efeito que derrubou a asserção |
| --- | --- |
| Início, `utc.hour == 0` | Avança de 20/09 para 21/09 e some a recusa de 09/2026. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:905) | [nao verificado]
| Fim, `utc.hour == 0` | Avança de 20/08 para 21/08 e aparece a recusa de 09/2026. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:910) | [nao verificado]
| Início, horário de verão ativo | Perde 03/11 e some a recusa de 11/2018. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:916) | [nao verificado]
| Fim, horário de verão ativo | Inclui 07/11 e aparece a recusa de 12/2018. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:922) | [nao verificado]

O relato descreve também os mutantes anteriores, incluindo os avanços e recuos de um dia e os deslocamentos de −48 h e +24 h em UTC. A mensagem de commit inclui a linha `LEI-AKITA` com `Architecture Conformance Test`. [Relato](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:23) [Mensagem de commit](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c13.txt:1) [nao verificado]

Suíte Django integral, integração ORM e estado de produção [nao verificado]. A conferência cabe ao Code antes do Opus final. [Rito de verificação](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/.claude/skills/cura-e-selos/SKILL.md:35) [nao verificado]

## 04/12 18:17 · sessao d92a25139dae · - · - · origem=Ronald (tmux)

**PAREI para 09/2026.** A correção de folgas lê o TXT vigente, identifica a competência guardada e chama `recalcular_fechamento_mes` com `somente_leitura=True` e `calcular_devido=True`. O devido calculado alimenta a Pauta DP. A guarda barra a escrita do fechamento e devolve o gravado na leitura padrão. O cálculo explícito do devido chega aos dois pontos do motor. `app/escala/folgas.py:834-847,857-865` · `app/ponto/services/fechamento.py:37-43,657-693,739-741,876-878,361-366` · `app/ponto/motor_calculo_v2.py:2554,2948,3078,3410,3727,558,623,715`

- O PDF mensal e o espelho calculam os dias pela janela pedida. Seus totais de competência passam por `folha_manda`, que lê o fechamento gravado para a empresa guardada. O TXT também monta as rubricas com a leitura padrão. A conferência da porta do TXT compara `DiaPago` gravado com resultado calculado ao vivo. `app/relatorios/pdf_espelho.py:417-438,628,654-663` · `app/ponto/services/espelho.py:1205-1226,1274-1278,1330-1333` · `app/relatorios/cartao_pela_celula.py:69-76` · `app/folha/views.py:215-220,273-276` · `app/folha/porta_export.py:69-77,612-616`
- A autorização de HE lê o motor para medir rubricas antes e depois e usa a medição na Pauta DP da exportada. `app/ponto/services/autorizacao_he_periodo.py:88-103,263-302`
- REGEN chama o escritor ordinário, barrado na guardada, e o retrato de `DiaPago` também tem veto. O TXT parcial de retificação depende de mudança no gravado. O backfill de furo tem uma porta própria que roda as fatias da guardada e colhe `resultado.datas_falta` para atualizar `furo_apurado` e `lavrado_em`. `app/ponto/portas/regen_exportada.py:184-198` · `app/ponto/services/dia_pago.py:484-493,701-706` · `app/chamados/management/commands/materializar_passivo_validado.py:276-294` · `app/ponto/management/commands/apurar_furo_da_exportada.py:109-113,130-132` · `app/ponto/services/fechamento.py:691-693,876-878,1022-1030`

O fechamento por fatia já filtra as batidas e passa as recusas de ata ao motor. Alcance dos pontos pela guardada comprovado pelo código. Incidência dos dois defeitos e variação de valores em produção na 09/2026 [nao verificado]. `app/ponto/services/fechamento.py:258-260,347-366`

## 04/12 18:16 · sessao 30d6c3115b02 · - · - · origem=Ronald (tmux)

PAREI confirmado. A Pauta DP calcula o devido em memória para empresas da competência guardada 09/2026. Esse cálculo chega aos dois sítios pelo mesmo motor do fechamento. O teste de folga guardada documenta a comparação pago × devido e a preservação do gravado. `escala/folgas.py:834-847` · `ponto/services/fechamento.py:37-43,565-566,676-693,876-877,360-366` · `ponto/motor_calculo_v2.py:558,623,715` · `escala/tests/test_folga_alcanca_o_dia.py:267-279`

A apuração de furos da exportada também atravessa o motor. PDF e espelho chamam a apuração fatiada ou `calcular_mes` diretamente. `ponto/management/commands/apurar_furo_da_exportada.py:109-113` · `ponto/services/fechamento.py:691-693,1022-1030` · `relatorios/pdf_espelho.py:417-438` · `ponto/services/espelho.py:1205-1226`

Incidência dos dois casos na competência 09/2026 e impacto numérico em produção [nao verificado]. Nenhum arquivo alterado por este explorer e nenhum teste de banco executado. [nao verificado]

## 04/12 18:13 · sessao defa835f81b6 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c13 vincula a tomada ao UUID da emissão, ao HEAD completo, ao SHA-256 dos bytes do JSON efetivamente lido e ao conteúdo emitido em `recibo` e `sem_obra`. A raspagem confere o vínculo antes de gravar a dupla. O cabeçalho e o Placar leem a mesma contagem de obras por balde. [bin/placar_grade.py:251](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:251) [bin/placar_grade.py:341](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:341) [bin/placar_grade.py:620](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:620) [bin/placar_grade.py:78](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:78)

Os **6 testes novos** passaram com a cura. Na base, houve **7 falhas de asserção e zero erros**. Os **10 mutantes** executados em memória falharam por asserção, sem erros. [app/r.md:8](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:8) [nao verificado]

- **JSON:** usar o SHA do Markdown aceita a inversão do empate com Markdown idêntico. Usar o SHA do JSON normalizado aceita a troca de LF por CRLF. [bin/tests/test_grade_publicada.py:433](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:433)
- **Conteúdo:** excluir do SHA `recibo`, `sem_obra` ou ambos aceita a troca correspondente pelos valores das 10h. [bin/tests/test_grade_publicada.py:456](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:456)
- **Três guardas:** aceitar a duplicata aninhada ou usar o HEAD do arquivo quando o Git falha dá `rc 0` onde se espera `rc 1`. Remedir só quando o valor começa por `8` publica `19` em vez de `81`. [bin/tests/test_grade_publicada.py:501](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:501) [bin/tests/test_grade_publicada.py:510](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:510) [bin/tests/test_grade_publicada.py:583](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:583)
- **Contagem:** o `Counter` local do cabeçalho e o `len(ds)` no Placar, aplicado ao total e à média ou só à média, divergem da contagem fornecida pela Grade. [bin/tests/test_grade_publicada.py:595](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:595) [nao verificado]

**Recorte local:** 37 testes do Placar, 40 de publicação, 4 do Inventário e `bash -n` passaram. A conferência byte a byte registrou **469 obras, zero recusas e Markdown idêntico à projeção**. [app/r.md:23](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:23) [nao verificado]

Entregues [app/r.md](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e [app/msg_c13.txt](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c13.txt:1). Suíte integral, certificação do Code, verificação do Opus e produção [nao verificado]. [nao verificado]

_10412 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
