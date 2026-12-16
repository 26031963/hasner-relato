# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 19:17** · publicado em **16/12/2026 19:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 19:17 · sessao 1878388454df · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o teste com banco, o mutante e as suítes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta6.py:330

O defeito estava no dublê. Ao delegar a classificação do regerador à função real, ele expôs uma lacuna da fixture: o vínculo seguia ativo após os dois dias com células. O classificador reteve o colaborador com `furo_espelho` por `sem_celula`, e o regerador saiu sem linhas antes de gravar a exportação. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:300` · `app/folha/export.py:1093` · `app/folha/export.py:1434` · `app/folha/management/commands/regerar_txt_dominio.py:177`

O diff está no teste. O dublê fornece o item elegível durante o regerador, e o `pre_save` exige que o registro já exista quando a aprovação for gravada. O teste mantém as conferências de 4 horas no mensal, 2 em cada diária e `400` na rubrica `0150` do TXT. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:330` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:345` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:357`

**RED-CERTO em memória.** O dublê anterior reproduziu `DoesNotExist` e a candidata passou. Substituir o corpo de `durante_classificacao` por `return [item]` suprimiu a intercalação e fez o teste falhar com `AssertionError: Entrega intercalada ausente na aprovação.` `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:322` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:345`

Execução com banco e suítes da candidata e dos vizinhos [nao verificado].

## 16/12 19:15 · sessao dbcfec29fb40 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar a suíte, o RED e o mutante | onde: bin/suite_impacto_host.sh:6

Todos os selos de host usam **900 s**, inclusive o censo. O comentário cita os 704 s medidos para `test_disjuntor.sh` no anexo x_1. Os códigos 124 e 137 continuam retornando **71/VOLTA_INFRA**. [bin/suite_impacto_host.sh:5](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:5) [bin/suite_impacto_host.sh:16](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:16)

- **RED na base.** A asserção recebeu 300 s de um selo comum. Os diagnósticos de timeout mostraram 420 s para o censo e 300 s para o outro selo. [bin/tests/test_suite_impacto.py:929](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:929) [bin/tests/test_suite_impacto.py:940](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:940)
- **Mutante.** Troquei `TETO_SELO_HOST=900` por `TETO_SELO_HOST=300` numa cópia temporária. Falharam a asserção do teto efetivo e as duas asserções do diagnóstico. [bin/suite_impacto_host.sh:6](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:6) [bin/tests/test_suite_impacto.py:929](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:929) [bin/tests/test_suite_impacto.py:940](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:940)
- **Na cópia corrigida**, passaram os três testes focados. Os casos de teto e `VOLTA_INFRA` também passaram com `bwrap` simulado. [bin/tests/test_suite_impacto.py:94](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:94) [bin/tests/test_suite_impacto.py:917](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:917) [nao verificado]

Suíte de impacto completa e bateria real de host [nao verificado]. [nao verificado]

## 16/12 19:12 · sessao cc51ea85dedc · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar o RED-CERTO e registrar o commit | onde: bin/suite_impacto_host.sh:17

A bateria devolve `71` para timeout `124` ou `137` e emite `VOLTA_INFRA` com o nome do selo e o teto vigente. A volta repassa `71`. Um selo que sai com `1` continua vermelho. [bin/suite_impacto_host.sh:7](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:7) · [bin/volta_intermediaria.sh:15](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/volta_intermediaria.sh:15)

O selo de impacto passou a instalar a porta na fixture comum e a exigir `71` e `VOLTA_INFRA` na volta para base inválida e falhas de `git diff`, `git ls-files` e diff do Ruff. Também alinhei o caso de `bin/tests` ausente ao `71` que a volta já devolvia. [bin/tests/test_suite_impacto.py:113](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:113) · [casos de infra](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:794) · [pasta ausente](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:878) [nao verificado]

- **Execução local.** Sete casos focados rodaram diretamente com `rc=0`. As execuções integrais em cópias temporárias também deram `rc=0` nos 81 testes de impacto e no selo de RC da volta. Nessas cópias, redirecionei os arquivos ignorados e simulei o Git do selo shell. A execução integral com os caminhos originais e Git real fica [nao verificado]. [selo de impacto](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:917) · [selo de RC da volta](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_volta_intermediaria_rc.sh:13) [nao verificado]
- **RED observado.** Contra `f14150f0b`, os casos de infra saíram `1` onde o selo exige `71`. Os mutantes que restauram `1` nas falhas de escopo ou de base e diff do Ruff, aceitam a pasta ausente como vermelho, tratam `124` ou `137` como vermelho, convertem um vermelho real em `71` ou trocam o `71` do host por `1` na volta fizeram os respectivos selos sair `1`. [escopo](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto.py:297) · [base e Ruff](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/volta_intermediaria.sh:48) · [host](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_suite_impacto.py:933) · [repasse](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_volta_intermediaria_rc.sh:59)

## 16/12 19:11 · sessao e2014160ff47 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde 1 | proximo: Code rodar o selo completo | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:36

Atualizei apenas a contagem de `test_e4b_classe_e_memoria` de 122 para 128 e registrei a c2 (`15604d825`) no comentário. A c2 acrescentou seis asserts líquidos sem enfraquecer a cobertura. A recusa no plano agora exige o diagnóstico com pergunta e motivo, e a recusa no ato ainda exige `segue_sem_porta`, com o motivo na mesma linha. [Contagem fixada](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4c_f5_duble_conforme.py:35) · [Asserts da c2](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:775)

**RED-CERTO.** Em `unittest`, o teste existente falhou na base da cópia com `128 != 122` e passou na candidata. O mutante restaurou `122` em memória apenas nessa entrada e reproduziu a mesma falha. [Teste de contagem](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4c_f5_duble_conforme.py:89) [nao verificado]

Selo completo via Django e suíte inteira [nao verificado]. `django.test` estava indisponível no Python local. [nao verificado]

## 16/12 19:06 · sessao 5ec467b93913 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir o teto efetivo dos selos e repetir a volta pela porta | onde: bin/suite_impacto_host.sh:8

**Bloqueia a volta.** A bateria da porta limita `test_disjuntor.sh` a 300 s. O recorte registra 704 s para esse selo, com `rc=0`. Em memória, injetei `124` no ponto do timeout e a porta devolveu `1` com `SELOS HOST: test_disjuntor.sh vermelho`. O executor da volta propaga esse resultado como `VOLTA_VERMELHA`. O recorte registra 29 selos verdes e o `controle_acorda rc=3` é o verde previsto para casos isolados. A linha `MEDIDA` com teto de 1800 s e o verde pela porta com o teto da cópia ficam [nao verificado]. `x_recorte.txt:1–2,51` `bin/suite_impacto_host.sh:7–19` `bin/volta_intermediaria.sh:17–28,87–90` `bin/suite.sh:272–277` `bin/tests/test_acorda.sh:1625–1641`

**A cura do achado 4 está na origem.** Reproduzi em memória A → B → candidata pelo lançador. A devolveu `71` com o motivo explícito antes do diff e da montagem. B chegou à montagem e à medição. Simulei também um merge com a base apontando para o segundo pai. RED e mutantes recusaram com `71` antes do diff. Os 12 casos do selo passaram com temporários em memória. A execução em Git e pista reais e o commit com `LEI-AKITA` ficam [nao verificado]. `x_brief.md:7,18–26` `x_entrega.md:9–11` `bin/acorda.py:798–805,965–985` `bin/tests/test_acorda_cadeia_v2.sh:291–324`

**Censo.** A ACORDA lê a base literal do `volta/lanca.sh` e a repassa ao RED e aos mutantes. O wrapper chama o juiz sintático antes do GO e confere separadamente `HEAD^ == HASH` depois do commit. O script da volta também consome a base declarada, para o diff do Ruff e para `suite.sh --volta`. O impacto de host resolve essa base como commit e calcula seu diff, com regra própria para o recorte. Colheita e espera leem o lançador via `_plano` e `_comando` para validar a cadeia. A recusa específica sai na saída da etapa e a trilha registra `prova_nao_montada`. `bin/acorda.py:149–157,191–195,208–214,249,271–295,803–804` `bin/codex_pergunta.sh:586,649–651,1074` `bin/volta_intermediaria.sh:39,49–50,66–69` `bin/vizinhos_da_volta.py:27–33` `bin/suite_impacto.py:199–217,296` `bin/colher_rc.py:115–120,214` `bin/rc_sem_colher.py:422–431`

**Fila · 4.**

1. **O RED morde pela razão certa, e um mutante sobrevive.** Remover a comparação com `sha^` fez A retornar `0` em vez de `71`. Trocar só o argumento de `_arvore_red` de `base` para `sha` deixou o selo verde. O controle verifica que houve montagem e medição, e o mutante montaria a produção da própria candidata. `bin/acorda.py:803–805,819–822,978–980` `bin/tests/test_acorda_cadeia_v2.sh:312–324`
2. **J18.1.** Com o mesmo recibo e SHA, outro laudo verde com mtime igual ou anterior passou na colheita e no pré-GO em memória. O controle com mtime posterior foi recusado. `x_laudo_j18.md:5` `bin/acorda.py:340–368,632–637` `bin/colher_rc.py:174–188`
3. **J18.2.** Com `ver/r.rc` sumido, a primeira colheita aceitou a TRAVA por `volta/r.rc`. Simulei a interrupção depois de instalar `PROXIMO`, antes do `RELATO`. A retomada recusou `PROXIMO invalido para a marca V6`. `x_laudo_j18.md:6` `bin/colher_rc.py:257–260,285–289,323–335` `bin/rc_sem_colher.py:683–689`
4. **J18.3.** B vencida com `volta/r.rc` já colhido e outro job vivo deu `prazo_publicacao`, mas as três listas ficaram vazias. Sem o job, saiu apenas `travada=volta/r.rc`. `x_laudo_j18.md:7` `bin/acorda.py:446–458` `bin/rc_sem_colher.py:601–615,702–726,756–793,807–814`

## 16/12 19:05 · sessao b41cb347de81 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir os RCs na origem, alinhar o selo de impacto e repetir a volta em cópia limpa | onde: bin/tests/test_suite_impacto.py:796

## O que a volta cumpre

O brief pede aplicar o delta de quatro arquivos sobre `f14150f0b`, registrar o commit com `LEI-AKITA` e fazer a base inexistente devolver `71`, gravar `VOLTA_INFRA` e pular a suíte. A entrada de `volta_intermediaria.sh` cumpre esse comportamento quando consegue abrir o log. Ela resolve a base antes do diff, marca `ruff_rc=71` se falhar e pula tanto o recorte quanto a inteira. `x_brief.md:5,18–26` [bin/volta_intermediaria.sh:49](/home/ronald/codex_ws/898fa745f7d7ee56d7a378a33e0fe2c27df04927/bin/volta_intermediaria.sh:49)

## Bloqueios do pouso próprio [nao verificado]

1. **O selo de impacto ficou incompatível com o delta.** A base inválida e as falhas de `git diff` e `git ls-files` deram `71` na sonda com Git simulado. O selo exige `1` nos três casos. Também exige `1` e `VOLTA_VERMELHA` quando falha o diff do Ruff, que agora dá `71` e `VOLTA_INFRA`. As chamadas diretas da fixture têm outro problema. Ela copia `suite_impacto*`, mas só instala a nova porta `volta_intermediaria.sh` no helper `rota()`. O `rc=0` de impacto no recorte contradiz essas asserções para a cópia lida com a configuração padrão. A origem desse verde fica [nao verificado]. `x_recorte.txt:9` `bin/suite_impacto.py:199–211,296–306` `bin/tests/test_suite_impacto.py:110–113,665–667,794–807,850–856,929–940`
2. **Timeout de host vira vermelho de teste.** Na porta `--somente-host`, injetei `124` e `137` no `timeout`, sem executar os selos. Ambos saíram `1`. A bateria perde o RC do filho e imprime `vermelho`, que o wrapper aceita como veredito. O recorte traz selos verdes de 704, 372 e 480 s, todos acima do teto vigente de 300 s para esses nomes. O teto de 1800 s é relatado no enunciado. A linha `MEDIDA` e o selo exato que interrompeu a volta ficam [nao verificado]. `bin/suite_impacto_host.sh:7–19` `bin/volta_intermediaria.sh:15–32` `x_recorte.txt:2,4,19`
3. **Seleção e pista ainda produzem falso vermelho.** Candidata suja ou sem identidade Git, régua sem labels e candidata que muda durante a seleção ainda saem `1` antes de rodar Django. A suíte repassa esse `1`. Na pista há outra regra própria, que converte os RCs remotos `3` e `75` em `1`. O selo de rota exige essa conversão e mata os mutantes que preservariam os RCs. `bin/suite_impacto.py:289–315` `bin/suite.sh:272–277,807–809` `bin/tests/test_suite_rota_pista.sh:444–445,804–805` `bin/volta_intermediaria.sh:85–100`
4. **A entrega obrigatória ficou pendente.** O brief pede o commit, e a entrega registra descarte por `rc 3` e commit pendente. A proibição de o construtor executar `git commit` vem do wrapper. A cópia disponível está sem metadados Git, então o commit, a base e a limpeza ficam [nao verificado]. `x_brief.md:25–26` `x_entrega.md:1–3,12` `bin/codex_pergunta.sh:894–896,1133–1146`

## Censo e RED

O censo inclui o wrapper, que valida a base, lê o RC da suíte e grava `.log`, `.porque` e `.fim`. `suite.sh` chama a porta de host diretamente com motivo final e, no recorte, lê o RC de `vizinhos_da_volta.py`, que repassa `executar()` de `suite_impacto.py`. O seletor também chama a porta de host. Além do selo de RC, o selo de impacto chama a suíte, o seletor, o wrapper e a bateria de host. Ele mantém expectativas próprias de RC nos pontos acima. `bin/volta_intermediaria.sh:49–79,87–107` `bin/suite.sh:256–277` `bin/vizinhos_da_volta.py:27–33` `bin/suite_impacto.py:296–306` `bin/tests/test_volta_intermediaria_rc.sh:24–36` `bin/tests/test_suite_impacto.py:665–696,794–807,899,929–940`

**O RED local morde pela razão certa.** Ele exige `rc=71 infra=sim suite=nao`. O mutante muda só a classificação para `1/VOLTA_VERMELHA` e preserva a suíte pulada. Sobrevive a esse selo um mutante que volta a colapsar `_volta_rc` para `1` em `suite.sh`, porque a fixture substitui a suíte real. Também sobrevive aceitar qualquer saída de host com RC `1`, porque o único caso `1` do host simulado já é um `exit 1` sem diagnóstico. `x_entrega.md:7–8` `bin/tests/test_volta_intermediaria_rc.sh:13–36,53–58,71–83` `bin/suite.sh:277` `bin/volta_intermediaria.sh:19–28`

**Fila do recorte, 2 variantes.** A chamada direta `suite.sh --volta <base-inexistente> --motivo 'pre-opus OBRA'` pula a validação da base e segue pelo host. E, se a gravação de `.fim` falhar, o wrapper preserva o RC calculado, inclusive `0`. O selo cobre saída `.porque` indisponível. `bin/suite.sh:256–277` `bin/volta_intermediaria.sh:102–107` `bin/tests/test_volta_intermediaria_rc.sh:47–51` `bin/tests/test_suite_impacto.py:995–1003`

## O laudo j18

O laudo anterior registra quatro bloqueios da cadeia principal. Outro laudo com mesmo destino e SHA passa com mtime igual ou anterior, enquanto M1 cobre a troca posterior. A TRAVA com `ver/r.rc` sumido instala na primeira colheita e falha na retomada, que o selo deixa de exercitar. B vencida fica muda com `volta/r.rc` já colhido e outro job vivo, enquanto o aviso testado cobre prazo sem gatilho. O RED aceita o ancestral A declarado pelo lançador quando o pai é B. A opção **(b)** vincula o laudo ao recibo da própria chamada e unifica o veredito. A correção do pai segue como requisito próprio. `x_laudo_j18.md:5–8` `x_laco_j18.md:21,31–36`

A execução integral dos selos e o efeito em produção ficam [nao verificado]. A leitura de `bin/tests/test_suite_impacto.py:794–929` teve 136 linhas, acima da janela pedida.

## 16/12 19:04 · sessao daa7c14c7c1b · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: rodar o RED integrado e os mutantes no Code | onde: app/folha/tests/test_causas.py:810

A parcial com batida casada e minutos realizados entra em P mesmo quando a célula tem `trabalha=False`. A regra (viii) usa o mesmo conjunto de previstos para excluir a órfã desse dia da guarda de folga. A tabela (i)–(ix), a evidência e o caminho legado foram preservados. `app/folha/causas.py:39–57,60–118,124–185`

- Na sonda em memória, a base retornou `indeterminado`, P=1/F=1/O=1. Com a cura, retornou `falta_real`, P=2/F=1/O=1. Os dois cenários da c9 mantiveram os resultados esperados na sonda, e 42 testes sem banco passaram. `app/folha/tests/test_causas.py:49,116,282,746–769,810–830`
- Remover a condição que admite a parcial trabalhada devolveu `indeterminado` com P=1. Restaurar só a guarda antiga da órfã devolveu `indeterminado` com P=2. Ambos falharam na expectativa da sonda. A execução integrada do teste pela porta real e dos mutantes nesse teste fica [nao verificado]. `app/folha/causas.py:49–51,153–154` · `app/folha/tests/test_causas.py:810–830`
- **Fila.** O juiz ainda responde «sem trabalho» com `trabalha=False`, tanto para a ata rotulada `trabalho` quanto para a parcial trabalhada. A correção usa os fatos que o leitor já entrega. `app/chamados/juizes.py:516–522` · `app/escala/services/leitor_celula.py:549–567`

O patch ficou na cópia, sem commit por força da proibição expressa no brief. Linha para a mensagem de commit: `LEI-AKITA: Single Source of Truth`. `app/folha/causas.py:46–53`

## 16/12 18:53 · sessao 95b403d81e34 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · leitura · origem=Code

RESUMO: achado 0 | proximo: rastrear a PK das 22h no mapa do dia e na fonte das sobras | onde: app/ponto/services/espelho.py:479

**Classe (d), não sei.** Os três FAILs mostram a linha de 08/09 com `[]` no bloco de marcas vivas. A coleta de rescisão pega as marcas cruas, mas copia `orfa` do espelho pela PK. Avulso e lote usam diretamente `dia['batidas']`. O anexo não traz a PK na coleta, a lista de sobras ou o valor de `orfa` antes do filtro. O ponto que fez a entrada sumir nas três origens fica [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:104`, `app/ponto/tests/test_retratada_um_jeito.py:238`, `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:569`

### 1. Relógio no caminho do teste [nao verificado]

| Ponto | O que muda de 14 para 16/12 e efeito na entrada |
|---|---|
| **`setUpTestData` e carimbos automáticos.** A classe está decorada com `freeze_time`. A cópia também registra que o decorador da versão usada envolve `setUpClass`. Na fixture, `Colaborador.criado_em`, `Colaborador.atualizado_em` e `MotivoRetratacao.criado_em` são automáticos. A `Batida` tem `criado_em` automático, mas o `timestamp` é construído com a data explícita e só a saída recebe `retratada_em=timezone.now()`. | Sob o congelamento, a data real não muda esses valores. Mesmo que `criado_em` variasse, a seleção usa `timestamp` e `retratada_em IS NULL`. Um escape por `default=timezone.now` no `User` da fixture fica [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:35`, `app/ponto/tests/test_retratada_um_jeito.py:38`, `app/ponto/tests/test_retratada_um_jeito.py:48`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:58`, `app/colaboradores/models.py:380`, `app/ponto/models.py:653`, `app/ponto/models.py:83`, `app/ponto/turnos.py:3024` |
| **Criação do vínculo.** O signal do núcleo chama `timezone.localdate()` sem argumento. A invalidação do previsto carimba `timezone.now()`. Os signals de regeneração por mudança de vigência e de âncora retornam quando o vínculo acaba de ser criado. | Se o signal do núcleo visse dezembro, seu intervalo passaria de **12–15/12** para **14–17/12**. Ele só recompõe `TurnoMaterializado` e roda antes de a fixture inserir a entrada. O outro relógio carimba fechamentos já existentes com previsto. Nenhum dos dois alimenta `orfa` nesse caminho. `app/ponto/tests/test_retratada_um_jeito.py:220`, `app/ponto/signals.py:75`, `app/ponto/nucleo.py:40`, `app/ponto/services/fechamento.py:1954`, `app/escala/signals.py:55`, `app/escala/signals.py:112`, `app/ponto/services/espelho.py:516` |
| **Apuração.** O construtor do motor chama `intervalo_cadastrado(tipo_escala)` sem passar o dia. O leitor consulta `date.today()` para escolher as pausas do dia da semana. | É uma leitura implícita alcançável dentro da classe congelada. Mesmo se lesse a segunda-feira 14/12 e a quarta-feira 16/12, o template da fixture não declara pausas nem horários por dia. O leitor chega ao mesmo valor. A classificação de órfã vem das sobras da ata ou da grade. `app/ponto/motor_calculo_v2.py:934`, `app/ponto/juiz_batida.py:167`, `app/ponto/tests/test_retratada_um_jeito.py:218`, `app/escala/services/leitor_celula.py:314` |
| **Coleta, grade e PDF.** `_pdf` e `_espelho` passam `HOJE=11/09` e `agora` congelado. O mensal deriva `hoje` do `agora` recebido. O calendário também recebe `agora`; a presença recebe `fim 23:59`. A grade recebe `ref=fim`, o que evita os defaults de `localdate()` dos builders legados. | O PDF das três origens mantém **08–09/09**. Mesmo com `hoje` em qualquer um dos dias de dezembro, `min(09/09, hoje − 1 dia)` ainda daria **09/09**. O teste chama a coleta e `_build_story` diretamente, com emissão fixa. `app/ponto/tests/test_retratada_um_jeito.py:28`, `app/ponto/tests/test_retratada_um_jeito.py:62`, `app/ponto/tests/test_retratada_um_jeito.py:81`, `app/ponto/tests/test_retratada_um_jeito.py:105`, `app/relatorios/pdf_espelho.py:186`, `app/relatorios/pdf_espelho.py:323`, `app/relatorios/cartao_pela_celula.py:37`, `app/ponto/services/espelho.py:1284`, `app/escala/utils.py:732`, `app/escala/utils.py:1070`, `app/escala/utils.py:2499` |

### 2. Conta das datas e ponto da falha

- De **08/09** a **14/12** são **97 dias**. Até **16/12** são **99 dias**. Uma janela inclusiva de 98 dias começaria em **07/09** e depois em **09/09**, cruzando a entrada. Uma janela inclusiva de 99 dias ainda incluiria **08/09** no dia 16. Três meses de **08/09** venceriam em **08/12**, antes das duas execuções. O recorte aplicado às batidas usa as datas pedidas com um dia de margem de cada lado. Retenção de 98 ou 99 dias ou de três meses nesse recorte [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:28`, `app/ponto/services/espelho.py:1068`, `app/ponto/janelas.py:12`, `app/ponto/turnos.py:3024`
- A janela viva de chamados, com corte 21, iria de **20/10 a 20/12** nas duas datas. A guarda de competência fechada consulta os estados gravados `aprovado` e `exportado`. O prazo de sete dias do calendário só controla a opção de desfazer uma retratação humana com trilha. Esses pontos não explicam a mudança no bloco vivo. `app/chamados/juizes.py:654`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:87`, `app/ponto/services/retratar_humano.py:67`, `app/colaboradores/services/calendario.py:371`
- O ponto comum comprovado é anterior ao desenho. `montar_dias` posiciona a PK pelo mapa histórico e marca `orfa=True` quando encontra uma sobra vinculada a ela. A fonte da sobra é a ata, se ela tem foto de sobras, ou a grade viva. O verde de `e43496573` consta no relato. A equivalência das árvores foi dada no enunciado e ficou [nao verificado] nesta cópia sem metadados Git. A diferença entre os recibos, por si só, não identifica um relógio que escapou. `app/ponto/services/espelho.py:479`, `app/ponto/services/espelho.py:709`, `app/ponto/services/espelho.py:774`, `app/escala/services/leitor_celula.py:314`, `app/docs/RELATO.md:5727`

### 3. Cura na origem

Se a PK faltar antes da classificação, o ponto de investigação é a projeção de `dia_das_batidas`. Se a PK chegar como órfã, é preciso identificar quem produziu a sobra de 08/09, a ata gravada ou o alinhamento da grade. Essa é a origem a corrigir em cada caso. Se a sobra indevida for confirmada em produção, a entrada sai dos glifos de marca viva do PDF e é exibida em cinza com asterisco. A ocorrência em produção e a classificação como defeito só do teste ficam [nao verificado]. `app/ponto/turnos.py:3036`, `app/ponto/services/espelho.py:479`, `app/escala/services/leitor_celula.py:314`, `app/escala/utils.py:1860`, `app/relatorios/pdf_espelho.py:573`

## 16/12 18:52 · sessao 051386322411 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir o recorte do intermitente com parcial e entregar o commit | onde: app/folha/causas.py:46

**BLOQUEIA**

1. **O intermitente trabalhado volta a virar folga se receber parcial no mesmo dia.** Na jornada 02h–08h com órfã às 09h, acrescentei uma parcial 10h–11h e mantive a outra parcial furada. Reproduzi em memória pela marcação, lavra e leitura. A ata preserva as batidas, a órfã e 360 minutos, mas passa a `ausencia`. Com `trabalha=False`, o juiz tira esse dia de P e a guarda de (viii) trata a órfã como de folga. Sai `indeterminado`, P=1/F=1/O=1. Com `trabalha=True` e os mesmos fatos, sai `falta_real`, P=2/F=1/O=1. O RED da c10 cobre o intermitente com rótulo `trabalho`. Execução integrada da variante [nao verificado]. `app/escala/utils.py:1342–1378` · `app/ponto/services/cartorio.py:773–806` · `app/chamados/juizes.py:520–522` · `app/folha/causas.py:46–47,147–167` · `app/folha/tests/test_causas.py:786–804`
2. **Entrega declarada sem commit.** O brief c10 pede commit com `LEI-AKITA`. O relato declara que deixou o diff sem commit. Estado Git da cópia [nao verificado]. `x_brief_c10.md:31` · `x_relatorio_c10.md:9` [nao verificado]

**Conferência**

- A tabela (i)–(ix) está na ordem. Sem parcial elegível, causa, contagens e evidência coincidem com a base por inspeção. `sem_celula` chega sem a chave e entra em A por curto-circuito. `fora_vinculo` é filtrado e todo dia com célula leva o insumo. Se uma grade defeituosa causar `KeyError`, o fechamento segue e grava `causa_espelho=None`. `app/folha/causas.py:32–112,127–169` · `x_diff_obra.txt:45` · `app/escala/services/leitor_celula.py:517–559` · `app/ponto/services/fechamento.py:1323–1332,1413`
- Lista e lote exibem causa e evidência. O Retrato usa a causa para tipar os já retidos e conserva `dias_trocados` no mapa do legado. Os dois contadores do JSON entram no hash. Nos leitores localizados, a evidência é texto de exibição. Minutos, valores, retenção e TXT seguem entradas próprias. `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279,423–427,1171–1174` · `app/ponto/portas/regen_exportada.py:37–38,56–74` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:838–855,1448–1454`
- O anexo registra 212 verdes e 20 mutantes mortos. As falhas registradas correspondem às regras mutadas. Reproduzi em memória a morte do mutante c10. O `n1_G1` também dá erro por chave ausente. (ix) só é atingida no subcaso que reintroduz `dias_trocados`. (v) é testada por troca de precedência. O diff entregue conserva as expectativas antigas. Suíte integral e recuperação dos 23 dias [nao verificado]. `x_red.txt:1–95` · `x_mutantes.txt:1` · `x_diff_obra.txt:45` · `app/folha/causas.py:158–169`

**FILA**

1. Exportada, JSON e hash com trilha, conforme fila anterior. `x_2_laudo_c9.md:16` · `app/ponto/portas/regen_exportada.py:289–311`
2. Órfã sem ata ou na borda da demissão continua visível no espelho e pode faltar em O. `app/escala/services/leitor_celula.py:60–64,316–329,517–525` · `app/ponto/services/espelho.py:508,856`
3. Ata antiga sem `minutos_realizados`. Produtor histórico [nao verificado]. `app/ponto/services/cartorio.py:773–775`
4. O juiz ainda responde “sem trabalho” para `trabalha=False` com trabalho lavrado. A c10 contorna o caso de rótulo `trabalho` e corrige os comentários de precedência. `app/chamados/juizes.py:520–522` · `app/folha/causas.py:6–7,106–107,147–148`
5. O comentário do leitor promete as mesmas chaves nas duas formas da ata, embora `pendente` seja condicional. `app/escala/services/leitor_celula.py:203–215,229–232`

## 16/12 18:50 · sessao 3aae8e9d7bae · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code e opus verificador conferirem suite, RED e mutantes | onde: app/ponto/tests/test_contract_no_batida_date.py:466

O pareador reaproveita o dia civil que `_ivm_de` já calcula. Com `teto_do_dia_sinaliza` ativo, essa leitura completa o mapa antes das consultas à véspera e preserva os marcos enviados pelo chamador. A derivação extra saiu. [app/ponto/turnos.py:1275](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/turnos.py:1275)

Os dois registros obsoletos de `apurar_por_fatia` deram lugar a um registro J de `_batidas_com_dia`, que alimenta a seleção da fatia e a geometria. O contrato ficou com zero sítios sem registro e zero entradas obsoletas. [app/ponto/tests/test_contract_no_batida_date.py:374](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:374) · [app/ponto/services/fechamento.py:363](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:363)

| Medida em memória | Antes | Depois |
|---|---:|---:|
| Contrato de batidas | 10/11 | 11/11 |
| Testes da catraca | 43/43 | 43/43 | [nao verificado]
| Pares / ocorrências de pareadores | 9 / 9 | 9 / 9 |
| Pares / ocorrências de derivação | 55 / 108 | 55 / 108 |
| `DIVIDA_DIA_DA_BATIDA` | 48 | 48 |

[Contrato](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:466) · [Catraca](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:537) · [Ocorrências](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:553) · [Dívida](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:445)

**Mutantes em memória.** Restaurar o bloco da base que chamava `data_local(b.timestamp)` para preencher o mapa tornou o contrato vermelho pelo sítio sem registro em `parear_turnos`. Substituir `data_local(b.timestamp)` por `None` em `_batidas_com_dia` também tornou o contrato vermelho, dessa vez pelo registro J obsoleto. [Asserção](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:471) · [Sítio de fechamento](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:222)

O pareador também coincidiu com a base em 3.000 lotes sintéticos, com dependências substituídas em memória. Django `SimpleTestCase`, banco e produção [nao verificado]. [app/ponto/turnos.py:1231](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/turnos.py:1231)

## 16/12 18:48 · sessao 445d3bed4db0 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code verificar o mutante sobrevivente | onde: app/chamados/tests/test_e4b_c4_orm_protocolo.py:362

Acrescentei `pergunta_id=None` à instância `PERGUNTAR` do dublê, conforme o contrato da tarefa. Foi a única alteração. Antes dela, reproduzi os dois `KeyError`. Depois, os 13 testes do arquivo passaram em memória, sem banco. [Dublê:115](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:115) · [Contrato:46](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/services/tarefa_do_dia.py:46) · [Leitura da chave:98](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:98) [nao verificado]

- `entrega_sem_leitor` ignora a variável do mutante e `entrega_enxerto_inerte` mantém a fonte original. Ambos fizeram o teste do leitor falhar na asserção que exige `AssertionError`. [Mutantes:353](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:353) · [Asserção:181](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:181) [nao verificado]
- `ato_ignora_entrega` e `entrega_cerca_equivalente` forçam `False` na revalidação de entrega. Em memória, ambos chegaram à asserção de saída: ela esperava `bang:exportada` e recebeu `bang:dia_toca_competencia_guardada:11/2026`. Essa guarda interrompeu o fluxo antes do ato. [Enxerto:33](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/e4b_c4_verificar.py:33) · [Guarda:529](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:529) · [Asserção:259](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4_backfill.py:259)
- `entrega_sem_assertion_ato` substitui por `pass` a asserção que verifica as chamadas a `_executar_dia`. O mutante sobreviveu com `rc=0`. [Mutante:362](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:362) · [Asserção removida:255](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4_backfill.py:255)

Suite ORM com banco e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

## 16/12 18:48 · sessao d308d974b6b1 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado 0 | proximo: recuperar o rc bruto dos selos | onde: bin/suite_impacto_host.sh:17

**`recorte_j19` — vermelho herdado da base `c0cb56e61`.**

- `auto-C5-sem-rastro` passou. Com a regra c18 e a linha `FALHA` de `julga_b3` removida, o executor devia contar o mutante como morto em `c_achado_solta`, passo 2. `auto-C5-sem-rastro-c19` também passou. Com o rastreamento dentro do processo, o executor devia recusar essa mesma morte. O anexo mostra as duas mensagens de sucesso e chega a `auto-C5-sem-passo`. O primeiro caso seguinte no código é `C6-gravacao`. Qual caso falhou ou estava em execução quando a saída parou fica [nao verificado]. `x_1_volta_j19.log:115` · [test_b3_solta_sozinho.sh:2192](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:2192) · [test_b3_solta_sozinho.sh:2204](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:2204) · [test_b3_solta_sozinho.sh:2225](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:2225) [nao verificado]
- Git confirma que selo, `disjuntor.py`, `hook_stop_fila1.py`, `orcamento_contexto.py`, fixture e executor de host são idênticos entre a cópia e `c0cb56e61`. A cópia em massa de `bin/*.py` inclui o `acorda.py` alterado, cujo delta está em `_enxertos_red`. As duas autoprovas executam a varredura e o merge de `disjuntor.py`. A versão serial do selo foi restaurada em `c107848e8`. Na main `f14150f0b`, o selo tem outro blob, sem a correção e a sonda do nome temporário. A execução de VP, com o blob B3 da main, chegou ao selo de Codex, posterior na bateria. Repetir o vermelho de j19 na main fica [nao verificado]. `x_2_volta_vp.log:5` · [test_b3_solta_sozinho.sh:137](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:137) · [test_b3_solta_sozinho.sh:1846](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:1846) · [test_b3_solta_sozinho.sh:1892](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:1892) · [acorda.py:798](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/acorda.py:798) · [suite_impacto_host.sh:7](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/suite_impacto_host.sh:7)

**`recorte_vp` — vermelho herdado da base, a própria main `f14150f0b`.**

- A tupla vem de `c_enc_positivo`. O caso espera `e_p/r.rc`, o lançador do RED, o SHA do commit recém-criado e a cadeia `mutantes → inteira`. O anexo mostra os caminhos e a ordem esperados, imprime o SHA e não traz a mensagem que a asserção emitiria se a comparação falhasse. A saída termina antes do balanço final do selo. Qual caso falhou ou estava em execução fica [nao verificado]. `x_2_volta_vp.log:5` · `x_2_volta_vp.log:7` · [test_codex_pergunta.sh:1198](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:1198) · [test_codex_pergunta.sh:1541](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:1541)
- Git confirma selo, `codex_pergunta.sh`, `acorda.py`, auxiliares lidos pelo selo e executor de host idênticos entre a cópia e `f14150f0b`. O blob do selo vem de `9fde1a7fa`. VP muda a chamada da bateria e a propagação do retorno da volta. Com a bateria acionada na main, a mesma saída não zero também seria vermelha. O resultado de uma execução separada na main e o primeiro commit em que o selo efetivamente falhou ficam [nao verificado]. [test_codex_pergunta.sh:80](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:80) · [test_codex_pergunta.sh:861](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:861) · [test_codex_pergunta.sh:1199](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:1199) · [suite_impacto.py:300](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto.py:300)

O ponto comum é o executor de host. O teto de 300 s vem de `b0062d69c`. A bateria imprime o mesmo `vermelho` para timeout e para saída não zero do selo, descartando o rc bruto. Os dois anexos são compatíveis com timeout, mas a causa exata e o primeiro commit em que ocorreu ficam [nao verificado]. Nenhum dos dois vermelhos demonstra uma regressão da cópia. [suite_impacto_host.sh:7](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:7) · [suite_impacto_host.sh:17](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:17)

## 16/12 18:48 · sessao 4cd0a84204a1 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · leitura · origem=Code

RESUMO: achado 0 | proximo: rastrear na main a entrada das 22:00 na linha de 08/09 | onde: app/relatorios/pdf_espelho.py:573

**1. Os três FAILs.** O anexo mostra o mesmo assert em cada subteste, `self.assertEqual(self._linha_pdf(dados)[0], [('E', '22:00')])`. A lista contém as marcações vivas da linha de 08/09. `app/ponto/tests/test_retratada_um_jeito.py:104`, `app/ponto/tests/test_retratada_um_jeito.py:238`

| Origem | Visto | Esperado | Fonte |
|---|---|---|---|
| `avulso` | `[]` | `[('E', '22:00')]` | `app/ponto/tests/test_retratada_um_jeito.py:238` |
| `lote` | `[]` | `[('E', '22:00')]` | `app/ponto/tests/test_retratada_um_jeito.py:238` |
| `rescisao` | `[]` | `[('E', '22:00')]` | `app/ponto/tests/test_retratada_um_jeito.py:238` |

Avulso e lote leem `dia['batidas']` do espelho. Rescisão usa as marcações cruas e exclui as retratadas. Nos três, o PDF só inclui no bloco de marcações vivas as batidas sem `orfa`. O anexo confirma que a entrada esperada ficou fora desse bloco. Se ela faltou na lista de origem ou foi classificada como órfã, [nao verificado]. O assert da saída retratada às 02:00 vem depois do que caiu. `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:569`, `app/ponto/tests/test_retratada_um_jeito.py:239`

**2. Main `f14150f0b`.** O `git diff f14150f0b a5ccdc0f2 -- …` ficou vazio nos arquivos do teste e do caminho de coleta, apuração e desenho do PDF. O teste e o código que ele exercita são idênticos na main. `app/ponto/tests/test_retratada_um_jeito.py:69`, `app/relatorios/pdf_espelho.py:176`, `app/ponto/services/espelho.py:1246`

O assert entrou em `f6bcfd98d`. O `git log -3 --first-parent` desse caminho mostra `687fb44bc` (merge definitivo), `204417699` (reversão) e `e6bba4d0d` (primeiro merge). O teste usa datas fixas e congela o relógio em `2026-09-11 15:00:00Z`. O RELATO registra uma inteira verde em `15cde9d0a` e o anexo registra a falha atual. O primeiro commit vermelho e a causa última da diferença entre as execuções, seja fixture, regressão de código ou relógio fora do congelamento, ficam [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:28`, `app/ponto/tests/test_retratada_um_jeito.py:35`, `app/ponto/tests/test_retratada_um_jeito.py:238`, `app/docs/RELATO.md:5532`

**3. Cura na c1.** Zero falhas atribuídas à obra. O diff da c1 cobre o admin da Justificativa e seus selos. O ponto de investigação na main é a lista que chega ao filtro de órfãs no PDF. `app/ponto/admin.py:19`, `app/core/admin.py:92`, `app/core/tests/test_admin_so_leitura.py:75`, `app/ponto/tests/test_selo_aprovacao_encerra_origem.py:128`, `app/relatorios/pdf_espelho.py:573`

## 16/12 18:46 · sessao 968e75f9daff · API-RETIDOS-ROTULO · leitura · origem=Code

RESUMO: vermelho | bloqueia 0 | proximo: completar o dublê de tarefa com `pergunta_id=None` | onde: app/chamados/tests/test_e4b_c4_orm_protocolo.py:114

- **`test_RED_entrega_cerca_equivalente_nao_encobre_ato` — (c) fixture.** A chamada `_provar_entrega(None)` chega ao planejamento do backfill e lança `KeyError: 'pergunta_id'`. O item lido é `{'razao': 'batida_ausente', 'acoes': [{'de': 'sistema', 'acao': 'perguntar'}]}`. A chave `pergunta_id` está ausente. [Teste:186](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:186) · [Dublê:114](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:114) · [Planejamento:452](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:452) · [Exceção:98](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:98) [nao verificado]
- **`test_RED_entrega_leitor_aplica_enxerto_e_morde_na_assertion_do_ORM` — (c) fixture.** O mesmo item causa o mesmo `KeyError: 'pergunta_id'` em `ato_do_dia:98`, já na chamada inicial `_provar_entrega(None)`, antes da chamada com `ato_ignora_entrega`. [Teste:180](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:180) · [Dublê:114](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:114) · [Exceção:98](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:98) [nao verificado]

Antes da c3, o filtro por `rota == 'porta_app'` descartava esse item, pois o dublê omite `rota`. A c3 lê `i['pergunta_id']` no filtro de pertencimento mesmo com `pendentes_app` vazio. Isso expôs a fixture incompleta. O contrato da tarefa já inclui `pergunta_id`, com `None` para a instância sem pergunta. [Dublê:114](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:114) · [Filtro da c3:92](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:92) · [Contrato:46](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/services/tarefa_do_dia.py:46) · [Valor inicial:304](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/services/tarefa_do_dia.py:304)

A correção comum fica em `_provar_entrega`, no dublê montado por `preparar`. Acrescentar `pergunta_id=None` à instância `PERGUNTAR` preserva o cenário sem credor e as asserções de entrega. Resultado após a correção [nao verificado]. [Dublê:109](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:109) · [Asserções:255](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4_backfill.py:255)

## 16/12 18:45 · sessao b4140b8d69a6 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: Code revisar o registro por sítio | onde: app/ponto/tests/test_contract_no_batida_date.py:472

Atualizei `REGISTRO` e `CONTAGENS_REGISTRADAS` no único arquivo da entrega. O censo real mediu a troca de `apurar_por_fatia` B1 **2 → 0** por `_batidas_com_dia` B1 **0 → 1**. As ocorrências de derivação caíram de **109 → 108**. O total de pares de derivação ficou em **55 → 55**, e `DIVIDA_DIA_DA_BATIDA` em **48 → 48**. [Registro](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:248) · [Contagens](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:314) · [Dívida](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:446)

**RED-CERTO.** As duas asserções de registro falharam na base e passaram após a atualização. O mutante em memória substituiu `data_local(b.timestamp)` por `None` em `_batidas_com_dia`. As duas asserções voltaram a falhar, uma por medir **54** pares e a outra pela ausência da ocorrência registrada. [Mutante](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:222) · [Identidade](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:547) · [Ocorrências](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:569)

**Execução em memória.** Os **43 testes da catraca passaram**. No contrato de batidas, **10 passaram e 1 falhou**, com o mesmo RED na base e na cópia editada. O contrato aponta chamadas sem registro em `_batidas_com_dia` e `parear_turnos`, além de duas entradas obsoletas de `apurar_por_fatia`. Usei a substituição por `unittest.TestCase` documentada no arquivo. Execução com Django `SimpleTestCase` e testes com banco [nao verificado]. [Rito em memória](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:49) · [Asserção do contrato](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:472) · [Entradas obsoletas](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:374) · [Chamada em `parear_turnos`](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/turnos.py:1262) [nao verificado]

## 16/12 18:40 · sessao 2736335fba0d · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: Code revisar os registros congelados da catraca | onde: app/core/tests/test_medida_turno_do_par.py:547

A alteração ficou em `fechamento.py`. A geometria inicial e as batidas extras usam `_batidas_com_dia`. A carga de células e feriados usa os dias devolvidos para a primeira e a última marca, com um dia de margem em cada ponta. [fechamento.py:219](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:219) · [fechamento.py:230](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:230) · [fechamento.py:363](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:363)

Na sonda sem banco da fatia de **12/11**, a base e a cura carregaram as mesmas células de **09 a 16/11** e os mesmos feriados da fixture, em **09, 11, 12, 14 e 16/11**. O juiz recebeu a janela de **10 a 15/11** e a fatia reteve as mesmas seis batidas de **11 a 13/11**. O recorte coincide com o anexo `x_1`; a execução direta da v6_15 fica [nao verificado]. [fechamento.py:240](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:240) · [janelas.py:61](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/janelas.py:61)

O **RED-CERTO** falhou na base e passou na cura em memória. O mutante que restaurou `map(data_local, instantes)` nas extras ignorou o dia devolvido pela autoridade e carregou **09–11/11** quando o teste exigia **08–10/11**. O mutante que restaurou a conversão direta no lote separado da geometria também morreu, pois gravou no cache o dia do timestamp. Na sonda esparsa, usar os extremos da consulta fez a carga pedir também **08/11**. [fechamento.py:237](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:237) · [fechamento.py:364](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:364) [nao verificado]

A catraca mediu **55 → 55** derivações. Quatro das seis verificações selecionadas passaram em memória. As duas de registro exato ficaram vermelhas porque a projeção passou de `apurar_por_fatia` para `_batidas_com_dia`. O registro `DIVIDA_DIA_DA_BATIDA` continua com **48 entradas**. Testes com banco e suíte completa [nao verificado]. [test_medida_turno_do_par.py:135](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:135) · [test_medida_turno_do_par.py:547](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:547) · [test_medida_turno_do_par.py:569](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:569) · [test_contract_no_batida_date.py:446](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:446) [nao verificado]

## 16/12 18:20 · sessao 895ca96a35ab · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code rodar O85, aprovação individual e mypy | onde: app/ponto/services/fechamento.py:219

- **O85.** A fixture agora congela 12/11 às 20h em São Paulo, 23h UTC do mesmo dia. A base dava 13/11 em UTC. Os dois testes com banco ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–148`
- **TXT sem banco.** O recorte passou a buscar o import antes do `with` e executa a classificação e a conferência dentro do trecho transacional. Os dois testes passaram. Em memória, retirar `abertos_gravados` derrubou o teste do carimbo, e suprimir a recusa da HE derrubou o teste que exige zero chamadas a `count()`. `app/folha/views.py:136,209–261` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:54–81`
- **Razão da sobra.** O dublê compartilhado recebeu `marcas_da_borda_he=()`. Os quatro testes afetados passaram, com `_hoje` extraído da fonte para rodar o C11 sem Django. Retirar o campo do dublê reproduziu os quatro `AttributeError`. `app/ponto/tests/test_razao_sobra_fechamento.py:115–118` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:552` · `app/chamados/veredito_lavrado.py:95–104`
- **Aprovação individual.** O mock intercala a entrega uma vez, na classificação do fechamento lido. As chamadas seguintes seguem a função real. O ensaio do callback em memória reproduziu a recursão da base e confirmou uma única intercalação na cópia. O teste com banco fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306–360` · `app/ponto/views.py:1528–1530`
- **Catraca.** A contagem caiu de **57 para 55**. As três verificações da catraca e os três MORDE passaram em memória. Na comparação com a base, a fatia de **12/11** reteve as mesmas seis batidas de **11 a 13/11**. As cargas esparsas devolveram as mesmas células de **09 a 16/11** e a janela ampliada do juiz foi **10 a 15/11** nas duas versões. O ensaio detectou os mutantes que usam os extremos da consulta para carregar células ou limitam o juiz a `ini/fim`. `app/ponto/services/fechamento.py:219–259,462–470` · `app/core/tests/test_medida_turno_do_par.py:511,537,567,644,787,926`
- **Mypy.** A única alteração no motor foi anotar `pares_admitidos` na própria linha. O executável está ausente no ambiente local, então o resultado do mypy fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2892` · `app/core/tests/test_contract_mypy.py:19–26`

## 16/12 18:11 · sessao 2b4c63e7f58d · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | bloqueia 0 | proximo: corrigir os dublês, revisar os dois B1 da borda e obter o diagnóstico completo do mypy | onde: app/ponto/tests/test_par_pelo_turno_v6_volta15.py:117, app/ponto/services/fechamento.py:231, app/core/tests/test_contract_mypy.py:23

## Candidata e vizinhos

### O85 — dois testes de classe (c), relógio da fixture [nao verificado]

Ambos caem em `assertEqual(DIA, self.vinculo.data_fim)`. O esperado era **12/11/2026** e o gravado foi **13/11/2026**. A fixture congela `12/11 às 22h −03`, que corresponde a `13/11 às 01h UTC`. A view passa `datetime.date.today()` ao serviço, que persiste a data recebida. Fixar o relógio do teste num horário que caia em 12/11 nos dois fusos permite chegar aos asserts de O85. O ajuste fica na fixture, fora do motor. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:31` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–124` · `app/escala/views.py:283` · `app/colaboradores/services/vinculo.py:842`

| Teste | Resultado que o erro impediu de medir | [nao verificado]
|---|---|
| `test_o85_recebe_as_marcas_do_par_herdado_que_foi_creditado` | No 12×36 encerrado no feriado de 12/11, com `20h–00h` e `05h–09h`, o vão de 5 h permite a herança. O teste espera **480 min** no mensal, **480/0 min** nas diárias de 12 e 13/11 e os quatro IDs nas marcas julgadas. Valores efetivos [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–115,127–143` · `app/ponto/motor_calculo_v2.py:2937–2943` · `app/ponto/services/fechamento.py:608–613` |
| `test_controle_o85_conserva_quatro_horas_sem_vinculo` | Com `20h–00h` e `08h–12h`, o vão de 8 h deixa o segundo par no dia sem vínculo. O teste espera **480 min** no mensal e **240/240 min** nas diárias de 12 e 13/11. Valores efetivos [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–115,127–148` · `app/ponto/motor_calculo_v2.py:2906–2908` · `app/ponto/services/fechamento.py:1254–1258,1279–1308` |

### TXT sem banco — dois testes de classe (c), recorte AST [nao verificado]

Os dois recebem `StopIteration` em `_executar_ato`. O teste procura um `ImportFrom` de `ponto.services.fechamento` **dentro** do `with` transacional. Na cópia, esse import está antes do `with`. O recorte termina antes de executar a classificação ou a conferência. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:51–65` · `app/folha/views.py:136,209–216`

- `test_RED_carimbo_txt_le_turnos_gravados_em_ambos_os_sentidos` esperava travas `{1: (), 2: ('turno_aberto',), 3: ()}`, todos com status `entra` e uma consulta de carimbo com `[1]`. Valores efetivos [nao verificado]. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:68–73`
- `test_RED_conferencia_he_bloqueia_antes_de_contar_o_carimbo` esperava a resposta sentinela da recusa e zero chamadas a `count()`. A cópia põe a recusa antes de `_apv.count()`. A execução desse trecho pelo teste [nao verificado]. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:75–78` · `app/folha/views.py:250–261`

### Razão da sobra — quatro testes de classe (c), dublê incompleto [nao verificado]

O `SimpleNamespace` que dubla `apurar_por_fatia` omite `marcas_da_borda_he`. O contrato real de `_Apuracao` fornece `()` por padrão, e o fechamento lê o campo diretamente. O valor visto pelos quatro testes foi `AttributeError` antes da gravação. O ajuste é completar o dublê compartilhado. `app/ponto/tests/test_razao_sobra_fechamento.py:115–127` · `app/ponto/services/fechamento.py:105,1189`

| Teste | Esperado que ficou sem avaliação | [nao verificado]
|---|---|
| `test_exportada_sem_guarda_avisa_com_turnos_antes_e_depois` | Gravar `0` e emitir um aviso ao DP para `1:2026-11` com `pago 1 -> devido 0`. `app/ponto/tests/test_razao_sobra_fechamento.py:140–146` |
| `test_exportada_sem_guarda_com_mensal_igual_nao_avisa` | Gravar `0` sobre `0` e manter a lista de avisos vazia. `app/ponto/tests/test_razao_sobra_fechamento.py:153–154` |
| `test_grava_so_o_turno_que_a_sobra_nao_cobre` | Gravar `1` turno aberto. `app/ponto/tests/test_razao_sobra_fechamento.py:176–180` |
| `test_RED_batida_sem_foto_veta_o_mesmo_turno_ao_gravar_e_exibir` | Obter `(0, 0, 0, False)` para gravado, tela, PDF e calendário. O escritor levanta o erro antes do assert da tupla. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:552–556` |

### Aprovação individual — classe (c), mock reentrante

`test_aprovacao_individual_preserva_mensal_e_diaria_depois_da_entrega` recebe `RecursionError`. A view chama a classificação com `fechamentos=[_lido]`. O `side_effect` intercepta a chamada, recalcula e dispara `regerar_txt_dominio --aplicar`. No ramo elegível, o comando chama o mesmo mock com `fechamentos=gravados`, o que dispara o comando de novo. O ponto do ajuste é limitar a intercalação à classificação da aprovação. O assert esperava `ok=True`, HE50 de **4 h no mensal e 2 h em cada diária**, status aprovado pelo autor e `[400]` na rubrica `0150` do TXT. Valores finais [nao verificado]. `app/ponto/views.py:1528–1530` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:319–339,344–355` · `app/folha/management/commands/regerar_txt_dominio.py:117–118,150–155`

### Catraca — duas falhas da medição real e três falhas no cenário de mutação

O registro congela **55** derivações. Na cópia, `_contexto_da_fatia_he.carregar` e `_contexto_da_fatia_he.julgar` têm duas chamadas `data_local(...timestamp)` cada, fora do registro congelado. Elas delimitam a carga e a janela entregue ao juiz. O detector B1 conta essas chamadas pela forma da expressão. A medição sustenta a alteração no inventário. Um dia de jornada ou valor financeiro errado por causa dessas chamadas fica [nao verificado]. A catraca exige revisar a alta na origem. `app/core/tests/test_medida_turno_do_par.py:135,314–316,499–505` · `app/ponto/services/fechamento.py:224–239,248–256` · `app/core/medida_turno_do_par.py:217–226,425–428`

| Teste | Classe e causa | [nao verificado]
|---|---|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | **(d)**. `assertEqual` esperava o dicionário congelado e recebeu outro. A diferença visível inclui `_contexto_da_fatia_he.carregar/B1: 2`, ausente no registro. Diff integral do anexo [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:314–316,553–569` · `app/ponto/services/fechamento.py:231–232` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | **(d)**. `assertLessEqual` recebeu **57** contra limite **55**, com `derivacoes_de_dia SUBIU`. O contrato estrutural falhou. Erro de cálculo pela regra [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:135,499–505,537–549` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | **(c)**. O mutante usa a cópia real como base. A catraca trava em **57 ≤ 55** antes de conferir `civil` em B2 e `adaptador` em A2. Esperava passar a catraca e encontrar os dois candidatos. `app/core/tests/test_medida_turno_do_par.py:502,514–535,787–793` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | **(c)**. A mesma base trava em **57 ≤ 55**. Esperava passar a catraca numérica, encontrar `novo` na composição do juiz e obter a exceção de composição com `MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:502,523–535,644–651` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | **(c)**. O subteste reduz **57 para 56**. A comparação com **55** ainda dá `SUBIU`, e `assertRaisesRegex` esperava `MESMO commit`, a mensagem de uma baixa. Com a base registrada, a redução simulada seria **55 para 54**. `app/core/tests/test_medida_turno_do_par.py:135,499–505,926–932` |

### Mypy — classe (d), diagnóstico truncado

`test_mypy_zero` viu **código de saída 1** e esperava **0**. As cinco linhas visíveis em `turnos.py` são notas `annotation-unchecked`. O assert imprime apenas os sufixos de stdout e stderr, e o trace colado termina nas notas. O diagnóstico que causou o retorno 1, seu arquivo de origem e a atribuição à volta 15 ficam [nao verificado]. `app/core/tests/test_contract_mypy.py:19–26` · `app/ponto/turnos.py:1694,1711–1712,1817–1818`

## RED histórico de v6.14c em x_4

Para os 17 nomes do RED histórico, x_4 traz a lista de falhas. O assert que efetivamente caiu, a exceção e o valor visto naquele hash ficam **[nao verificado]**. A classe histórica é **(d)**. Estes são os esperados localizáveis na cópia lida. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62,91,136,145,150,199,220,243` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136,158,173,180,199,242,256,272,282`

| Teste | Esperado na cópia | [nao verificado]
|---|---|
| `test_quatro_pares_pertencem_a_novembro_antes_do_recorte` | Quatro pares no dia do corte, **5.100 min em novembro e 0 em dezembro**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62–78` |
| `test_borda_sem_fecho_preserva_lavras_e_abre_uma_discussao_ao_dp` | Zero colaboradores processados nos dois POSTs, **4 h** no mensal e na diária, uma discussão de borda ao DP. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91–111` |
| `test_o85_recebe_as_marcas_do_par_herdado_que_foi_creditado` e `test_controle_o85_conserva_quatro_horas_sem_vinculo` | Vigência até 12/11, diárias de **480/0** e **240/240 min**, respectivamente. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:124,127–148` |
| `test_sim_da_gestao_preserva_o_marco_do_c9_com_saida_desativada` | **1.020 min** trabalhados, ponta pendente de **360 min** e, após o sim, HE50/HE100 de **120/240 min**, com base de **660 min**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:150–173` |
| `test_vazio_na_madrugada_nao_prorroga_o_noturno` | Noturno de relógio **90/0 min** por par, **102,86 min** legais na diária e **1,71 h** no mensal. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:192–202` |
| `test_pausa_curta_preserva_o_desconto_financeiro_da_jornada_ate_seis_horas` | **300 min** trabalhados, **60/0 min** de HE50/HE100 e **0 min** de desconto. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:209–222` |
| `test_post_reapura_a_foto_quando_a_gestao_relavra_antes_da_escrita` | HE100 do mensal e da diária passa de **8/8 h a 0/0 h** e termina em **0/0 h**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243–263` |
| `test_regerador_recusa_matricula_que_so_entra_na_apuracao_ate_relavra` e `test_post_recusa_matricula_que_so_entra_no_gravado_ate_relavra` | Recusa por `divergem`, sem emissão enquanto as matrículas divergirem. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:126–129,136–163` |
| `test_post_recusa_sem_foto_quando_rubrica_gravada_esta_fora_do_catalogo` e `test_regerador_recusa_sem_foto_quando_rubrica_gravada_esta_fora_do_catalogo` | Recusa com `1 colaborador(es) sem resposta`, sem emissão. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:173–187` |
| `test_retry_recupera_novo_do_regerador_que_a_tela_ja_substituiu` | POST com valor **100**, `OSError` simulado na publicação e retry `IDENTICO` recuperando o `NOVO` de valor **50**. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:199–220` |
| `test_post_avisa_dp_uma_vez_mesmo_recusando_o_txt` e `test_aplicar_avisa_dp_uma_vez_mesmo_recusando_o_txt` | Recusa por falta de resposta, um aviso ao DP mesmo com retry e lavras preservadas. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:232–270` |
| `test_aviso_da_pessoa_isenta_sobrevive_a_recusa_no_registro` e `test_aviso_da_pessoa_isenta_sobrevive_ao_layout_recusado_no_aplicar` | Aviso ao DP sobrevive à `Recusa final do registro` no POST e ao `CommandError` de `rubrica inválida` no `--aplicar`. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:272–292` |

Nenhuma falha da candidata ou dos vizinhos demonstrou classe **(a)** ou justificou corrigir esperado financeiro por classe **(b)**. Os ajustes identificados ficam nos testes, fora dos pontos de intervenção do motor. Usei a tabela 2 reproduzida em x_6. O arquivo indicado em `logs/PAR-PELO-TURNO/lei_v6_9a/x_04_gabarito_e_tabela_2.md:41–63` e os resultados após os ajustes ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:124` · `app/ponto/tests/test_razao_sobra_fechamento.py:115–118` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:53–59` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:319–339`

## 16/12 18:09 · sessao 65480c5f4210 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: repetir a volta em cópia limpa | onde: bin/tests/test_volta_intermediaria_rc.sh:10

A volta deve ser descartada pelo rito (`rc 3`). Usei `TMPDIR` dentro de `bin/` e o selo criou arquivos temporários `.log` e `.bak` ignorados pelo Git. O `trap` removeu esses arquivos ao encerrar. `.gitignore:10,35` `bin/tests/test_volta_intermediaria_rc.sh:10–11,29–30,48`

O diff de `x_2` ficou aplicado aos quatro arquivos, sem trechos omitidos por dependência de ACORDA, colheita ou trilha. `bin/volta_intermediaria.sh:15–101` `bin/suite.sh:269–277,362,849` `bin/suite_impacto.py:296–306` `bin/tests/test_volta_intermediaria_rc.sh:24–128`

- **RED na base:** a referência inexistente devolveu `1`, deixou o log sem `VOLTA_INFRA` e chamou a suíte simulada. Com a cura, devolveu `71`, gravou `VOLTA_INFRA` e pulou a suíte. `bin/volta_intermediaria.sh:49–69,87–100` `bin/tests/test_volta_intermediaria_rc.sh:24–36`
- **Mutante:** acrescentei `ruff_rc == 71` à condição de vermelho em uma cópia do script. A asserção falhou porque a volta devolveu `1` e gravou `VOLTA_VERMELHA`, mesmo com a suíte pulada. `bin/tests/test_volta_intermediaria_rc.sh:71–82`

O selo local passou com consultas Git em leitura e preparação da fixture simulada. A suíte real, a certificação do Code e do Opus e o efeito em produção ficam [nao verificado]. `bin/tests/test_volta_intermediaria_rc.sh:13–22,94–128`

O commit com `LEI-AKITA` ficou pendente pela proibição explícita de `git commit` no brief. [nao verificado] [nao verificado]

## 16/12 18:09 · sessao 1c104f1c45c8 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus | onde: app/api/views_mensageria.py:229

- **API.** Frota, foto da empresa e consulta ao vivo voltaram a publicar a rescisão em `bloqueios`. Ela continua em `modulo_proprio`, fora da contagem de `retidos`. `app/api/views_mensageria.py:229`, `:280`, `:292`
- **Backfill.** A rota do dia só indica quando consultar o app. A exclusão exige que a própria pergunta esteja entre as pendentes e tenha a ação `Responder`. No teste misto, A sai e B continua candidata à reabertura. `app/chamados/management/commands/backfill_fio_morto_e4b.py:91` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:83`

**RED-CERTO.** Os dois testes novos falharam por asserção na base `15604d825` e passaram com a correção. Os mutantes em memória reproduziram as mesmas falhas:

- Restaurar o filtro `FORA_DA_CONTA` em `bloqueios` da frota derrubou `nao_sao_pendencia_rescisao` de `1` para `0`. O teste chamou `prontidao_da_folha` real com dublês de cache e cliente HTTP. `app/api/tests/test_prontidao_folha_rotulos.py:90` `mensageria/nucleo/ferramentas.py:1289`
- Substituir a condição por pergunta pela rota `porta_app` do dia fez a lista de candidatas voltar de `[31]` para `[]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:83`

Passaram **16 testes dos dois arquivos com dublês** e **52 testes do E4B sem banco**. Integração via Django e suíte completa [nao verificado]. `app/api/tests/test_prontidao_folha_rotulos.py:18` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:24` `app/chamados/tests/test_e4b_classe_e_memoria.py:1`

**Commit pendente.** A regra da volta veda `git commit`. Linha preparada conforme `CLAUDE.md:59`: [nao verificado]

```text
LEI-AKITA: origem=classificar_export e C19, testemunha=prontidao_da_folha e consulta_do_app, RED=ressalva de rescisao e oferta por pergunta, quem-mais-le=mensageria/eval/tarefa_do_dia, juizes novos=0, padrao=Single Source of Truth
```

_3346 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
