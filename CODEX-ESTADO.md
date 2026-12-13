# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 04:09** · publicado em **13/12/2026 04:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 04:09 · sessao 9924d86d1b22 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | proximo: exigir contagem exata na l7e e repor as duas guardas perdidas no diff acumulado | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:166

**Bloqueios**

1. **l7e — D1 aceita uma contagem errada.** `confere` procura um trecho da saída. `11 titulo(s) julgavel(is) com hora, 1 no futuro` contém o trecho que começa em `1 titulo(s)`. Um mutante que imprima `11` sempre que a contagem real for `1` passa pelos 60 casos em Git e pelos 3.600 simulados, inclusive pelos vermelhos com a acusação correta. A entrega exige exatamente um julgável por caso. `x_pedido.md:18` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:110` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:127` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:166`
2. **Diff acumulado — baixa diferida pode sair verde sem varrer `.esteira`.** Na main, a ausência do diretório exigido dava vermelho. Na candidata, uma worktree com `.git` em arquivo e sem `.esteira` segue só com os três pacotes sintéticos. O executor de selos reconhece essa topologia de worktree. A prova sintética valida o filtro, mas deixa o universo de pacotes por verificar. `07659dc8a:bin/tests/test_baixa_diferida_host.sh:27` · `bin/tests/test_baixa_diferida_host.sh:32` · `bin/tests/test_baixa_diferida_host.sh:47` · `bin/suite_impacto_host.sh:39`
3. **Diff acumulado — a migração do selo do alarme perdeu o veto a chamadas em `bin/`.** Reintroduzir uma execução por `bash` de `alarme_sem_fatia.sh` no `placar_code.sh` cairia na varredura da main. O sucessor só procura chamadas nas duas agendas e aceita falha de `crontab -l` por padrão. A retirada do alarme de ociosidade foi autorizada, e a lápide registra a migração dos casos do alarme antigo. `07659dc8a:bin/tests/test_alarme_vigia_a_sessao.sh:55` · `bin/placar_code.sh:362` · `bin/tests/test_fabricante_seco.sh:215` · `bin/tests/test_fabricante_seco.sh:240` · `app/docs/LAPIDES.md:995`

**Hora do RELATO.** O bloqueio anterior de 116–120 minutos está fechado no desenho. A matriz tem seis classes, dez minutos por classe em commits-raiz próprios e os 60 segundos por minuto no mesmo `julga` com `blame` simulado. O delta preserva as três formas, os rascunhos, o teto do host e o fixture com o futuro na linha 10389. A decisão inteira segue aberta pela contagem do item 1. `x_laudo_anterior.md:3` · `x_delta.txt:5` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:148` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:242` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:251` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:278` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:286`

**Causa e prova.** O par fornecido mostra main `rc=1` com zero títulos e candidata `rc=0` com dois julgáveis e zero futuros. O padrão antigo exigia a data logo após `##`. Os dois títulos usam data entre parênteses e hora no início, formas que a candidata passou a ler. O retorno bruto do `blame` da main fica [nao verificado]. A entrega registra 22,94 s em raiz somente leitura e 14,30 s na gravável. Os resultados brutos dos mutantes e o `git status` antes/depois ficam [nao verificado]. `x_provas.txt:1` · `x_provas.txt:5` · `x_provas.txt:11` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:25` · `app/docs/RELATO.md:10282` · `app/docs/RELATO.md:10389` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:37` · `x_entrega.md:5`

**Escrita e falhas.** No selo da hora, as escritas explícitas ficam no `mktemp`, as provas usam instantes fixos e só a leitura do RELATO vivo usa o relógio da execução. Falha no preparo do Git, `blame` indisponível e zero julgáveis dão vermelho. O opt-in real da sonda continua podendo gravar no workspace e nos logs externos à pasta do selo, pelo mesmo caminho já chamado na main. `bin/tests/test_hora_da_secao_nao_e_futura.sh:18` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:53` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:117` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:172` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:302` · `07659dc8a:bin/tests/test_codex_sonda.sh:294` · `bin/tests/test_codex_sonda.sh:312` · `bin/tests/prova_codex_pergunta_real.sh:187` · `bin/codex_pergunta.sh:853` · `bin/codex_pergunta.sh:996`

**FILA.** O mutante histórico `-L 10282,10282` cai no fixture curto por pedir uma linha inexistente. O fixture longo cobre a perda silenciosa por outro caso. Um mutante que ignore apenas futuros longos da forma legada às `20:xx` escaparia da matriz fixa. A main podia pegá-lo com geração e autoria às `18:31` e título `20:3x`, a `+119 min`. Outras horas ficaram expressamente fora da garantia. A falha de limpeza do `trap` também já podia preservar o verde na main. `x_laudo_anterior.md:9` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:19` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:150` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:242` · `x_decisao_do_laco.md:39` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:60` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:63` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:72`

## 13/12 04:07 · sessao 86ba039cee81 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: vermelho | proximo: medir o selo isolado com o GET antes e depois de `respondida_em` | onde: app/core/tests/test_selo_performance.py:340

O anexo registra **94 consultas contra teto 55**. Os 39 são o excesso sobre o teto. A contagem da rodada verde e a origem das 94 consultas [nao verificado]. O selo registra 48 como medição histórica de outra fixture, com 14 dias. `x_vermelho.txt:25`, `app/core/tests/test_selo_performance.py:239`.

## 1. De onde saem as consultas

O selo faz login como superusuário, prepara os dados e aquece a rota com um GET. Mede só o segundo GET, incluindo middleware e renderização. O GET abre o mês corrente para **um** dos três colaboradores da fixture. `app/core/tests/test_selo_performance.py:286`, `app/core/tests/test_selo_performance.py:332`, `app/core/tests/test_selo_performance.py:409`, `app/colaboradores/urls.py:24`, `app/colaboradores/services/calendario.py:290`.

| Origem | Contagem e condição |
|---|---|
| Sessão, usuário e cadastro | Sessão em banco e leitura do usuário autenticado. Na view, **1** busca do colaborador com posto e praça, **1** leitura lazy da empresa. As checagens de ação do superusuário saem antes da consulta de permissões. `app/config/settings/base.py:54`, `app/config/settings/base.py:143`, `app/colaboradores/views.py:2032`, `app/colaboradores/services/calendario.py:309`, `app/colaboradores/mixins.py:322`. |
| Células, vínculos, batidas e grade | `CargaDaJanela` faz **3** consultas iniciais, de células, vínculos candidatos e todos os vínculos, mais **1 em lote** se faltarem vínculos geradores. Parear lê **1** lote de batidas e, havendo histórico no recorte, **1** lote de células da geometria. O vínculo ativo custa **1** à parte. Uma batida sem foto de sobras aciona a grade viva, com leituras adicionais de folgas, cobertura e justificativas. A grade da célula e o status recebem a carga já montada. `app/ponto/turnos.py:3321`, `app/escala/alimentacao.py:150`, `app/ponto/turnos.py:3167`, `app/ponto/turnos.py:3211`, `app/colaboradores/services/calendario.py:391`, `app/escala/services/leitor_celula.py:314`, `app/escala/utils.py:1565`, `app/escala/utils.py:1293`, `app/escala/utils.py:1319`, `app/colaboradores/services/calendario.py:477`, `app/colaboradores/services/calendario.py:731`. |
| Feriados, folgas e ausências | Feriados da janela **1**, mais **1 por dia feriado** para buscar o nome. Folgas do ativo **1** se houver vínculo. A precedência lê ausências e folgas lançadas em **2** lotes, com recarga condicional de vínculos e folgas se a foto passada não cobrir a janela ou faltar geradora. Coberturas de cobrança e folha e ausências decididas são **3** leituras da janela. O fallback de certos ciclos pode consultar feriado por dia previsto. O 12×36 da fixture fica fora dessa regra de feriado virar folga. `app/core/feriados.py:96`, `app/core/feriados.py:108`, `app/colaboradores/services/calendario.py:632`, `app/colaboradores/services/calendario.py:643`, `app/colaboradores/services/calendario.py:680`, `app/ponto/precedencia.py:206`, `app/ponto/precedencia.py:273`, `app/ponto/precedencia.py:309`, `app/ponto/precedencia.py:411`, `app/escala/models.py:31`, `app/escala/models.py:1508`. |
| Batidas, trilha e presença | Retratadas **1** por janela, mais até **2** lotes de trilha se houver alvos. Veredito humano **0 ou 1** lote de trilha. Dentro do laço, flip **1 por dia com batida**, procedência **1 por dia com batida de origem em pergunta**, e `PingGeo` **1 a 4 por entrada**. A fixture declara uma entrada por colaborador, sem `PingGeo` ou origem em pergunta no trecho de criação. `app/colaboradores/services/calendario.py:373`, `app/ponto/services/retratar_humano.py:52`, `app/ponto/services/veredito_celula.py:111`, `app/colaboradores/services/calendario.py:737`, `app/ponto/services/flip_batida.py:83`, `app/ponto/services/procedencia_batida.py:65`, `app/colaboradores/services/calendario.py:821`, `app/ponto/presenca.py:64`, `app/core/tests/test_selo_performance.py:309`. |
| Chamados e Resolver dia | **3** consultas para indexar chamados, mais **1 por filho** que precisa checar o pai vivo. Perguntas **1**, mais **1** para decisões se houver perguntas. A vitalidade é chamada **por pergunta**, sem carga. O Resolver consulta a tranca dos candidatos e, se houver oferta com perguntas vivas, carrega a tarefa e avalia a aplicação das respostas disponíveis. `app/colaboradores/services/calendario.py:561`, `app/chamados/models.py:876`, `app/colaboradores/services/calendario.py:601`, `app/colaboradores/services/calendario.py:125`, `app/colaboradores/services/calendario.py:146`, `app/chamados/services/tarefa_do_dia.py:563`. |
| Dinheiro e dias em aberto | **1** leitura de `DiaPago`. Para dias em aberto, a autoridade lê batidas, feriados, células, vínculos, folgas e efeitos de ausências. A régua é montada **por fatia de vigência**, e o previsto e o intervalo chegam ao motor pré-carregados. `folha_manda` lê as faltas decididas e consulta o turno vivo se a apuração devolveu candidato aberto. `app/colaboradores/services/calendario.py:423`, `app/ponto/services/dia_pago.py:901`, `app/ponto/services/espelho.py:375`, `app/ponto/services/espelho.py:1058`, `app/ponto/services/espelho.py:1148`, `app/ponto/services/espelho.py:1188`, `app/relatorios/cartao_pela_celula.py:415`, `app/relatorios/cartao_pela_celula.py:448`. |

## 2. O que as obras acrescentam ao GET

- **INTERVALO, 0 consultas novas no caminho mostrado.** O `SELECT` novo de tipos vigentes ocorre no Plano de Escalas para DP. A validação nova entra por `clean` e `save`. O leitor de intervalo usado na apuração continua no ramo padrão de `intervalo_cadastrado`, com `cadastro=False`. A escala fixa 07–19 com pausa 12–13 é criada antes dos GETs medidos. `app/escala/views.py:121`, `app/escala/models.py:357`, `app/escala/models.py:920`, `app/ponto/juiz_batida.py:136`, `app/ponto/calculador/periodo.py:514`, `app/core/tests/test_selo_performance.py:291`.
- **RAIOX e ATOMICIDADE, 0 nas entradas localizadas.** O Raio-X da folha tem GET próprio. O badge de chamados é lazy, e o partial do calendário não o consome. O calendário lê `flips_de`, enquanto o `atomic` e o `select_for_update` ficam em `flip_tipo`. A trava da foto de folgas fica na escrita. A atribuição exaustiva a RAIOX, ATOMICIDADE e AUSENCIA requer os diffs dessas obras [nao verificado]. `app/folha/urls.py:27`, `app/core/context_processors.py:154`, `app/templates/colaboradores/calendario_partial.html:69`, `app/ponto/services/flip_batida.py:10`, `app/ponto/services/flip_batida.py:77`, `app/escala/folgas.py:654`.

## 3. Como o mesmo código pode variar

**O primeiro suspeito é o corte de `respondida_em`.** O selo usa `tick=True` e grava as três respostas da pessoa com o mesmo `timezone.now()` no `setUpTestData`. Cada GET tira seu próprio `agora`. Um GET anterior ao carimbo lê as três como pendentes. Isso pode tirar a vitalidade do retorno rápido de pergunta respondida, acionar `classificar_falta` por pergunta e, se o dia for ofertado, montar a carga do Resolver. A virada civil de dezembro, por si, fica fora desse relógio de setembro. A ordem real dos instantes na rodada vermelha [nao verificado]. `app/core/tests/test_selo_performance.py:281`, `app/core/tests/test_selo_performance.py:323`, `app/colaboradores/views.py:2043`, `app/chamados/models.py:4881`, `app/chamados/juizes.py:1637`, `app/chamados/juizes.py:1685`, `app/colaboradores/services/calendario.py:146`.

No ramo diurno com uma batida na janela e sem célula disponível, contam-se **7 SELECTs por pergunta** nesse classificador: célula **1**, ausência **1**, vínculo vigente **2**, e batida, células e vínculos do pareador **3**. São **21** se as três percorrerem esse ramo. A carga adicional do Resolver tem **6 SELECTs já na entrada** com perguntas presentes, antes dos efeitos, fila, trancas e demais leituras condicionais. Isso dá uma assinatura verificável. Que essa assinatura componha as 94, e quanto acrescente no total nessa fixture, [nao verificado]. `app/escala/servico_jornada.py:263`, `app/escala/servico_jornada.py:349`, `app/escala/servico_jornada.py:41`, `app/escala/servico_jornada.py:403`, `app/ponto/turnos.py:3167`, `app/ponto/turnos.py:3209`, `app/ponto/turnos.py:3223`, `app/chamados/services/tarefa_do_dia.py:563`.

- **Cache e predecessor.** O catálogo de ausências é de módulo, usa `monotonic()` e custa **+1 SELECT por recarga**. Um teste anterior pode deixar o catálogo carregado, inclusive com conteúdo de sua transação. Pautas custa **+2 SELECTs mais 1 por departamento** quando o badge do usuário está frio. O primeiro GET normalmente aquece ambos. Os memos de vitalidade, tranca e turnos citados na rota são de instância ou da carga. Um predecessor específico, ou contribuição de `ContentType`, `Site` ou `lru_cache` às 94 [nao verificado]. `app/ponto/catalogo/ausencias.py:240`, `app/ponto/catalogo/ausencias.py:257`, `app/ponto/tests/test_cadastro_tipo.py:12`, `app/pautas/context_processors.py:24`, `app/pautas/services.py:42`, `app/pautas/services.py:400`, `app/chamados/juizes.py:999`, `app/chamados/juizes.py:1287`, `app/ponto/turnos.py:3350`.
- **Relógio fora do selo.** Há migrations que usam a data real para ajustar prazo de ausências existentes. Vínculo, âncora, batida e respostas do selo são montados na fixture. Efeito dessas migrations ou da virada de dezembro na contagem [nao verificado]. `app/ponto/migrations/0059_a4_d0_no_primeiro_dia_do_cron.py:26`, `app/core/tests/test_selo_performance.py:296`, `app/core/tests/test_selo_performance.py:323`.

## 4. Menor prova

Em checkout registrado na pista, rodar o mesmo recorte na árvore completa e na árvore sem INTERVALO. `bin/suite.sh:26`, `bin/suite.sh:665`.

```bash
bin/suite.sh --dir "$CHECKOUT" --parallel 1 --only \
  core.tests.test_selo_performance.SeloPerformanceTest.test_calendario
```

No executor de teste, manter a mesma fixture e controlar **o `agora` dos dois GETs** em duas passagens, `respondida_em − 1 s` e `respondida_em + 1 s`. Registrar `respondida_em`, `agora`, status HTTP dos dois GETs e contagem de SQL por tabela e origem, especialmente `_pergunta_viva_calc`, `classificar_falta`, `carga_da_tarefa`, `TipoAusencia` e Pautas. `CONGELAR_EM` é a variável do runner para controlar o relógio externo. A pista recebe SHA, paralelismo e labels, então o controle do instante e a sonda precisam rodar no executor. Se os dois instantes produzirem a mesma assinatura, manter o instante fixo e comparar método isolado, classe inteira em série e só então o recorte com o predecessor suspeito, no mesmo processo. `app/core/tests/test_selo_performance.py:340`, `app/core/runner_quarentena.py:98`, `bin/suite.sh:665`, `app/colaboradores/services/calendario.py:601`, `app/colaboradores/services/calendario.py:146`.

## 5. Cura na origem

- **Produto.** O GET tem N+1 demonstráveis pelo código. Pré-carregar `pings_por_batida` para todas as entradas, e carregar flips, procedência, pais de chamados e nomes de feriado uma vez por janela. Para a vitalidade, alimentar o C6 em lote com a carga que já existe, seguindo o caminho de `carga_da_vida`. A parcela de cada N+1 nas 94 [nao verificado]. `app/ponto/presenca.py:19`, `app/colaboradores/services/calendario.py:737`, `app/colaboradores/services/calendario.py:821`, `app/chamados/models.py:889`, `app/ponto/precedencia.py:411`, `app/chamados/services/carga_pergunta_viva.py:67`.
- **Selo.** Fixar o instante das respostas explicitamente antes do GET no caso respondido e montar um caso pendente separado. Afirmar `200` também no GET medido e controlar o estado do catálogo se a comparação for de cache. Isso preserva o teto **55** e faz cada medição exercitar o ramo que a fixture declara. `app/core/tests/test_selo_performance.py:257`, `app/core/tests/test_selo_performance.py:323`, `app/core/tests/test_selo_performance.py:340`, `app/ponto/catalogo/ausencias.py:261`.

## 13/12 04:03 · sessao d802e1efa8de · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 8 | proximo: corrigir os verdes falsos, isolar os repos de prova e repetir os pares | onde: bin/tests/test_handoff_sessao.sh:45

### Bloqueios

1. **Handoff pode aceitar a própria cópia como raiz instalada por outro caminho.** Na jaula, `_instalada` usa o campo 4 de `mountinfo` como caminho absoluto e confirma apenas o diretório Git comum. Se `/home` for uma montagem separada, a origem pode sair sem `/home`. Se o caminho resultante for um alias para a worktree julgada, ele devolve o mesmo Git comum e passa. Um `settings.json` apontando para esse alias fica verde, pois o negativo troca o caminho pelo valor literal de `RAIZ`. Cenário demonstrado por leitura. Ocorrência no host [nao verificado]. `bin/tests/test_handoff_sessao.sh:45`, `bin/tests/test_handoff_sessao.sh:110`, `bin/suite_impacto_host.sh:39`

2. **O segundo negativo do handoff pode julgar o arquivo do primeiro.** Os dois casos de raiz escrevem no mesmo `settings.json` e exigem a mesma mensagem. Se a segunda abertura para escrita falhar e o primeiro arquivo continuar legível, `_confere` relê o primeiro defeito e o caso da `RAIZ` literal sai verde sem ter sido plantado. `bin/tests/test_handoff_sessao.sh:103`, `bin/tests/test_handoff_sessao.sh:110`

3. **O selo do hash perdeu a execução na árvore julgada.** Ele executa o `arvore_hash.sh` real, copiado byte a byte, inclusive numa worktree ligada. Todos os casos, porém, usam árvores pequenas. Uma mudança no instrumento que saia com `rc=1` sem imprimir ao encontrar `app/docs/HANDOFF-SESSAO.md` derrubaria a main na árvore julgada e passaria nas fixtures novas, onde esse arquivo inexiste. `x_laudo_anterior.md:5`, `app/docs/HANDOFF-SESSAO.md:5`, `bin/tests/test_suite_uma_vez_por_arvore.sh:25`, `bin/tests/test_suite_uma_vez_por_arvore.sh:80`, `bin/tests/test_suite_uma_vez_por_arvore.sh:112`

4. **O caso de estabilidade ainda descarta o rc da segunda leitura.** Se o instrumento devolver o mesmo hash na segunda chamada e sair com `rc=1`, `_hash` rejeita a medida, mas o `if` compara apenas o texto e aceita a estabilidade. `bin/tests/test_suite_uma_vez_por_arvore.sh:37`, `bin/tests/test_suite_uma_vez_por_arvore.sh:56`

5. **O selo do hash acrescenta operações que podem executar `post-checkout` do host.** Os clones e o `worktree add` herdam `core.hooksPath` global ou de sistema. Um hook efetivo pode escrever fora da pasta temporária ou fazer a prova falhar. A própria fatia isola esse caminho no selo do hook. Execução de hook externo ou dano no host [nao verificado]. `bin/tests/test_suite_uma_vez_por_arvore.sh:19`, `bin/tests/test_suite_uma_vez_por_arvore.sh:83`, `bin/tests/test_suite_uma_vez_por_arvore.sh:103`, `bin/tests/test_suite_uma_vez_por_arvore.sh:113`, `bin/tests/test_hook_nao_e_copia.sh:58`

6. **O selo do hook descarta a configuração de comando antes de julgar o hook real.** O `unset` de todas as variáveis Git locais também elimina `GIT_CONFIG_PARAMETERS` e `GIT_CONFIG_COUNT`. Numa worktree ligada com wrapper bom no diretório comum e um `core.hooksPath` de comando apontando para uma cópia ruim, a candidata julga o wrapper e fica verde. A main ficaria vermelha pelo caminho fixo sob o arquivo `.git`. Para desvios persistentes, há também o verde esperado em que o hook efetivo é bom e o caminho fixo da main está ausente ou ruim. Para o mesmo texto lido, os três vetos e o teto de 12 linhas permanecem. `bin/tests/test_hook_nao_e_copia.sh:24`, `bin/tests/test_hook_nao_e_copia.sh:28`, `bin/tests/test_hook_nao_e_copia.sh:36`, `bin/tests/test_hook_nao_e_copia.sh:50`, `x_laudo_anterior.md:7`

7. **O disjuntor preservou os casos, mas reduziu a árvore visível para quatro deles.** Os quatro ainda executam o wrapper real com as mesmas asserções, agora numa raiz montada com um subconjunto de arquivos. Uma falha do wrapper condicionada à presença de `app/docs`, por exemplo, seria exercitada pela main numa árvore gravável e ficaria fora desses quatro casos na candidata. `app/docs/HANDOFF-SESSAO.md:5`, `bin/codex_pergunta.sh:109`, `bin/tests/test_disjuntor.sh:1392`, `bin/tests/test_disjuntor.sh:1856`, `bin/tests/test_disjuntor.sh:1877`, `bin/tests/test_disjuntor.sh:1908`

8. **O negativo da base do disjuntor introduz um `rm` sem conferir o destino resolvido.** `_base_rel` fornece o nome e o `rm -f` o concatena à raiz de prova. Um valor relativo com componentes `..` pode resolver fora da pasta temporária. O `BASE` fornecido está dentro da árvore. Apagamento externo nesta versão [nao verificado]. `bin/tests/test_disjuntor.sh:1855`, `bin/tests/test_disjuntor.sh:1861`, `bin/tests/test_disjuntor.sh:1898`, `bin/relato_afirma_com_prova.py:54`

### Quatro bloqueios anteriores e prova pareada

| Selo | O que a volta corrigiu na causa |
|---|---|
| Handoff | Recuperou o contexto Git, documentos e logs da árvore julgada. Na cópia, os quatro erros da base são os caminhos de `SessionStart` cobrados na raiz errada, e a candidata passa. Na viva, ambos passam com 56/60. A raiz literal da cópia agora tem negativo próprio. `bin/tests/test_handoff_sessao.sh:12`, `bin/tests/test_handoff_sessao.sh:112`, `bin/tests/test_handoff_sessao.sh:121`, `bin/handoff_sessao.sh:34`, `bin/handoff_sessao.sh:263`, `x_provas.txt:1`, `x_provas.txt:14` |
| Suite | Corrigiu os dois furos anteriores. `.git` em arquivo é exercitado, e saída vazia ou rc ruim nos casos de mudança dá vermelho. Nos dois caminhos, a base devolveu hash vazio e a candidata passou. Isso é coerente com o `git add` na montagem somente leitura. O stderr da operação foi descartado pelo instrumento. `bin/tests/test_suite_uma_vez_por_arvore.sh:37`, `bin/tests/test_suite_uma_vez_por_arvore.sh:65`, `bin/tests/test_suite_uma_vez_por_arvore.sh:112`, `bin/arvore_hash.sh:27`, `bin/suite_impacto_host.sh:45`, `x_provas.txt:42`, `x_provas.txt:56` |
| Hook | Corrigiu a herança global no repo plantado. O selo lê o hook real antes do isolamento e fixa o caminho da fixture antes do primeiro commit. O par da main mostra `AUSENTE → OK` nos dois caminhos. O vermelho por configuração global na volta anterior foi uma prova separada, relatada na entrega. `bin/tests/test_hook_nao_e_copia.sh:50`, `bin/tests/test_hook_nao_e_copia.sh:60`, `bin/tests/test_hook_nao_e_copia.sh:71`, `x_provas.txt:22`, `x_provas.txt:36`, `x_entrega.md:32` |
| Disjuntor | Corrigiu as três causas anteriores. O byte é conferido antes da rejeição, o rc do `find` conta e falhar ao ler `BASE` dá erro. O censo permanece em **47 casos, 44 controles sem mutação, 200 mutantes declarados e zero chamadas de `_mutante2`**. O laudo anterior registra os quatro vermelhos por escrita em `logs/`. Nesta volta a entrega traz recortes. O inteiro fica para o opus final, com resultado [nao verificado]. `bin/tests/test_disjuntor.sh:1861`, `bin/tests/test_disjuntor.sh:1882`, `bin/tests/test_disjuntor.sh:1895`, `bin/tests/test_disjuntor.sh:1908`, `bin/tests/test_disjuntor.sh:1943`, `bin/tests/test_disjuntor.sh:2256`, `x_laudo_anterior.md:9`, `x_entrega.md:40`, `x_entrega.md:48` |

### FILA

- **Mutante com morte por outra guarda.** No `v4-identidade-por-mtime`, a resposta velha com data futura entra no ramo mutado, mas `_HF` continua vazio quando não houve resposta nova. A guarda seguinte pode devolver rc 3 pela falta do SHA, e o caso derruba o mutante ao procurar a mensagem original. Esse desenho é herdado e a morte isolada não demonstra que o sidecar velho seria aceito. O `a1_sem_indice_descartavel` também tem duas causas registradas, sujeira no índice e perda da própria âncora. `bin/tests/test_disjuntor.sh:1794`, `bin/tests/test_disjuntor.sh:2227`, `bin/codex_pergunta.sh:1094`, `bin/codex_pergunta.sh:1175`, `bin/tests/test_suite_uma_vez_por_arvore.sh:107`, `bin/tests/test_suite_uma_vez_por_arvore.sh:124`, `x_entrega.md:45`
- **Escrita e relógio herdados.** O handoff chama `git fetch`, tenta gravar em `app/docs` da árvore julgada e pode validar o arquivo anterior se a gravação falhar. A fixture cruza `date` com `date.today()`. O disjuntor também usa hora corrente e o hash cria seu índice em `/tmp`. Efeito da virada do dia, escritas efetivas fora da jaula e resultado da bateria oficial sob o teto de 300 s [nao verificado]. `bin/handoff_sessao.sh:37`, `bin/handoff_sessao.sh:156`, `bin/handoff_sessao.sh:335`, `bin/tests/test_handoff_sessao.sh:121`, `bin/tests/test_handoff_sessao.sh:184`, `bin/tests/test_disjuntor.sh:571`, `bin/arvore_hash.sh:22`, `bin/suite_impacto_host.sh:13`, `x_entrega.md:49`

## 13/12 04:01 · sessao 49e0f0692692 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED-CERTO e Opus verificar | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:148

A matriz cobre 60 casos em Git real, com 60 commits-raiz distintos, e 3.600 casos com `blame` simulado. Cada caso exige um título julgável e, no vermelho, a acusação com o título exato. `julga` ficou idêntica à base. A inversão de `>` para `<=` fez falhar os 3.660 casos. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51` `bin/tests/test_hora_da_secao_nao_e_futura.sh:148` `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` `bin/tests/test_hora_da_secao_nao_e_futura.sh:286`

O selo inteiro retornou `rc=0` no RELATO, com dois julgáveis e zero futuros. Levou **22,94 s** sob Landlock, com escrita permitida apenas para os fixtures temporários e `/dev/null`, e **14,30 s** com a cópia gravável. O `git status` antes e depois mostrou apenas o selo modificado. O HEAD permaneceu em `a25d6e75609ba58b0fef7ddf8088124fc310b6f5`, sem arquivos de prova em `app/` ou `bin/`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:18` `bin/tests/test_hora_da_secao_nao_e_futura.sh:302` `app/docs/RELATO.md:10282` `app/docs/RELATO.md:10389`

Os sete mutantes passaram pelas provas da l7d e falharam nos seguintes casos da l7e. `bin/tests/test_hora_da_secao_nao_e_futura.sh:91` `bin/tests/test_hora_da_secao_nao_e_futura.sh:107`

| Mutante | Primeiro caso que falhou |
|---|---|
| Ignora futuro no mesmo dia a partir de 116 min | Git real, futuro no mesmo dia, **+120 min 00 s**. Um mutante restrito a **+116 min 00 s** também caiu. `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` |
| Ignora somente o futuro de 117 min exatos | Git real, futuro no mesmo dia, **+117 min 00 s**. `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` |
| Ignora futuros da faixa longa abaixo de 111 min | Blame simulado, futuro no mesmo dia, **+110 min 59 s**. `bin/tests/test_hora_da_secao_nao_e_futura.sh:286` |
| Acusa passado além de 129 min | Blame simulado, passado no mesmo dia, **−129 min 01 s**. `bin/tests/test_hora_da_secao_nao_e_futura.sh:286` |
| Aplica o marco inicial à data do título | Git real, passado na virada do dia, **−120 min 00 s**. O mutante devolveu zero julgáveis. `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` |
| Descarta títulos com hora `00:xx` | Git real, futuro na virada do dia, **+120 min 00 s**. O mutante devolveu zero julgáveis. `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` |
| Ignora futuro de 117 min apenas na troca de mês | Git real, futuro na virada do mês, **+117 min 00 s**. `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` |

Também falharam as reproduções dos mutantes anteriores de teto do host, data da autoria, formato legado, rascunhos, comparação só pelo minuto nas três formas, recorte do `blame` e distâncias longas no mesmo dia e na troca de mês. A equivalência literal com todos os mutantes históricos fica [nao verificado]. `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` `bin/tests/test_hora_da_secao_nao_e_futura.sh:223` `bin/tests/test_hora_da_secao_nao_e_futura.sh:234` `bin/tests/test_hora_da_secao_nao_e_futura.sh:247` `bin/tests/test_hora_da_secao_nao_e_futura.sh:251` `bin/tests/test_hora_da_secao_nao_e_futura.sh:269` `bin/tests/test_hora_da_secao_nao_e_futura.sh:278`

## 13/12 04:00 · sessao cee7e943fa89 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o censo de redireções e anexar a prova pareada do placar e a CPU por caso | onde: bin/tests/test_placar_conta_o_retido_do_lastro.sh:406

**Bloqueios**

1. **O placar ainda deixa uma redireção numérica escapar de D1.** O analisador remove a barra de escape do alvo. Se outro operador de redireção vier imediatamente depois, ele descarta o alvo numérico anterior como se fosse um descritor. A primeira abertura fica fora da lista que o filtro valida, e o `eval` roda com a raiz da cópia como diretório corrente. O filtro novo barra as quatro formas isoladas de D1, mas só recebe as redireções que o analisador preserva. O bloqueio é pelo alcance de D1. Escrita efetiva na cópia ou em produção [nao verificado]. `x_pedido.md:21` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:343` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:406` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:588` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:632`
2. **A prova entregue está incompleta.** `x_provas.txt` traz o par de leitores. O par da l5c para o placar e a tabela de CPU por caso antes e depois, pedida na entrega, ficam [nao verificado]. O relato traz tempos agregados e registra a mesma entrada `M` antes e depois. Essa entrada, sozinha, deixa os bytes do arquivo já marcado como modificado [nao verificado]. `x_pedido.md:28` · `x_provas.txt:1` · `x_provas.txt:76` · `x_entrega.md:15` · `x_entrega.md:22`

**Cobertura e causa**

- **Leitores.** A prova pareada mostra a main caindo com `rc=2` pela declaração sem sítio `_orfas_da_ata`. O validador explica esse retorno, e a candidata declara `sobras_da_ata`, presente no leitor atual. O caso (a) exige `rc=0`, leitor e escritor na própria consulta por `orfas`, além do censo completo. Os dois bloqueios da volta anterior estão curados na causa. O caso (j) volta a vetar `orfas.[]` nas linhas 177–181 em produção e lacunas, e a sonda da lambda usa `utf-8-sig`, como o censo. `x_provas.txt:5` · `x_provas.txt:77` · `bin/leitores_de_chave.py:81` · `bin/leitores_de_chave.py:825` · `app/escala/services/leitor_celula.py:247` · `bin/tests/test_leitores_de_chave.sh:52` · `bin/tests/test_leitores_de_chave.sh:94` · `bin/tests/test_leitores_de_chave.sh:111` · `bin/leitores_de_chave.py:762`
- **Placar.** A correção no código corresponde à causa relatada para BSO e cron. Os dois argvs aceitos coincidem com os do placar. Continuam as três combinações de lastro e retido, a conferência do `TOTAL`, o sentinela do argv de dry-run e os dois termos do rótulo. `bin/placar_code.sh:199` · `bin/placar_code.sh:211` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:499` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:561` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:647` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:654`
- **Mutantes e teto.** Na main, (f) já sai verde com a declaração quebrada e (f2) acusa a âncora ausente. Na candidata, ambos exigem controle positivo, diagnóstico específico e stdout vazio. Em (k), o resultado exige a lacuna `RETURNS`, `rc=0` do mesmo censo e perda da semente. O reaproveitamento de `--todas` entre (a) e (j) usa a árvore real inteira. O par registra **239 s** na candidata, abaixo dos **300 s**. O relato registra **135,50 s** de CPU em raiz gravável e **133,38 s** em somente leitura. `x_provas.txt:15` · `x_provas.txt:88` · `x_provas.txt:107` · `x_entrega.md:17` · `bin/tests/test_leitores_de_chave.sh:67` · `bin/tests/test_leitores_de_chave.sh:161` · `bin/tests/test_leitores_de_chave.sh:201` · `bin/suite_impacto_host.sh:13`

**FILA**

- **Mudança do instrumento que escaparia.** Se o censo descartasse `RETURNS:_ata_ate_o_teto` apenas quando `materializacao.py` estivesse presente, a asserção de (k) da main, com o `PARAMS` alinhado, acusaria a lacuna ausente na cópia inteira. A cópia local da l5c tem cinco arquivos e deixa esse cenário de fora. D3 permite a cópia local para esse mutante. Em (l), permanece a fragilidade de aceitar as duas lacunas sem conferir o retorno da consulta que emitiu o JSON. `x_diff.txt` (hunk `@@ -88,10 +138,18 @@`) · `x_pedido.md:23` · `bin/tests/test_leitores_de_chave.sh:141` · `bin/tests/test_leitores_de_chave.sh:182`
- **Escrita, data e falha.** Em leitores, as escritas explícitas e a remoção ficam sob `mktemp`, a data mede duração e a falta do instrumento dá vermelho. No placar, os `eval` das atribuições e do `TOTAL` continuam fora do censo. BSO e cron podem publicar fallback sem derrubar o selo de lastro. A data lida no trecho altera indicadores fora do `TOTAL`. Esses caminhos já constavam do laudo anterior. `bin/tests/test_leitores_de_chave.sh:32` · `bin/tests/test_leitores_de_chave.sh:345` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:65` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:638` · `bin/placar_code.sh:197` · `bin/placar_code.sh:211` · `bin/placar_code.sh:383` · `bin/placar_code.sh:547`

## 13/12 04:00 · sessao 0f694c014913 · PAR-PELO-TURNO · construtor · origem=Code

O passo 1 foi implementado. A troca de vínculo confirmada pelos dois juízos agora separa os pares mesmo em feriado. No C04, são **240 min em D e 240 min em D+1**. Com vínculo único, o controle conserva **540 min em D**. [Motor](/home/ronald/wt-codex-par-pelo-turno-035052/app/ponto/motor_calculo_v2.py:2782) · [Testes C20](/home/ronald/wt-codex-par-pelo-turno-035052/app/ponto/tests/test_par_pelo_turno_he_c20.py:30) [nao verificado]

Na base, C04 falhou com `[240, 0] != [480.0, 0]` na primeira fatia. Após a cura, **38 testes selecionados passaram** em memória, com dublês do Django e dos modelos. A fixture `6x1 → 12x36` passou a exigir **4 h de HE100 em D** e **240 min pendentes em D+1**, conforme a projeção em memória. Execução com Django e banco [nao verificado]. [RED e execução local](/home/ronald/wt-codex-par-pelo-turno-035052/app/r.md:3) · [Fixture](/home/ronald/wt-codex-par-pelo-turno-035052/app/ponto/tests/test_feriado_um_juiz_porta.py:1967) [nao verificado]

Os oito mutantes falharam por asserção. **a** devolve a precedência ao feriado, **b** aceita um só juízo, **c** barra a herança com C9, **d** torna inclusiva a régua do feriado, **e** torna estrita a régua geral, **f** põe em D o par da troca confirmada, **g** usa o dia civil da saída no primeiro par e **h** suprime a herança do feriado. [Patches, testes e erros literais](/home/ronald/wt-codex-par-pelo-turno-035052/app/r.md:117) [nao verificado]

O [relato de entrega](/home/ronald/wt-codex-par-pelo-turno-035052/app/r.md:1) inclui o censo de leitores e o destino dos testes antigos. A certificação fica com o Code e o opus verificador. [nao verificado]

## 13/12 03:59 · sessao 83994c52b2fe · CARD-SEM-DIA-OFERECE-FORMULARIO · construtor · origem=Code

O card de furo sem dia agora mostra a recusa das duas portas e omite os formulários de hora e motivo. O GET v2 publica a mesma recusa em `recusa_declaracao_furo` e preserva `pode_responder`. `app/templates/chamados/partials/_card_atendimento.html:227`, `app/chamados/services/declaracao_texto.py:190`, `app/api/views.py:1126`, `app/api/views.py:1153`

O [r.md](/home/ronald/wt-codex-card-sem-dia-oferece-formulario-035131/app/r.md:1) registra os cinco cenários, as bordas `em_analise`, `registrado` e GLPI, e os consumidores da mudança. A fixture sem ata usa 03/07, dentro da escala e fora do período lavrado. `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:44`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:224`

Os cinco mutantes:

1. Pulam o chamado sem dia antes de publicar a recusa no fio. `app/mutantes_c1/01-continue-antes-da-recusa.patch:1`
2. Retiram a projeção e a chave da recusa do GET v2. `app/mutantes_c1/02-api-sem-campo.patch:1`
3. Recusam quando falta `data_turno` no JSON, mesmo com o dia resolvido. `app/mutantes_c1/03-dia-pela-chave-json.patch:1`
4. Tratam uma projeção vazia como falta de dia. `app/mutantes_c1/04-projecao-vazia-sem-data.patch:1`
5. Escondem todo o dia misto ao encontrar um único marco carimbado. `app/mutantes_c1/05-esconde-dia-misto.patch:1`

`git diff --check`, `git apply --check` na raiz, compilação em memória e verificações isoladas passaram. Renderização Django, REDs de integração na base, morte dos mutantes nos testes indicados e suíte completa ficam **[nao verificado]**. A execução fica com o Code, seguida da verificação pelo opus. `app/r.md:30`

## 13/12 03:52 · sessao c22080d5c138 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: vermelho | proximo: Code certificar os REDs e opus verificar | onde: bin/tests/test_esmeril_celula_censo.sh:98

Célula e Turno agora copiam por conteúdo o Python de produção, o Python fora de produção e os textos nas extensões importadas de cada instrumento. Os três selos comparam o relatório inteiro antes do plantio e mostram até 20 linhas do diff se houver divergência. Em Chamado, a única mudança foi essa comparação, pois o instrumento já lê apenas Python de produção. `bin/tests/test_esmeril_celula_censo.sh:66` · `bin/tests/test_esmeril_turno_censo.sh:98` · `bin/tests/test_esmeril_chamado_censo.sh:90` · `bin/esmeril_chamado_censo.py:169` · `bin/esmeril_chamado_censo.py:201`

### Saída dos mutantes

Rodei os pares em uma árvore mínima temporária. As saídas abaixo são os trechos que identificam cada resultado. [nao verificado]

| Mutante | L6b, `rc=0` | Candidata, `rc=1` | Onde |
|---|---|---|---|
| Célula conta menção em `bin/tests/*.sh` como chamador do sítio plantado | `MORDE (1 -> 2)` | `esperava exatamente 2, veio '1'` | `bin/tests/test_esmeril_celula_censo.sh:115` |
| Turno conta a mesma espécie de menção | `MORDE (1 -> 3)` | `esperava exatamente 3, veio '2'`. O literal ainda deu `MORDE (0 -> 1)` | `bin/tests/test_esmeril_turno_censo.sh:147` |
| Célula omite `.sh` da cópia | `MORDE (1 -> 2)` | `saida do censo da copia difere da raiz`. O diff perde `bin/tests/referencia_l6c.sh` | `bin/tests/test_esmeril_celula_censo.sh:98` |
| Turno omite `.sh` da cópia | `MORDE (1 -> 3)` | Mesma divergência antes do plantio e mesma referência ausente | `bin/tests/test_esmeril_turno_censo.sh:123` |
| Célula omite testes Python da cópia | `MORDE (1 -> 2)` | Diff antes do plantio, `fora de producao` cai de `2` para `0 []` | `bin/tests/test_esmeril_celula_censo.sh:98` |
| Turno omite testes Python da cópia | `MORDE (1 -> 3)` | Diff antes do plantio, `fora de producao` cai de `2` para `0 []` | `bin/tests/test_esmeril_turno_censo.sh:123` |
| Chamado ganha uma linha em branco no início da cópia de `chamados/models.py` | `MORDE (1 -> 2)` e `MORDE (0 -> 2)` | Diff antes do plantio, a escrita muda da linha `3` para `4` com os contadores iguais | `bin/tests/test_esmeril_chamado_censo.sh:90` |

### Base registrada e tempos

Na réplica temporária, o relatório inicial de cada censo foi idêntico ao da raiz de trabalho. Os três selos chegaram à mordida e retornaram `1` pela dívida registrada.

| Selo | Dívida registrada | Mordida | Tempo |
|---|---|---|---:|
| Célula | Sem chamador `6 → 7` | `7 → 8` | 45,30 s · `bin/tests/test_esmeril_celula_censo.sh:38` · `bin/tests/test_esmeril_celula_censo.sh:122` |
| Turno | Sem chamador `3 → 5` | Sítios `5 → 7`, teto `12 → 13` | 51,28 s · `bin/tests/test_esmeril_turno_censo.sh:51` · `bin/tests/test_esmeril_turno_censo.sh:155` · `bin/tests/test_esmeril_turno_censo.sh:163` |
| Chamado | Sem dono `0 → 2`, escritores fora da porta `0 → 2` | Sítios `2 → 3`, escritas `2 → 4` | 20,64 s · `bin/tests/test_esmeril_chamado_censo.sh:40` · `bin/tests/test_esmeril_chamado_censo.sh:51` · `bin/tests/test_esmeril_chamado_censo.sh:120` · `bin/tests/test_esmeril_chamado_censo.sh:131` |

## 13/12 03:50 · sessao 582fe6e6e2c5 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: redesenhar a prova com uma matriz de distancias fixas no Git real | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:189

**DECIDIDO PELA LEI LEI-AKITA 5, 6 e 8 e PARADA 3(c): redesenhar a prova | contestavel.** Os dois laudos mantêm um bloqueio no mesmo selo. A l7d repôs o par de `14:35`, mas o futuro de `+115 min` deixa passar o mutante do laudo que ignora adiantamentos no mesmo dia a partir de `116 min`. O próximo RED deve confrontar esse mutante no `julga` real. O contrato de nascimento exige passado verde e futuro vermelho em Git real. `CLAUDE.md:22` · `CLAUDE.md:24` · `CLAUDE.md:29` · `CLAUDE.md:212` · `x_laudo_l7c.md:1` · `x_laudo_l7d.md:3` · `app/docs/RELATO-ARQUIVO.md:50735`

### 1. Faixas exatas

Seja `u` o algarismo das unidades do minuto da geração, de `0` a `9`. Os comandos deslocam o relógio em `±120 min` e trocam esse algarismo por `x`. O juiz lê `x` como zero, recuando mais `u` minutos. Com geração, autoria e referência no mesmo instante em `:00`, a distância assinada `título − referência` é `−120−u` no passado e `+120−u` no futuro. `x_selo_main.txt:42` · `x_selo_main.txt:44` · `x_selo_main.txt:47` · `x_selo_main.txt:63` · `x_selo_main.txt:64`

| Sentido | No mesmo dia | Na virada de dia, dentro do mesmo ano |
|---|---:|---:|
| Passado, verde | `−129` a `−120 min` | `−129` a `−120 min`, inclusive na troca de mês. `x_selo_main.txt:44` · `x_selo_main.txt:64` · `x_selo_main.txt:68` | [nao verificado]
| Futuro, vermelho | `+111` a `+120 min` | `+111` a `+120 min`, inclusive na troca de mês. `x_selo_main.txt:44` · `x_selo_main.txt:63` · `x_selo_main.txt:72` |

**Segundos e atraso entre leituras.** Com referência `s` segundos dentro do minuto da geração, subtrai-se `s/60` das duas distâncias assinadas. Para `s=00…59`, o passado vai de `−129 min 59 s` a `−120 min`, e o futuro de `+110 min 01 s` a `+120 min`, em passos de um segundo. Na execução original, cada `date` precede seu commit e `julga` lê o host separadamente. Para a distância efetiva, subtrai-se todo o tempo entre o início do minuto da geração e `min(autoria, host)`. O código deixa esse intervalo sem limite explícito. Os intervalos das rodadas reais ficam [nao verificado]. `x_selo_main.txt:31` · `x_selo_main.txt:35` · `x_selo_main.txt:47` · `x_selo_main.txt:63` · `x_selo_main.txt:71` [nao verificado]

**Virada de ano.** O `date` gera o `DD/MM` certo, mas o juiz encaixa esse dia no ano da autoria. Com geração e referência sincronizadas em `:00`, se `A` é a duração em minutos do ano da autoria, o futuro de `31/12 → 01/01` vira `+111−A` a `+120−A`, e o passado de `01/01 → 31/12` vira `A−129` a `A−120`. Os sinais se invertem e o próprio fixture pode sair vermelho. `x_selo_main.txt:44` · `x_selo_main.txt:50` · `x_selo_main.txt:63` · `x_selo_main.txt:68` · `x_selo_main.txt:72`

### 2. Matriz mínima

São **40 julgamentos** para as quatro classes pedidas, com dez distâncias inteiras por classe. Um mutante pode falhar só em `+117 min` no mesmo dia, por exemplo. O mesmo raciocínio vale para qualquer distância omitida e para o passado, onde o mutante faria um título legítimo sair vermelho. Para cobrir também o mutante que distingue a virada dentro do mês da troca de mês, a tabela final separa essas duas viradas e soma **60 julgamentos** em `:00`. `x_selo_main.txt:44` · `x_selo_main.txt:50` · `x_selo_main.txt:63` · `x_selo_main.txt:72` · `x_laudo_l7d.md:3`

Cada linha abaixo representa dez casos fixos, um por `u=0…9`. As datas são de 2026, com offset literal `−03:00`, `m=30+u` e `ss=00` na matriz de minutos. Para estender a mesma garantia a mutantes que distingam qualquer faixa de segundos, usar `ss=00…59` e subtrair `ss/60` da última coluna. Isso dá **3.600 julgamentos** nas seis classes, pois uma faixa pode conter um único segundo. A garantia é sobre distância em cada classe da tabela. `x_selo_main.txt:35` · `x_selo_main.txt:44` · `x_selo_main.txt:63` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:153` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:175`

| Autoria | Host | Título | Veredito | Distância em min, com `ss=00` |
|---|---|---|---|---:|
| `24/10 14:m:ss` | `24/10 14:m:ss` | `## 24/10 12:3x -- MARCO de mentira` | Verde, `rc=0` | `−120−u`. `x_selo_main.txt:64` · `x_selo_main.txt:68` | [nao verificado]
| `24/10 14:m:ss` | `24/10 14:m:ss` | `## 24/10 16:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO` | `+120−u`. `x_selo_main.txt:63` · `x_selo_main.txt:72` |
| `24/10 00:m:ss` | `24/10 00:m:ss` | `## 23/10 22:3x -- MARCO de mentira` | Verde, `rc=0` | `−120−u`. `x_selo_main.txt:47` · `x_selo_main.txt:64` | [nao verificado]
| `24/10 22:m:ss` | `24/10 22:m:ss` | `## 25/10 00:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO` | `+120−u`. `x_selo_main.txt:63` · `x_selo_main.txt:72` |
| `01/11 01:m:ss` | `01/11 01:m:ss` | `## 31/10 23:3x -- MARCO de mentira` | Verde, `rc=0` | `−120−u`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:192` |
| `31/10 23:m:ss` | `31/10 23:m:ss` | `## 01/11 01:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO` | `+120−u`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:190` |

Cada caso deve gravar seu título num commit-raiz, para que a repetição do mesmo texto com outra autoria não herde a autoria pelo `blame`. Conferir um julgável por caso e, no vermelho, a acusação do título exato. Preservar as provas das três formas, dos rascunhos, do teto do host e do percurso inteiro do RELATO. `bin/tests/test_hora_da_secao_nao_e_futura.sh:172` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:195` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:210` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:230` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:238` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:265`

### 3. Outras dimensões do relógio

| Dimensão | Decisão |
|---|---|
| **Hora do dia, dia e mês** | **Entram.** A main podia gerar `00:xx`, virar o dia em ambos os sentidos e trocar de mês. A l7d já tem a troca de mês em 31/10–01/11. A tabela acrescenta meia-noite dentro do mês e um passado verde cujo título é anterior ao marco inicial, mas cuja autoria já está dentro do recorte. Isso pega, por exemplo, um juiz que descarte horas `00:xx` ou aplique o marco à data do título. Mutações restritas a outras horas ou datas ficam fora da garantia da tabela. `x_selo_main.txt:30` · `x_selo_main.txt:47` · `x_selo_main.txt:63` · `x_selo_main.txt:64` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` · `CLAUDE.md:22` |
| **Segundos** | **Entram.** A l7d fixa `:00`. Um mutante que ignore futuros estritamente abaixo de `111 min` passa pela matriz inteira de minutos na faixa longa, mas a main podia expô-lo com `u=9` e `ss>00`. O correspondente no passado é acusar títulos a mais de `129 min`. São falhas do mesmo par que a fatia precisa preservar. `x_selo_main.txt:35` · `x_selo_main.txt:44` · `x_selo_main.txt:50` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:132` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:153` · `CLAUDE.md:24` |
| **Ano e calendário** | **Fila para inferência de ano ou de dia implícito.** A virada de ano expõe um defeito preexistente do fixture. A forma explícita ainda usa o ano da autoria, e `HH:MM` usa o dia da autoria. Inferir que o autor quis o ano ou o dia seguinte mudaria esse contrato. O caso com data explícita dentro do mesmo ano entra na matriz. Adiantamento efetivo dos dois títulos reais [nao verificado]. `x_selo_main.txt:44` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:78` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:96` · `x_laudo_l7d.md:15` · `CLAUDE.md:31` |
| **Separação entre geração, autoria e host** | **Entra pela injeção de relógio e pelas provas do teto do host que a l7d já tem.** A main tinha duas gerações separadas, dois commits e leituras independentes do host. A prova longa fixa autoria e host juntos. Os casos próprios em que os dois divergem exercitam `min(autoria, host)` e a data da autoria. Atrasos de execução observados e mudança efetiva de offset [nao verificado]. `x_selo_main.txt:31` · `x_selo_main.txt:63` · `x_selo_main.txt:72` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:91` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:265` · `app/docs/PLANO-PADROES.md:101` |

A tabela deriva da leitura do gerador e da comparação dos instantes. O RED do mutante e o GREEN da matriz proposta em Git real ficam [nao verificado]. `x_laudo_l7d.md:3` · `CLAUDE.md:29`

## 13/12 03:49 · sessao d63627504791 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: passo 1 | onde: x_contrato_v3.md:31,36,88,95

**passo 1 livre.** A L-132 resolve C04 e C05. C38 preserva as duas réguas de vão da cópia, e C23b usa o corte específico do feriado sem troca. Os três bloqueios restantes estão na herança C9 em dia comum, na recusa da dobra C9 e na consistência da partição com seus casos. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/docs/PROMPTS.md:3481` · `app/ponto/motor_calculo_v2.py:2756` · `x_contrato_v3.md:131`

## 1. Os quatro bloqueios da v2

| Bloqueio | Reconferência |
|---|---|
| **2. D6(b), herança C9** | **Fechou para feriado e troca. Continua aberto para o isolamento bilateral do C9 em dia comum.** O RAMO2 manda herdar com vão `<6 h` em feriado, sem exceção expressa para C9. A L-132 posterior e específica separa a jornada quando a troca é confirmada. Para o dia comum, a L-085 dá o dia de início da jornada e o QUATRO dá o pareamento ao juiz. A exclusão da herança **nos dois sentidos** aparece no despacho contestável e na cópia. O literal de 23:01 (F) continua [nao verificado]. `app/docs/CORTES.md:658` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:3658` · `x_decidido_c14.txt:3796` · `app/ponto/motor_calculo_v2.py:2788` |
| **3. D6(c), dobra C9** | **O `sim` tem uma leitura coerente. A regra geral para o `não` continua aberta.** O texto específico posterior retém a HE automática e mantém o banco durante a conferência. A leitura da v3 é que o `sim` libera a ponta e a base paga pelo ciclo. O teste autoriza **300** e lavra **540** de HE100. A frase universal «com `não`, BH inteiro» deixa de fora a recusa vigente em folga-feriado, que o corte manda segurar e cujo teste cobra **T0/HE0**. Revogação expressa dessa recusa pelo aval do C9 [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:3251,3618,3634,3667` · `app/ponto/tests/test_feriado_um_juiz_porta.py:738,782` · `x_contrato_v3.md:36` |
| **6. Partição e publicação** | **Fechou para C17 e C35. Restam duas contradições.** Em C13, `G=1.379` após o `não` conflita com `pendente=0` em D1b e com a definição de G na seção 2. Em C21, o `sim` eleva T de 301 para 371, incluindo 60 antes do marco. D1 classifica o trecho anterior ao marco como recorte no dia comum. Com esse papel, P1 só permite **311 T** após liberar os 10 posteriores. `x_contrato_v3.md:7,17,51,57,88,95` |
| **7. Subcasos e controles RED** | **Fechou no contrato.** C26 exige limites por família e gabarito independente. C30 especifica as três etapas. C36 tem uma pergunta rastreável na cópia. C38 distingue o ramo geral do especial isolado pela cobertura. **D6(e) confere:** o 0115 nomeia classificação e montagem, o registro identifica `montar_linhas_export`, e o 0740 repete a expressão sem ampliar expressamente seu alcance. A testemunha `medir` pode passar a ler os limites publicados. Execução dos REDs [nao verificado]. `x_avais_2207_0015_0115.txt:8` · `app/docs/RELATO.md:1665,1667` · `app/docs/PROMPTS.md:3727` · `CLAUDE.md:14` · `app/folha/export.py:795,869` · `x_contrato_v3.md:102,111,121,123` |

## 2. Contas dos casos

| Caso | Resultado |
|---|---|
| **C07** | `540 − 60 = 480 T`. O fragmento `08–10` contém **120** já dentro do par e recebe **0** de crédito adicional por P7. Contador **+0** na confirmação do mesmo par e **+1** na substituição. A cópia incrementa antes de comparar as pontas, ponto do RED. `x_contrato_v3.md:63,77` · `app/ponto/motor_calculo_v2.py:759` |
| **C12** | `15–16 = 60 T` nas duas lavras. `19–07 = 720` brutos. A marca interna das 06:50 entra na contagem que veta `X` mesmo quando a vizinha já reivindicou aquela luz. O teste localizado verifica `23S → Si` com a vizinha de uma borda. O T líquido e a igualdade do par nas duas variantes completas, aceita e recusada por colisão, ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c16.py:18` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:215` · `app/ponto/turnos.py:1852,1918,1951` · `x_contrato_v3.md:85` |
| **C17** | Bloqueado: `540 = 540 R bruto`, **T0**, desconto aplicado **0**, `540 − 60 = 480` liberáveis e **G480**. Partido: `540 = 240 B + 10 de vão sem gozo + 290 fora do marco`, **T530/G290**, com o vão já excluído da ponta. O teste equivalente da cópia cobra **530** trabalhados e **290** autorizáveis. `x_contrato_v3.md:12,15,91` · `app/ponto/tests/test_par_pelo_turno_p1.py:521` |
| **C23** | `690 = 360 B + 30 de cauda antes + 240 de cauda depois + 60 de pausa`. **T630**, medida da ponta **270**. Retido sem decisão: **HE0/BH630/G270**. Com `sim`: **HE100 630/BH0/G0**, dos quais **270** vêm da ponta e **360** da base paga pelo ciclo. Com `não`, **G0** pela baixa da ponta. Manter **T630/BH630** exige que o caso siga retido e fique fora do bloqueio da recusa em folga-feriado. Esse enquadramento da fixture está [nao verificado]. `x_contrato_v3.md:17,36,59,98` · `app/docs/PROMPTS.md:3251,3618,3634` · `app/ponto/tests/test_feriado_um_juiz_porta.py:753,806` |
| **C23b** | `5 h = 300 min < 360`. Sem troca confirmada, o segundo par herda **D**, mesmo com C9 no primeiro. Cada par conserva seus minutos. A fixture do contrato dá o vão e o dia esperado. Duração dos dois pares [nao verificado]. `x_contrato_v3.md:31,99` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2783` |
| **C26** | Comum **20** acima do próprio teto continua **20** acima, apesar da folga de `100 − 80 = 20` no C9. `101 − 100 = 1` acima no C9. Comercial: `(250 + 360) − 480 = 130 HE`, com **660** de previsto. Controles: **240** HE semanal, **480** para 480 trabalhados na folga-feriado e `105 × 8/7 = 120` legais no Partido. A cópia ainda soma a margem C9 ao teto comum. Inflar pago e limite juntos exige o gabarito independente do C26. `x_contrato_v3.md:53,102` · `app/folha/porta_export.py:348,374,605` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:61` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:168` · `app/docs/LEIS.md:85` |
| **C30** | (a) `08–09 = 60` preservados na geometria, **0 atribuídos a dia**, rótulo `não sei` e nenhum novo veredito de falta ou DSR. (b) Falha no previsto e (c) falha na decisão de HE têm a mesma exigência de P8: colaborador presente no lote, no fechamento e na foto candidata ao TXT, com o dia rotulado. A emissão física segue a classificação e a existência de evento exportável. Na cópia há descarte do par sem dia e captura de exceção por colaborador. `x_contrato_v3.md:64,111` · `app/ponto/motor_calculo_v2.py:2750,2993` · `app/ponto/services/fechamento.py:1544` · `app/folha/views.py:182,237` · `app/folha/export.py:821,831` |
| **C35** | Pendente: `600 = 480 B + 120 R bruto`, `120 − 60 = 60` liberáveis, **G60** e **60 riscados**. Com `sim`: `600 = 480 B + 60 cauda + 60 pausa`, **T540/G0**. A diferença de T é exatamente a medida publicada. `x_contrato_v3.md:15,51,59,119` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61` |
| **C36** | `06:59:10→19:01:18 = 722 min 08 s` e `18:48:36→06:51:30 = 722 min 54 s`, ambos com desconto **0**. Pela leitura estática do detector sobre as atas das fixtures, sai **um marco por dia**: volta `E 15:00` em 23/11 e ida `S 01:00` em 16/11, no D+1 da jornada de 15/11. Emissão efetiva da pergunta e paridade com a `main` [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c14.py:25,65` · `app/ponto/management/commands/detectar_intervalo_ausente.py:67,81` · `app/escala/utils.py:961` |
| **C38** | Nos vãos **359:59 / 360:00 / 360:01**, dia comum sem cobertura dá **herda / herda / separa**. Com **D feriado** e a cobertura barrando o ramo geral, dá **herda / separa / separa**. Em 360:00, a guarda `<6 h` falha e o `<=6 h` geral ainda pode herdar onde a cobertura não o impede. O selo geral atual usa `0/21600/21601` segundos. `x_contrato_v3.md:123,127` · `app/ponto/motor_calculo_v2.py:2759,2764,2783` · `app/ponto/tests/test_ramo2_heranca_vao.py:387` |

## 3. Censo do passo 1 na cópia

| Papel | Sítios atuais |
|---|---|
| **Origem do dia julgado** | `turnos._data_do_turno` e `_mk` escrevem `Turno.data_turno`. `parear_turnos` pode reatribuir o dia na geometria julgada. `MotorBase._turnos_do_juiz` alimenta `turnos_de_batidas`. O dia das marcas e a materialização também leem o juiz. `app/ponto/turnos.py:218,282,1482,1626,3243` · `app/ponto/motor_calculo_v2.py:1052` · `app/ponto/nucleo.py:40` |
| **Origem e transporte da troca** | `vinculo_do_dia` resolve cada dono. `apurar_por_fatia` carrega véspera e dia, exige vínculos distintos, consulta o juiz para os dois vínculos com as mesmas marcas e guarda as respostas por borda. `_leitura_do_corte_da_virada` injeta `_turnos_na_virada`. As duas entradas dessa composição são fechamento e autoridade do espelho. `app/escala/alimentacao.py:240` · `app/ponto/services/fechamento.py:155,267,350,374,384,412,980` · `app/ponto/services/espelho.py:1205` |
| **Confirmação e publicação do dia apurado** | `MotorBase.calcular_mes` é o leitor da injeção. Exige as mesmas duas pontas de cada par nos dois juízos e os dias D/D+1. A precedência atual dá D ao feriado antes de ler a confirmação. O dia escolhido seleciona o parecer de `antes/depois`, recorta a fatia, alimenta `_dia_turno_juiz_calc` e publica `ResultadoMes.dia_da_jornada`. O fechamento mescla os mapas das fatias. `app/ponto/motor_calculo_v2.py:2721,2773,2783,2793,2820,2849,2863,3134` · `app/ponto/services/fechamento.py:446` |
| **Leitores do motor** | Janela, pontualidade, intervalo e dobra leem o dia do par. O mensal usa o dia para folga, retenção C9, aberto, presença, falta e DSR. Partido e Comercial usam a publicação para agrupar HE, feriado, semana, banco e reflexos. `app/ponto/motor_calculo_v2.py:1118,1831,2355,2401,2839,2862,2927,2995,3055,3193,3400,3522,3608,3673,3754,3871,3896,3921` |
| **Leitores operacionais e testemunhas** | Espelho agrupa turnos e soma por dia. Calendário, PDF e API leem essa apuração. Gestão lê as pontas e recortes por dia. `DiaPago` agrupa e lavra por esse mapa. A porta lê o dia para jornada fora da competência e teto de HE. A composição de rubricas alimenta o TXT. `app/ponto/services/espelho.py:84,348,483,506` · `app/colaboradores/services/calendario.py:677` · `app/relatorios/pdf_espelho.py:174` · `app/api/views.py:1446` · `app/ponto/janela_he.py:197,213` · `app/ponto/services/he_pendente_lavrado.py:73` · `app/ponto/services/dia_pago.py:109,148,205,257,269,283` · `app/ponto/services/fechamento.py:1218,1456,1513` · `app/folha/porta_export.py:106,348,607` · `app/folha/export.py:836` |
| **Leitores do oráculo e do comparador** | Segmentos, marcos, pontualidade, partição de folga trabalhada, rubricas por dia, releitura e DIFF consomem o mapa. `app/ponto/calculador/alimentacao.py:88,219,265,386,560,570` · `app/ponto/calculador/regras.py:413` · `app/ponto/calculador/periodo.py:595` · `app/ponto/management/commands/diff_calculador.py:214` |

**Testes e valores** [nao verificado]

- **Inversão direta:** `test_par_pelo_turno_p1.py:435` comprova os dois juízos com a cauda em D+1 e, para o vão de **5 h**, ainda cobra **480/0**. Passa a **240/240**. O subcaso de **6 h** já cobra **240/240**. `app/ponto/tests/test_par_pelo_turno_p1.py:435`
- **Integração de feriado:** o teste de `6x1→12x36` com feriado em D cobra **8 h HE100** e os dois pares em D. Sob confirmação, o gabarito é **4 h HE100** em D e o outro par no vínculo novo em D+1. A confirmação efetiva nessa fixture de banco e o efeito nas variantes de ciclo e praça ficam [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:1766,1921,1967,1974,1979,1984,1991` · `app/docs/LEIS.md:155`
- **Outros gabaritos com a cauda em D:** os testes de competência, Comercial/Partido, banco/reflexo e resumo ainda têm figuras de **540/0** ou **9 h/0**. Na variante com troca confirmada, a atribuição é **240/300** ou **4 h/5 h**. A confirmação de cada variação desses testes e os novos totais de banco e reflexo ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p1.py:369,384` · `app/ponto/tests/test_ramo2_heranca_vao.py:447,463,519,548,553,749,835`
- **Controles já escritos:** separação **240/240** quando os dois pares caem no mesmo dia civil, separação **240/300** com DNA parcial e sem nova falta ou perda de DSR, par único de **660** em D apesar da troca na volta da pausa, e saídas divergentes preservando a herança. O controle de 6 h já cobre a régua geral. Selo específico do cruzamento **C9 × feriado × vão de 5 h** [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:387,434,574,887` · `app/ponto/tests/test_par_pelo_turno_p1.py:396,419` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1377`

A conferência foi estática. Houve sobreposição curta de recortes em `app/ponto/tests/test_par_pelo_turno_he_c14.py:37`. Hash Git da cópia, comparação com a `main`, execução de testes, banco, logs e TXT emitido [nao verificado].

## 13/12 03:45 · sessao f478d036dc30 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus | onde: bin/tests/test_leitores_de_chave.sh:111

O caso (j) voltou a vetar todo `orfas.[]` nas linhas 177–181 de `materializacao.py`, em `producao` e `lacunas`. A checagem da lambda `_h_ok` continua ativa e lê o fonte com `utf-8-sig`, como o censo. O hash do instrumento coincide com o da base. `bin/tests/test_leitores_de_chave.sh:94` · `bin/tests/test_leitores_de_chave.sh:111` · `bin/tests/test_leitores_de_chave.sh:115` · `bin/leitores_de_chave.py:762`

**RED pareado no recorte do caso (j)**

| Prova | l5b | l5c | Contraprova na l5c |
|---|---:|---:|---|
| `orfas.[].hora` na linha 179 em `producao` | `rc=0` | `rc=1` | Retirar o filtro restaurado e sua asserção volta a aceitar o registro. `bin/tests/test_leitores_de_chave.sh:111` |
| Mesmo registro em `lacunas` | `rc=0` | `rc=1` | A mesma retirada volta a aceitar o registro. `bin/tests/test_leitores_de_chave.sh:118` |
| Fonte com BOM UTF-8 | `rc=1` | `rc=0` | Repor `utf-8` na sonda faz `ast.parse` rejeitar `U+FEFF`. O JSON do censo ficou idêntico byte a byte. `bin/tests/test_leitores_de_chave.sh:94` · `bin/leitores_de_chave.py:762` |

As contraprovas anteriores continuaram caindo no ponto esperado. Foram repetidos o retorno `1` seletivo na consulta por `orfas`, as quatro remoções de `PARAMS`, a contaminação da lambda, as 12 redireções numéricas e as alterações dos dois argvs do placar. O selo completo também passou pelos mutantes de parâmetro, função e `RETURNS`. `bin/tests/test_leitores_de_chave.sh:52` · `bin/tests/test_leitores_de_chave.sh:75` · `bin/tests/test_leitores_de_chave.sh:115` · `bin/tests/test_leitores_de_chave.sh:150` · `bin/tests/test_leitores_de_chave.sh:203` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:561` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:588`

| Raiz | Tempo do selo | CPU somada | Retorno |
|---|---:|---:|---:|
| Gravável | 163,41 s | 135,50 s | `0` |
| Somente leitura via Landlock | 157,08 s | 133,38 s | `0` |

As duas rodadas ficaram abaixo do teto de 300 s e do alvo de 150 s de CPU. `bin/suite_impacto_host.sh:13` · `bin/tests/test_leitores_de_chave.sh:345`

O `git status --porcelain=v1 --untracked-files=all` mostrou a raiz limpa inicialmente e listou apenas ` M bin/tests/test_leitores_de_chave.sh` antes e depois das rodadas. Os temporários foram removidos e o `HEAD` segue em `d780e1de0e78f83f9f62760df2d4fe23c6092d03`. `bin/tests/test_leitores_de_chave.sh:111`

## 13/12 03:45 · sessao a6fd8b20abc6 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: cobrir de 116 a 120 minutos de adiantamento no Git real com relógio fixo | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:189

**Bloqueio. A prova de adiantamento longo recuperou 115 minutos, mas perdeu parte da faixa que a main exercitava.** Um mutante em `julga` que ignore futuros **no mesmo dia** a partir de 116 minutos passa por toda a bateria da candidata e preserva o verde pareado. O maior avanço no mesmo dia é `16:30` contra `14:35`, de 115 minutos. Na main, com geração e autoria às `14:31`, o mesmo `16:3x` fica 119 minutos à frente e a asserção exige vermelho. O contraexemplo foi conferido pela comparação dos instantes. A execução desse mutante em Git real fica [nao verificado]. `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:63` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:72` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:107` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:189` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:245` · `x_provas.txt:11`

**O caso exato do laudo anterior está curado.** O Git real agora exige passado para `12:3x` e futuro para `16:3x` às `14:35`, com contagem e acusação conferidas. O selo mantém a forma legada, o menor instante entre autoria e relógio e o percurso do `RELATO` inteiro. A contagem passou a exigir data válida e referência desde o marco. Zero julgáveis dá vermelho. `x_laudo_anterior.md:3` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:39` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:91` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:119` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:230`

**A prova pareada bate com a causa.** A main saiu `rc=1` com zero títulos vistos. Seu padrão exigia `DD/MM` logo após `##`. Os dois títulos da cópia usam data entre parênteses e hora no início. A candidata reconhece ambos e saiu `rc=0`, com dois julgáveis e zero futuros. O retorno bruto do `git blame` da base fica [nao verificado]. `x_provas.txt:1` · `x_provas.txt:5` · `x_provas.txt:11` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:25` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:37` · `app/docs/RELATO.md:10282` · `app/docs/RELATO.md:10389`

**FILA — mutante de recorte.** O `-L 10282,10282` declarado cai já no primeiro fixture curto, por pedir linha inexistente. O fixture longo cobre a perda silenciosa por outro caminho. Ele exige dois julgáveis e a acusação do futuro na linha 10389, mesmo quando um recorte até 10282 devolve um título válido. Os demais mutantes relatados têm asserções que exercitam a regra alterada. `x_entrega.md:5` · `x_entrega.md:13` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:195` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:230`

**Escrita, relógio e falhas.** As escritas explícitas da prova ficam no `mktemp` e o `trap` remove `${T:?}`. Os casos usam instantes fixos, com uma leitura do relógio na chamada viva. Falha de preparo, Git ausente e `blame` com retorno de erro saem vermelho. **FILA:** falha do `rm` no `trap` pode preservar o verde, como na main. A entrega relata verde sob Landlock. A execução em `bwrap` e o `git status` bruto ficam [nao verificado]. `bin/tests/test_hora_da_secao_nao_e_futura.sh:18` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:53` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:149` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:163` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:286` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:60` · `x_entrega.md:15`

**FILA — viradas com os títulos reais.** `11:59 FUJ-FECHA` passaria se entrasse às `23:59` de 30/11 ou 31/12 anunciando as `11:59` do dia seguinte. O selo usa o dia da autoria. O `25/11 13:58` entre parênteses cairia com autoria em 31/10 do mesmo ano, mas passaria com autoria em 31/12 se a intenção fosse novembro do ano seguinte. O ano também vem da autoria, como já ocorria na main para a forma legada. Adiantamento efetivo desses títulos fica [nao verificado]. `app/docs/RELATO.md:10282` · `app/docs/RELATO.md:10389` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:78` · `bin/tests/test_hora_da_secao_nao_e_futura.sh:96` · `07659dc8a:bin/tests/test_hora_da_secao_nao_e_futura.sh:42`

## 13/12 03:41 · sessao cffd6108fb0f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar o universo da mordida e fechar a prova pareada | onde: bin/tests/test_esmeril_celula_censo.sh:65

### Bloqueios

1. **Célula e Turno perderam parte do universo na fase que morde.** A raiz lê Python fora de produção e referências em `.sh`, `.html`, `.js` e outros textos. A cópia recebe apenas o Python enumerado por `producao()` e os dois instrumentos. Igualar os contadores antes do plantio deixa essa diferença passar. **Mutante que a main pegaria:** somar como chamador de produção uma menção em `bin/tests/*.sh` a um candidato do módulo extra. O próprio selo da main contém o nome que planta. Com a árvore gravável, o mutante faria o sítio deixar de contar como órfão e a main falharia na mordida. Na candidata, o `.sh` fica fora da cópia e o mutante ainda dá `MORDE`. É um contraexemplo por leitura do código. `07659dc8a:bin/tests/test_esmeril_celula_censo.sh:53` · `bin/esmeril_celula_censo.py:168` · `bin/esmeril_celula_censo.py:176` · `bin/esmeril_celula_censo.py:194` · `bin/esmeril_turno_censo.py:276` · `bin/esmeril_turno_censo.py:284` · `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_celula_censo.sh:95` · `bin/tests/test_esmeril_turno_censo.sh:97`
2. **A prova pareada continua incompleta.** O anexo agora mostra as causas dos seis vermelhos da base. C16 e Pouso falham no `mktemp`, os três esmeris falham no plantio e Espera soma a varredura do `bin/` à do `scratch`. O relato, porém, descreve `chmod -R a-w` e contagens `8/7` em Espera. A prova anexa registra `Read-only file system` e `9/8`. Qual execução corresponde a cada ambiente, a rodada gravável e o `git status` antes/depois de cada rodada ficam [nao verificado]. `x_pedido.md:31` · `x_entrega.md:7` · `x_entrega.md:16` · `x_entrega.md:30` · `x_provas.txt:5` · `x_provas.txt:23` · `x_provas.txt:51` · `x_provas.txt:78` · `x_provas.txt:108` · `x_provas.txt:127` · `bin/selo_espera_por_processo.sh:42` · `bin/selo_espera_por_processo.sh:63`

### Selos e laudo anterior

- **Bloqueio anterior 1, curado.** Os três plantios ficam no temporário, onde a cópia recebe o conteúdo dos arquivos e recusa um nome ocupado antes de escrever. O `-h` do `tar` anterior já seguia o link na leitura, como relata D1. A guarda nova resolve a colisão pelo nome. **Bloqueio anterior 2, curado para o caso `app/media` e para a atribuição do delta.** Os censos medem a mesma cópia antes e depois, exigem delta exato e conferem os nomes plantados. O universo omitido de Célula e Turno é o bloqueio 1 deste laudo. `x_laudo_anterior.md:5` · `x_laudo_anterior.md:7` · `x_entrega.md:20` · `bin/esmeril_comum.py:29` · `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_celula_censo.sh:75` · `bin/tests/test_esmeril_chamado_censo.sh:86` · `bin/tests/test_esmeril_chamado_censo.sh:112` · `bin/tests/test_esmeril_turno_censo.sh:107` · `bin/tests/test_esmeril_turno_censo.sh:134`
- **Bloqueio anterior 3, curado no código de C16, pendente na prova.** C16 e Pouso preservam os casos positivos, rodam os bytes do `suite.sh` julgado e usam a data fixa da pista. O `cmp` de C16 agora reprova o retorno do `sed` dentro do selo. Nos diagnósticos apresentados, D1 morre pela colisão, D2 pela divergência antes do plantio, D3 pelo delta ausente e D5 pelos bytes diferentes. Os mutantes registrados de C16 e Pouso passam pelo filtro do motivo esperado. Em `reescreve_recibo_vermelho`, o `cmp` do dublê barra o recibo alterado antes do juiz. `x_laudo_anterior.md:9` · `x_entrega.md:20` · `x_entrega.md:23` · `bin/tests/test_suite_pista_c16.sh:67` · `bin/tests/test_suite_pista_c16.sh:82` · `bin/tests/test_suite_pista_c16.sh:256` · `bin/tests/test_suite_pista_c16.sh:300` · `bin/tests/test_suite_pouso_na_pista.sh:133` · `bin/tests/test_suite_pouso_na_pista.sh:890` · `bin/tests/test_suite_pouso_na_pista.sh:1009`
- **Espera** preserva a contagem, o nome do arquivo de código, a exclusão do comentário e o retorno esperado. Repete o par no `scratch` e em um `bin/` mínimo. A régua ainda chama o censo do `bin/` inteiro. Os seis selos usam temporários com limpeza protegida. Nos três esmeris, falha do instrumento antes ou depois do plantio reprova. Efeitos fora do temporário durante as rodadas anexadas ficam [nao verificado]. `bin/tests/test_selo_espera_processo_morde.sh:14` · `bin/tests/test_selo_espera_processo_morde.sh:23` · `bin/regua.sh:70` · `bin/tests/test_suite_pista_c16.sh:8` · `bin/tests/test_suite_pouso_na_pista.sh:8` · `bin/tests/test_esmeril_celula_censo.sh:78` · `bin/tests/test_esmeril_celula_censo.sh:92` · `bin/tests/test_esmeril_chamado_censo.sh:89` · `bin/tests/test_esmeril_chamado_censo.sh:107` · `bin/tests/test_esmeril_turno_censo.sh:110` · `bin/tests/test_esmeril_turno_censo.sh:129`

### Fila

- **Dívida dos esmeris.** A prova da candidata mostra as mordidas passando. Os censos estáticos confirmaram Célula `6→7`, Turno `3→5` e Chamado `0→2` sem dono. As duas atribuições de Chamado vêm da troca em memória e da restauração no `finally` de `_vivas_entre`. São dívida do classificador de escritas persistentes. Os dois sítios sem dono sustentam o vermelho de Chamado por si. `x_provas.txt:61` · `x_provas.txt:90` · `x_provas.txt:121` · `bin/esmeril_celula_censo_de_hoje.txt:5` · `bin/esmeril_turno_censo_de_hoje.txt:5` · `bin/esmeril_chamado_censo_de_hoje.txt:29` · `app/chamados/models.py:383` · `app/chamados/models.py:398` · `app/chamados/services/validacao.py:210` · `app/chamados/juizes.py:2830`
- **Falha herdada em Espera.** O auxiliar Python pode retornar `1` e o instrumento prosseguir. Como os dois plantios são `.sh`, o selo pode passar com essa parte da varredura inoperante. `bin/selo_espera_por_processo.sh:45` · `bin/tests/test_selo_espera_processo_morde.sh:24`

## 13/12 03:38 · sessao 49304ea42ec3 · PUSH-DISPUTA-SEM-PERGUNTA · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda na sombra e construir os RED da varredura e do repasse | onde: app/chamados/services/disputa_emissao.py:684-702,1323-1335

## 1. ENTRADA-DE-OBRA

**(a) Já faz?** O código confirma o convite sem pergunta. No nascimento, `criar_ou_atualizar_disputa` chama o gerador, descarta o retorno e pede o push. Na disputa existente, também descarta o retorno da rodada principal e da cauda de entradas pendentes. Basta `novos` para pedir o push. O remetente usa o primeiro motivo para montar “Toque para responder” e tenta Web Push e FCM. Entrega ao aparelho [nao verificado]. `app/chamados/services/disputa_emissao.py:684-702,1923-1945`

Além dos caminhos que devolvem lista vazia, há um caso em que a lista vem **preenchida e nenhuma pergunta nasceu**. A porta pode devolver uma pergunta canônica de outra disputa, inclusive fechada, com `_criada=False`. O gerador acrescenta essa pergunta ao retorno. `app/chamados/models.py:3305-3320,3529-3541` `app/chamados/services/disputa_emissao.py:449-481`

| Caminho real | Como chega ao convite |
|---|---|
| API e kernel core, `api_bater_ponto` | A saída sem entrada e o ramo da segunda entrada podem enviar `orfao_14h` com o contexto sob `saida_sem_entrada` ou `entrada_sem_saida`. O texto de `orfao_14h` exige data. Sem a data na chave esperada e sem dia de trabalho fornecido pela grade, o gerador pula o motivo. A fixture de saída retroativa sem escala já chega à abertura da disputa. O teste existente de ponta a ponta para o push vazio [nao verificado]. `app/api/views.py:627-651,738-760` `app/api/views_core.py:616-640,727-749` `app/chamados/catalogo/perguntas.py:48-53` `app/chamados/services/disputa_emissao.py:47-91,354-376` `app/api/tests/test_api_bater_ponto.py:197-232` |
| PWA, `triagem_batida` | Envia `saida_sem_entrada` só depois de obter o dia da batida gravada. Esse caminho pode ficar sem pergunta nova por deduplicação ou reuso canônico do mesmo fato. O cenário de data ausente da API tem outra entrada. `app/ponto/views.py:368` `app/ponto/services/triagem_batida.py:645-654,720-741` `app/chamados/services/disputa_emissao.py:420-430,454-481` `app/chamados/models.py:3305-3320` |
| Cron `marcar_foto_ausente_retro --apply`, 08:25 | Revarre três dias e envia `foto_ausente` com o ID da batida. Se a foto segue ausente depois de fechada a disputa anterior e a pergunta daquele episódio continua canônica, a revarredura pode abrir outra disputa, receber a pergunta antiga da porta e chegar ao push com zero filhas na nova disputa. `app/config/crons.py:734` `app/ponto/management/commands/marcar_foto_ausente_retro.py:43-77,93-103` `app/chamados/models.py:3305-3320,3541` `app/chamados/services/disputa_emissao.py:480-481,684-687` |
| Repasse de órfãos, por cron ou ação manual | É outro chamador do mesmo remetente. Sem ata, o repasse pode abrir uma disputa com zero perguntas, acender o aviso e conservar a disputa aberta. Com `notificar_repasse` ligado, chega ao push. A fixture existente comprova a disputa aberta e vazia com `notificar=False`. Os crons usam o padrão `True`: `detectar_ausencias` e `processar_alertas_turno` a cada 5 minutos, `processar_alertas_avancados` a cada 30. `app/chamados/services/disputa_emissao.py:1046,1131,1217-1222,1315-1335` `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:44-61` `app/ponto/management/commands/detectar_ausencias.py:816` `app/ponto/management/commands/processar_alertas_turno.py:385` `app/ponto/management/commands/processar_alertas_avancados.py:159` `app/config/crons.py:398-400` |
| Sinal, cartório e consumo de eventos | A fábrica chega ao emissor pela célula julgada, sob `push_disputa_silenciado`. O backfill também ativa esse silêncio. São caminhos reais de emissão de pergunta com o transporte calado pelo contexto. `app/ponto/signals.py:105,162-192` `app/chamados/signals.py:230` `app/ponto/services/cartorio.py:1171` `app/chamados/reconciliador.py:1608` `app/chamados/services/fabrica_da_celula.py:165-174,218-219,288-301` `app/chamados/management/commands/backfill_fio_morto_e4b.py:467` |

**Já existe guarda?** Sim. A cobrança usa a pendência real do app e recusa lista vazia. O chamador da recobrança exige pergunta viva e sem resposta. No repasse, o fecho pelo C7 retorna antes do push quando o julgamento conclui que nada falta. A falta de ata só acende o aviso e pode passar pelo envio. A varredura tem o silêncio contextual e os filtros de transporte por usuário, assinatura e token. O alerta diário das 08:50 tem outro texto, “Procure a supervisao”, e deduplica por dia. `app/chamados/services/cobranca.py:45-48,140-157` `app/chamados/views.py:1438-1456` `app/chamados/services/disputa_emissao.py:1323-1335,1901-1922` `app/chamados/push_utils.py:20-26,114-118` `app/chamados/fcm_utils.py:101-106` `app/ponto/management/commands/alertar_disputas_pendentes.py:34-64` `app/config/crons.py:800`

**(b) Quanto afeta?** Há registro histórico de 11 disputas sem pergunta no levantamento S127. O total atual e a quantidade de pushes efetivamente entregues [nao verificado]. A trilha `disputa_aberta` registra o nascimento com origem. `pergunta_emitida` registra o nascimento real da pergunta. A agregação não produz a mesma trilha, o emissor descarta os retornos dos transportes e o sucesso FCM registra tipo e ID da mensagem sem ID da disputa. `app/chamados/tests/test_disputa_s127.py:4-5,53-56` `app/chamados/services/disputa_emissao.py:545-581,608-617,1933-1943` `app/chamados/models.py:3553-3564` `app/chamados/fcm_utils.py:85-87`

A sonda mede dois recortes. A fotografia conta disputas abertas sem linha, sem pendência própria e sem pendência própria com canal configurado, além de colaboradores sem pendência alguma. A coorte conta aberturas auditadas da API, PWA e cron da selfie sem lavra de pergunta na janela. Escolhi 60 segundos como janela inicial configurável. Uma lavra tardia ou de outro ato na mesma disputa afeta essa aproximação. A coorte cobre nascimentos auditados pela porta da varredura. O repasse entra na fotografia. `app/chamados/services/pergunta_no_app.py:45-79,106-118` `app/core/canal.py:12-30` `app/chamados/services/disputa_emissao.py:608-617,1161-1166` `app/chamados/models.py:3553-3564`

**Sonda completa**, para passar por stdin a `python3 -B - --schema <schema> --desde <AAAA-MM-DD> --sistema-id <id>`, a partir de `app/`. Usa as funções reais de leitura, a guarda SQL existente e uma transação PostgreSQL somente leitura. Desativa a criação de diretório e os handlers de arquivo do bootstrap. A sintaxe foi conferida. Execução no banco e contagens [nao verificado]. `app/scripts/medir_custo_frota_razao.py:28-45` `app/config/settings/sombra.py:47-60` `app/config/settings/saas.py:117-139,160-164` `app/chamados/management/commands/diff_e3_sombra.py:30-38,109-117` `app/chamados/juizes.py:1354-1364,1422-1424`

```python
import argparse
import json
import logging
import os
import re
import sys
from collections import Counter
from datetime import date, datetime, time, timedelta
from unittest.mock import patch

ORIGENS = {"api_bater_ponto", "pwa_bater_ponto", "cron_foto_ausente"}
RE_ORIGEM = re.compile(r"\borigem=(\S+)\s+chamado=")
RE_DISPUTA = re.compile(r"\bdisputa=(\d+)\s+celula=")


def medir(args):
    import django
    from django.conf import settings

    os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
    with patch("os.makedirs"):
        settings.LOGGING_CONFIG = None
    logging.disable(logging.CRITICAL)
    django.setup()

    from django.contrib.auth.models import User
    from django.db import connection, transaction
    from django.db.models import Exists, OuterRef
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from chamados.juizes import tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import DisputaSupervisao, PerguntaDisputa
    from chamados.services.pergunta_no_app import consulta_do_app
    from core.canal import canal_de_push, com_webpush
    from core.models import LogAuditoria

    db = connection.settings_dict
    if (db["NAME"], db["HOST"]) != ("sombra", "sombra_db"):
        raise RuntimeError("Banco fora da sombra")

    fotografia = Counter(disputas_abertas=0, disputas_sem_linha=0,
                         disputas_sem_pendente_propria=0,
                         disputas_sem_pendente_propria_com_canal=0)
    por_origem = {
        origem: Counter(aberturas_auditadas=0, sem_lavra_na_janela=0)
        for origem in ORIGENS
    }
    janela = timedelta(seconds=args.janela_segundos)
    with schema_context(args.schema), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        with connection.execute_wrapper(somente_leitura):
            if not User.objects.filter(pk=args.sistema_id, username="sistema").exists():
                raise RuntimeError("ID de sistema ausente ou incorreto")
            agora = timezone.now()
            desde = timezone.make_aware(datetime.combine(args.desde, time.min))
            corte = agora - janela
            trilha = LogAuditoria.objects.filter(criado_em__range=(desde, agora))
            aberturas = {}
            for did, ts, desc in trilha.filter(
                modelo="DisputaSupervisao", acao="disputa_aberta"
            ).values_list("objeto_id", "criado_em", "descricao").iterator():
                origem = RE_ORIGEM.search(desc)
                if did is not None and ts <= corte and origem and origem[1] in ORIGENS:
                    aberturas[did] = (ts, origem[1])

            com_lavra = set()
            for ts, desc in trilha.filter(
                modelo="PerguntaDisputa", acao="pergunta_emitida"
            ).values_list("criado_em", "descricao").iterator():
                ref = RE_DISPUTA.search(desc)
                ato = aberturas.get(int(ref[1])) if ref else None
                if ato and ato[0] <= ts <= ato[0] + janela:
                    com_lavra.add(int(ref[1]))
            for did, (_, origem) in aberturas.items():
                grupo = por_origem[origem]
                grupo["aberturas_auditadas"] += 1
                grupo["sem_lavra_na_janela"] += int(did not in com_lavra)

            filhas = PerguntaDisputa.objects.filter(disputa_id=OuterRef("pk"))
            abertas = list(DisputaSupervisao.objects.filter(fechada_em__isnull=True)
                           .annotate(tem_linha=Exists(filhas)).select_related("colaborador"))
            colabs = {d.colaborador_id: d.colaborador for d in abertas}
            web = com_webpush(list(colabs))
            with tranca_em_lote(sistema_pk=args.sistema_id):
                pendentes = {
                    cid: {p.disputa_id for p in consulta_do_app(c, agora=agora)["pendentes"]}
                    for cid, c in colabs.items()
                }
            fotografia["colaboradores_com_disputa_aberta"] = len(colabs)
            sem_pendente = set()
            for disputa in abertas:
                ids = pendentes[disputa.colaborador_id]
                sem_da_disputa = disputa.pk not in ids
                fotografia["disputas_abertas"] += 1
                fotografia["disputas_sem_linha"] += int(not disputa.tem_linha)
                fotografia["disputas_sem_pendente_propria"] += int(sem_da_disputa)
                fotografia["disputas_sem_pendente_propria_com_canal"] += int(
                    sem_da_disputa and canal_de_push(disputa.colaborador, web)
                )
                if not ids:
                    sem_pendente.add(disputa.colaborador_id)
            fotografia["colaboradores_sem_pendente_alguma"] = len(sem_pendente)
    return {"estoque": dict(fotografia), "aberturas_por_origem": dict(por_origem),
            "janela_segundos": args.janela_segundos}


def main():
    sys.dont_write_bytecode = True
    parser = argparse.ArgumentParser()
    parser.add_argument("--schema", required=True)
    parser.add_argument("--desde", type=date.fromisoformat, required=True)
    parser.add_argument("--sistema-id", type=int, required=True)
    parser.add_argument("--janela-segundos", type=int, default=60)
    args = parser.parse_args()
    if args.janela_segundos < 1:
        parser.error("a janela precisa ser positiva")
    try:
        resultado = medir(args)
    except Exception:
        raise SystemExit("Sonda interrompida. Detalhes individuais suprimidos.") from None
    print(json.dumps(resultado, sort_keys=True))


if __name__ == "__main__":
    main()
```

**(c) Cabe na origem?** Sim, como cura de código no emissor. A entrada pode estar válida e ainda encontrar uma pergunta canônica anterior, ou o repasse pode ter razão para aguardar a ata. O aviso de falta de data já existe. A decisão que falta é condicionar o convite ao que a pessoa pode responder. `app/chamados/services/disputa_emissao.py:354-376,684-702,1315-1335` `app/chamados/models.py:3305-3320` `app/chamados/services/pergunta_no_app.py:70-79,106-118`

## 2. MAPA

- **Origem → gravação → transporte.** Batida, cron ou repasse entrega motivo e contexto. O emissor abre ou agrega a disputa e tenta abrir a pergunta pela porta datada ou de conversa. Em seguida o remetente manda `/meu-atendimento/` como URL Web Push. O FCM recebe título, corpo e `tipo='disputa'`. `app/chamados/services/disputa_emissao.py:531-581,602-618,441-481,1933-1943` `app/chamados/fcm_utils.py:73-81,101-106`
- **Toque no PWA.** O service worker ignora a URL do payload e foca a primeira janela encontrada ou abre `/`, o dashboard. A rota web declarada do atendimento é `/chamados/meu-atendimento/`. O destino do toque no APK [nao verificado]. `app/static/sw.js:102-108` `app/core/urls.py:17,24` `app/config/urls.py:28` `app/chamados/urls.py:17`
- **O que a pessoa vê.** No atendimento web, um chamado visível pode mostrar assunto, status e conversa, sem formulário de questionário para aquela disputa. Se a lista da aba Pendências inteira estiver vazia, aparece “Nenhuma pendência. O sistema não está pedindo nada de você.” Uma pendência de outro chamado ou uma ação separada para declarar hora pode aparecer. Na API, quando o colaborador inteiro está sem pendências, `em_disputa` é falso e `perguntas` é `[]`. `app/chamados/views.py:559-569,608-615` `app/templates/chamados/partials/_card_atendimento.html:9-41,73-78,213-229` `app/templates/chamados/meu_atendimento.html:116-128` `app/api/views.py:2485-2487,2542-2557`
- **Padrão.** A porta aplica a decisão usando a fonte única de pendência do app, que já combina C6 e o juiz de resposta da L-130. Os RED selam a consequência observável no transporte. `app/docs/GLOSSARIO.md:12,14-15,26,33` `app/docs/PLANO-PADROES.md:44-49` `app/chamados/services/pergunta_no_app.py:45-79,106-118`

## 3. CENSO FECHADO

Chamadas diretas de produção das funções do desenho na árvore entregue. Os valores novos ficam em memória no ato. O desenho preserva as assinaturas existentes para quem usa os retornos atuais e acrescenta um coletor opcional de nascimentos. `app/chamados/services/disputa_emissao.py:258-305,449-481,649-703`

- **`criar_ou_atualizar_disputa`** — definição em `app/chamados/services/disputa_emissao.py:649`. Chamadas em `app/api/views.py:758`, `app/api/views_core.py:747`, `app/ponto/services/triagem_batida.py:731`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`, `app/chamados/services/fabrica_da_celula.py:172`. Reexport em `app/chamados/models.py:5417`.
- **`gerar_perguntas_disputa` e `perguntar_entradas_pendentes`** — definições em `app/chamados/services/disputa_emissao.py:258,301`. O gerador é chamado em `app/chamados/services/disputa_emissao.py:295,685,697`, `app/chamados/services/fabrica_da_celula.py:174` e `app/chamados/management/commands/smoke_chamados.py:103`. A cauda é chamada em `app/chamados/services/disputa_emissao.py:700,1315`. Ambos são reexportados em `app/chamados/models.py:5417`.
- **`criar_disputa_a_partir_de_chamados_orfaos`** — definição em `app/chamados/services/disputa_emissao.py:1046`. Chamadas em `app/chamados/services/acoes_disputa.py:229`, `app/chamados/services/pergunta_no_app.py:289`, `app/chamados/services/cobrar_dia.py:49`, `app/ponto/management/commands/processar_alertas_avancados.py:159`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/detectar_ausencias.py:816,828`. **`criar_disputa_ancora_de_chamado`** — definição em `app/chamados/services/disputa_emissao.py:1347`, chamada em `app/chamados/services/acoes_disputa.py:196`. Ambos são reexportados em `app/chamados/models.py:5417`.
- **Remetente e silêncio.** `_enviar_push_disputa_colab` tem quatro chamadas de produção no próprio arquivo e um reexport. `_PUSH_SILENCIADO` e `_PUSH_PREVISTOS` são escritos e restaurados pelo contexto e lidos pelo remetente. Os consumidores de produção do contexto são a fábrica e o backfill. `app/chamados/services/disputa_emissao.py:31,686,702,1335,1426,1897-1922` `app/chamados/models.py:5417` `app/chamados/services/fabrica_da_celula.py:218` `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`
- **Valores e campos.** `_abrir_ou_agregar_disputa` calcula `nascida` e `novos`, e a varredura os consome. As portas `abrir` e `abrir_conversa` devolvem `_criada` ao gerador. A porta do modelo continua gravando o vínculo da pergunta e a consulta do app continua lendo o vínculo e o estado. O coletor proposto recebe `(pk, motivo)` apenas no nascimento real do gerador e da sua cauda. A porta de convite consome esses valores. O desenho altera zero campos persistidos. `app/chamados/services/disputa_emissao.py:545-581,602-618,449-481,674-702` `app/chamados/models.py:2933-2939,3305-3332,3541-3564` `app/chamados/services/pergunta_no_app.py:53-79,106-118`
- **Leitor canônico reutilizado.** `consulta_do_app` já é chamada pela API, aviso de texto, cobrança e projeção do app. `particao_do_app` também é lida pela tarefa do dia. A nova leitura proposta fica no emissor. `app/api/views.py:989,2485` `app/chamados/services/aviso_pendencia.py:9` `app/chamados/services/cobranca.py:48` `app/chamados/services/pergunta_no_app.py:79,106-118,133` `app/chamados/services/tarefa_do_dia.py:672-673`

## 4. DESENHO NA ORIGEM E RED

Na varredura, coletar só os IDs que a porta devolveu com `_criada=True`, incluindo os da cauda quando ela roda. Para disputa nova, considerar os motivos da entrada. Para disputa já aberta, manter a cadência de `novos`. A porta de convite intersecta os candidatos com as pendências reais da própria disputa e usa um motivo dessa interseção no texto. No repasse, escolhi manter a cadência de `notificar_repasse` e exigir pendência da própria disputa entre os motivos anunciados. Na âncora, a candidata é a conversa que acabou de abrir. Assim o repasse sem ata continua aberto, com seu aviso interno e sem convite quando o app está vazio. `app/chamados/services/disputa_emissao.py:295-298,449-481,684-702,1131,1315-1335,1414-1426,1926-1937` `app/chamados/services/pergunta_no_app.py:70-79,106-118`

Na varredura, manter o agrupamento e as duas etapas de pergunta sob a mesma transação e a ordem de trava existente. Isso cobre a corrida em que uma chamada ganha `novos` e outra ganha o nascimento da pergunta. Para envio real, publicar depois do commit e reler a pendência candidata antes do transporte. Para silêncio ou coleta de previstos, resolver no contexto do ato, antes de ele restaurar o `ContextVar`. Essa escolha preserva a prévia do backfill e cobre rollback de uma transação externa. `app/chamados/services/disputa_emissao.py:531-547,677-702,1901-1922` `app/chamados/models.py:3375-3380` `app/chamados/management/commands/backfill_fio_morto_e4b.py:455-491`

Casos propostos. Nos RED de transporte, observar Web Push e FCM com dublês e exercitar as portas reais de emissão e leitura. Resultado da execução dos RED e dos mutantes [nao verificado]. `app/chamados/services/disputa_emissao.py:1933-1943`

| RED ou controle | Fixture e asserto | Mutante que mata |
|---|---|---|
| 

[truncado em 20000 de 24660 caracteres]

## 13/12 03:37 · sessao 4d121bc17796 · CARD-SEM-DIA-OFERECE-FORMULARIO · leitura · origem=Code

RESUMO: achado | proximo: medir na sombra e fixar os REDs de HTML e API | onde: app/chamados/services/fio.py:624

## 1. Entrada de obra

**Já faz?** A porta já recusa a declaração quando o juiz do dia devolve `None`. O card ainda oferece os formulários nessa situação. O fio inicializa `em_regularizacao_pela_supervisao=False`, pula o chamado sem dia e deixa o template cair no ramo com “Enviar hora” e, quando há opções de escape, “Enviar motivo”. Para entradas válidas, as duas portas devolvem `sem_data` com a mesma mensagem. O teste existente, apesar do nome, só verifica que o flag do O318 fica falso. Ele não renderiza o card nem chama a porta nesse caso. `app/chamados/services/fio.py:515`, `app/chamados/services/fio.py:624`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/chamados/partials/_card_atendimento.html:397`, `app/templates/chamados/partials/_card_atendimento.html:406`, `app/chamados/services/declaracao_texto.py:190`, `app/chamados/services/declaracao_texto.py:321`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201`

**Quanto afeta?** A sombra de 18/10 registrou **680 de 2.890 cards de furo sem pergunta viva**, ou **23,5%**. O número atual e a renderização em produção ficam [nao verificado]. `app/docs/BACKLOG.md:1809`, `app/chamados/services/declaracao_texto.py:564`

| Superfície | O que a árvore serve |
|---|---|
| **Meu Atendimento e PWA** | O colaborador pode ver o chamado sem dia na lista principal. O recorte usa `criado_em` na competência da empresa, com exceção para destinos de pergunta viva, exclui silenciados e módulos internos. `VIVOS` inclui `aberto`, `em_analise` e `registrado`. O formulário genérico do furo exige `aberto` ou `em_analise`, sem ticket GLPI e sem pergunta viva acionável. As abas Pendências e Solicitações incluem o mesmo partial. `app/chamados/catalogo/motor.py:24`, `app/chamados/services/janela_colab.py:49`, `app/chamados/views.py:560`, `app/chamados/views.py:607`, `app/chamados/services/fio.py:535`, `app/templates/chamados/meu_atendimento.html:127`, `app/templates/chamados/meu_atendimento.html:144`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/base_app.html:8` |
| **Consulta de arquivados e antigos** | Tem rota e lista próprias, com link para o detalhe. O card de declaração do Meu Atendimento não é incluído nessa lista. `app/chamados/views_arquivar.py:185`, `app/templates/chamados/partials/_meus_arquivados.html:27` |
| **API e app nativo** | `GET /api/chamados/v2/` usa a mesma janela e inclui o chamado sem dia. Para ele, devolve marcos `[]`, marco único `null` e regularização `false`. `pode_responder` continua verdadeiro inclusive para `registrado`, pois significa apenas que o chamado não está encerrado. O POST dessa API anexa texto. A declaração de hora vai pela rota `/chamados/local/<id>/responder/`. A v1 retorna `410`. O botão nos binários iOS e Android atuais fica [nao verificado]. `app/api/views.py:868`, `app/api/views.py:955`, `app/api/views.py:966`, `app/api/views.py:994`, `app/api/views.py:1043`, `app/api/views.py:1089`, `app/api/views.py:1123`, `app/api/views.py:1147`, `app/chamados/urls.py:45` |
| **Admin, DP e gestor** | O fio completo e o modal reaproveitam `montar_chamados_fio` sem o recorte da janela. Renderizam templates próprios. O modal oferece “Aplicar … e validar” a partir de `propostas_texto`, e o leitor já retorna `[]` se o dia não for derivável. `app/chamados/views.py:660`, `app/chamados/views.py:677`, `app/chamados/views.py:698`, `app/chamados/views.py:870`, `app/chamados/views.py:890`, `app/chamados/views.py:928`, `app/chamados/services/fio.py:704`, `app/chamados/services/declaracao_texto.py:622`, `app/templates/chamados/partials/modal_fio.html:128` |

**Cabe na origem?** Cabe na origem da **decisão de oferecer o formulário**, em `declaracao_texto.py`. A validação já existe. A frase e a orientação também já existem: “Chamado sem dia; fale com a supervisao.” Hoje aparecem como erro depois do POST. A cura é disponibilizar a mesma recusa antes do envio e suprimir as duas ações que dependem de dia. Um botão ou link de contato específico para esse caso fica [nao verificado]. Para emissão, há caminhos que já gravam `data_turno` e há acervo sem dia registrado no catálogo. Validar a emissão pode prevenir casos novos de um emissor identificado, mas não corrige o card do acervo. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/views.py:1066`, `app/chamados/views.py:1090`, `app/templates/chamados/meu_atendimento.html:415`, `app/templates/chamados/meu_atendimento.html:443`, `app/ponto/management/commands/detectar_ausencias.py:703`, `app/ponto/management/commands/processar_alertas_turno.py:335`, `app/chamados/catalogo/modulos.py:18`, `app/docs/LEIS-UI.md:39`

### Sonda de contagem

A sonda mede o acervo por status, o formulário que o HTML realmente renderiza e os registros que o GET realmente entrega. Para reproduzir o recorte histórico, compare `acervo_sem_dia_e_sem_pergunta_viva` com `acervo_sem_pergunta_viva`. Para exposição na tela, compare `html_sem_dia_oferece_hora` com `html_oferece_hora`. Ela testa as portas reais somente em chamados que o juiz já classificou como sem dia. O único efeito substituído é `nota.marcar_lidas`, pois o GET faz um `UPDATE`. A configuração aponta para o banco lateral `sombra`, schema `juliani`, e a transação é somente leitura. Sintaxe conferida. Execução contra o banco e contagens atuais [nao verificado]. `app/chamados/services/fio.py:448`, `app/chamados/juizes.py:90`, `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/api/views.py:1015`, `app/chamados/services/nota.py:126`, `app/config/settings/sombra.py:7`, `app/config/settings/sombra.py:28`

A partir de `app/`, passe o bloco abaixo pela entrada padrão de `python3 -B -`. A saída contém só contagens e, em caso de falha, o tipo da exceção.

```python
import json
import logging
import os
import sys
from collections import Counter
from unittest.mock import patch

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"


def medir():
    import django
    from django.conf import settings

    settings.LOGGING_CONFIG = None
    django.setup()

    from django.db import connection, transaction
    from django.template.loader import render_to_string
    from django_tenants.utils import schema_context
    from rest_framework.test import APIRequestFactory, force_authenticate

    from api.views import api_chamados_v2
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dia_do_fato
    from chamados.models import ChamadoColaborador
    from chamados.services import declaracao_texto as decl, nota
    from chamados.services.fio import montar_chamados_fio
    from colaboradores.models import Colaborador

    if connection.vendor != "postgresql" or connection.settings_dict["NAME"] != "sombra":
        raise RuntimeError("A sonda requer PostgreSQL no banco sombra.")

    totais = {status: Counter() for status in VIVOS}
    pessoas = Counter()
    rf = APIRequestFactory()

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        universo = ChamadoColaborador.objects.filter(
            modulo_origem__in=CALADOS_POR_ISENCAO, status_local__in=VIVOS
        )
        ids = universo.order_by().values_list("colaborador_id", flat=True).distinct()
        colabs = Colaborador.objects.filter(pk__in=ids).select_related("empresa", "usuario")
        escapes = decl.escapes_disponiveis()

        for colab in colabs.iterator(chunk_size=100):
            pessoas["com_furo_vivo_no_acervo"] += 1
            acervo = {
                ch.pk: ch for ch in montar_chamados_fio(colab)
                if ch.eh_furo and ch.status_local in VIVOS
            }
            sem_dia = {pk for pk, ch in acervo.items() if dia_do_fato(ch) is None}
            for pk, ch in acervo.items():
                n = totais[ch.status_local]
                n["acervo_furo_vivo"] += 1
                n["acervo_sem_dia"] += pk in sem_dia
                n["acervo_sem_pergunta_viva"] += not ch.tem_pergunta_viva
                n["acervo_sem_dia_e_sem_pergunta_viva"] += (
                    pk in sem_dia and not ch.tem_pergunta_viva
                )

            user = colab.usuario
            if user is None or not user.is_active:
                pessoas["sem_usuario_ativo"] += 1
                continue

            html_afetados = set()
            for ch in montar_chamados_fio(colab, so_janela=True):
                if ch.pk not in acervo:
                    continue
                n = totais[ch.status_local]
                n["html_lista_furo_vivo"] += 1
                n["html_lista_sem_dia"] += ch.pk in sem_dia
                html = render_to_string("chamados/partials/_card_atendimento.html", {
                    "chamado": ch, "escapes_colab": escapes,
                    "cor_disputas_map": {}, "csrf_token": "NOTPROVIDED",
                })
                oferece_hora = 'class="form-declara-hora"' in html
                oferece_escape = 'class="form-escape"' in html
                n["html_oferece_hora"] += oferece_hora
                n["html_sem_dia_oferece_hora"] += ch.pk in sem_dia and oferece_hora
                n["html_sem_dia_oferece_escape"] += ch.pk in sem_dia and oferece_escape
                if ch.pk in sem_dia and oferece_hora:
                    html_afetados.add(ch.pk)
                    r = decl.declarar_hora_colab(ch, "08:03", "esqueci", user)
                    n["porta_hora_confirma_sem_data"] += r["estado"] == "sem_data"
                if ch.pk in sem_dia and oferece_escape and escapes:
                    r = decl.declarar_nao_trabalhou(ch, escapes[0][0], user)
                    n["porta_escape_confirma_sem_data"] += r["estado"] == "sem_data"

            pessoas["html_com_form_hora_sem_dia"] += bool(html_afetados)
            req = rf.get("/api/chamados/v2/")
            force_authenticate(req, user=user)
            with patch.object(nota, "marcar_lidas", return_value=0):
                resp = api_chamados_v2(req)
            if resp.status_code != 200:
                raise RuntimeError("GET v2 sem sucesso.")

            itens = resp.data["chamados"]
            pessoas["api_com_furo_vivo_sem_dia"] += any(item["id"] in sem_dia for item in itens)
            for item in itens:
                pk = item["id"]
                if pk not in acervo:
                    continue
                n = totais[acervo[pk].status_local]
                n["api_lista_furo_vivo"] += 1
                n["api_lista_sem_dia"] += pk in sem_dia
                n["api_sem_dia_pode_responder"] += pk in sem_dia and item["pode_responder"]
                recusa = item.get("recusa_declaracao_furo") or {}
                n["api_sem_dia_sem_sinal_sem_data"] += (
                    pk in sem_dia and recusa.get("estado") != "sem_data"
                )
                n["api_tambem_no_html_com_form_hora_sem_dia"] += pk in html_afetados

    return {"por_status": totais, "colaboradores": pessoas}


if __name__ == "__main__":
    logging.disable(logging.CRITICAL)
    try:
        print(json.dumps(medir(), ensure_ascii=False, sort_keys=True, indent=2))
    except Exception as exc:
        print("sonda interrompida: " + type(exc).__name__, file=sys.stderr)
        sys.exit(1)
```

## 2. Mapa curto

- **Emissão → chamado.** O emissor grava módulo e contexto, e `ChamadoColaborador.abrir` pode ligar a célula a partir do dia forte. Na leitura, `dia_do_fato` tenta célula, data de catálogo ou `data_turno`, batida identificada, disputa de origem e, por último, os carimbos legados do contexto. `criado_em` serve à janela da lista. `app/ponto/management/commands/detectar_ausencias.py:703`, `app/chamados/models.py:1025`, `app/chamados/models.py:1291`, `app/chamados/juizes.py:59`, `app/chamados/juizes.py:90`, `app/chamados/juizes.py:148`, `app/chamados/services/janela_colab.py:67`
- **Chamado → porta e projeção → tela.** As duas portas leem o juiz do dia. O lote já devolve `dia_por_chamado` inclusive com `None`. Fio e API descartam esse `None` antes da projeção por marco, que também devolve `[]` quando chamada isoladamente. A lista vazia perde a distinção entre dia ausente, sem ata e dia sem faltantes. Esse é o ponto em que a recusa deixa de chegar à tela. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/services/declaracao_texto.py:489`, `app/chamados/services/declaracao_texto.py:599`, `app/chamados/services/fio.py:624`, `app/api/views.py:1061`
- **Padrão.** Juiz único para o dia e para a recusa, evitando a derivação paralela. A casca consome o resultado e aplica L4, “botão só existe se age”. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:26`, `app/docs/LEIS-UI.md:39`

## 3. Censo fechado da fatia proposta

O censo cobre os acessos diretos de produção na árvore entregue. `recusa_declaracao_furo` é o nome proposto para o dado de apresentação. Os consumidores dos binários nativos ficam [nao verificado]. `app/api/views.py:1043`, `app/api/views.py:1147`

| Campo ou função | Quem produz ou escreve | Quem lê ou chama |
|---|---|---|
| Resultado `sem_data` das duas portas | `app/chamados/services/declaracao_texto.py:190`, `app/chamados/services/declaracao_texto.py:308` | POST em `app/chamados/views.py:1066` e `app/chamados/views.py:1090`. O JS lê o erro em `app/templates/chamados/meu_atendimento.html:415` e `app/templates/chamados/meu_atendimento.html:443`. |
| `dia_por_chamado` do lote | `app/chamados/services/declaracao_texto.py:583`, `app/chamados/services/declaracao_texto.py:599` | `app/chamados/services/fio.py:624`, `app/api/views.py:1061`. A cura consumiria o valor também quando for `None`. |
| `montar_chamados_fio` | `app/chamados/services/fio.py:448` | Meu Atendimento `app/chamados/views.py:570`, fio gestor `app/chamados/views.py:678`, modal completo `app/chamados/views.py:890`, modal parcial `app/chamados/services/fio.py:704`. |
| `api_chamados_v2` | `app/api/views.py:955` | Rota `app/api/urls.py:73`. Há teste do contrato O318 em `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:235`. |
| `recusa_declaracao_furo` proposto | A decisão sairia da guarda compartilhada em `app/chamados/services/declaracao_texto.py:200`. Os dois pontos de projeção seriam `app/chamados/services/fio.py:624` e `app/api/views.py:1061`, com serialização em `app/api/views.py:1147`. | O partial leria a mensagem em `app/templates/chamados/partials/_card_atendimento.html:222`. Os incluidores são `app/templates/chamados/meu_atendimento.html:127` e `app/templates/chamados/meu_atendimento.html:144`. |

A fatia trabalha com um dado transitório. Os campos persistidos `contexto_json`, `celula`, `modulo_origem`, `status_local` e `ticket_id_glpi` ficam fora da edição proposta. O resultado de `sem_data` também fica fora de `pode_responder`, que atende ao contrato geral do chamado na API. `app/chamados/models.py:52`, `app/chamados/models.py:59`, `app/api/views.py:966`, `app/api/views.py:1123`

## 4. Desenho na origem e REDs

Extrair em `declaracao_texto.py` o retorno antecipado comum das duas portas. A guarda recebe o dia já resolvido e devolve a recusa existente para `None`. Fio e API usam essa guarda com o valor do lote **antes** do `continue`. O partial ganha um ramo para exibir `msg` sem os dois formulários, dentro das guardas atuais de status, GLPI, furo e pergunta viva. `validada_sem_registro` mantém a frase própria do O318. A revalidação da hora sob trava continua no ponto atual. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/services/declaracao_texto.py:359`, `app/chamados/services/fio.py:624`, `app/api/views.py:1061`, `app/templates/chamados/partials/_card_atendimento.html:213`

| Caso proposto | Fixture e asserto | Mutante que deve morrer |
|---|---|---|
| `test_RED_sem_dia_exibe_recusa_e_retira_os_dois_formularios` | Furo `aberto` da janela, sem GLPI, sem pergunta viva e sem nenhum degrau de data. Fazer os dois POSTs válidos como dono, com toque na hora. Ambos dão `400/sem_data` com a mesma frase. Renderizar pelo fio e exigir a frase e ausência de `form-declara-hora` e `form-escape`. `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:97`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201`, `app/chamados/views.py:1042` | Manter o `continue` antes da recusa, mostrar só um aviso com formulário ou esconder só a hora. |
| `test_RED_api_v2_publica_a_recusa_da_porta` | Mesmo chamado no GET autenticado, com um segundo furo datado. Exigir que os dois IDs cheguem, que só o primeiro carregue o mesmo `estado` e `msg` do POST e que seu `pode_responder` continue verdadeiro. `app/api/views.py:994`, `app/api/views.py:1061`, `app/api/views.py:1123` | Curar apenas HTML, retirar o chamado da lista ou derrubar `pode_responder` como atalho. |
| `test_MORDE_sem_data_turno_com_dia_derivavel_mantem_formulario` | Furo sem a chave `data_turno`, com uma célula ligada e marco gravável. Repetir com o último degrau válido em `entrada_timestamp`. Exigir dia real, ausência da recusa no card e formulário presente. `app/chamados/juizes.py:102`, `app/chamados/juizes.py:148`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:64` | Testar ausência da chave JSON ou de `celula_id` na casca. |
| `test_MORDE_dia_sem_ata_ou_sem_faltantes_nao_vira_sem_data` | Dias deriváveis com `sem_celula` e com projeção vazia por falta de marcos. Exigir ausência da nova recusa. No primeiro, manter o formulário e o retorno `indeterminado`. No segundo, preservar o comportamento coberto pelo O318. `app/chamados/services/declaracao_texto.py:348`, `app/chamados/services/declaracao_texto.py:523`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:180` | Tratar `[]` como ausência de dia ou ligar o sinal de falta de ata durante a leitura. |
| `test_MORDE_pergunta_viva_e_carimbo_conservam_as_acoes_proprias` | Para a pergunta viva, usar disputa de outro chamado do mesmo colaborador com destino no card sem dia. Exigir o formulário da pergunta e ausência de declaração genérica. Para o carimbo, usar o caso de marco validado sem registro e o dia misto, e exigir respectivamente a frase O318 e o formulário do marco ainda gravável. `app/chamados/services/fio.py:493`, `app/chamados/services/fio.py:539`, `app/templates/chamados/partials/_card_atendimento.html:78`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:108`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:165` | Pôr a recusa acima da pergunta viva, reutilizar a frase do carimbo ou esconder o dia misto inteiro. |

Contraexemplos de borda para o primeiro RED: repetir com `em_analise`, que tem o mesmo formulário. Em `registrado` e em card com GLPI, exigir ausência do formulário e do novo aviso da declaração. Em chamado silenciado ou fora da janela sem pergunta, exigir ausência da lista principal. Em chamado comum, preservar o formulário de texto. REDs e mutantes descritos, execução [nao verificado]. `app/chamados/catalogo/motor.py:24`, `app/chamados/services/janela_colab.py:61`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/chamados/partials/_card_atendimento.html:429`

## 5. Arquivos e cruzamento

- **Fatia proposta.** `app/chamados/services/declaracao_texto.py:190` para a recusa comum, `app/chamados/services/fio.py:624` e `app/api/views.py:1061` para a projeção, `app/templates/chamados/partials/_card_atendimento.html:222` para a renderização e `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201` p

[truncado em 20000 de 21492 caracteres]

## 13/12 03:37 · sessao 92b6c9c8ba4e · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certifica o RED-CERTO e opus verifica | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:186

Os seis casos entraram em Git real. Os quatro commits temporários usam os mesmos segundos de autoria e committer, derivados de instantes literais com offset `-03:00`. `julga` ficou intacta e a chamada viva faz uma leitura do relógio. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51`, `:152`, `:172`, `:186`, `:216`, `:286`

| Mutante executado em memória | Caso que deu RED |
|---|---|
| Aceitar avanço de pelo menos uma hora no mesmo dia | `futuro longo no mesmo dia` aceitou `16:3x`, 115 min à frente. `bin/tests/test_hora_da_secao_nao_e_futura.sh:189` |
| Acusar passado de mais de uma hora | `passado longo no mesmo dia` acusou `12:3x`, 125 min antes. `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` |
| Usar o mês da autoria no título | `futuro na virada do mes` aceitou `01/11`. Isolado, `passado na virada do mes` perdeu o título `31/10` ao tentar montá-lo como 31 de novembro. `bin/tests/test_hora_da_secao_nao_e_futura.sh:190`, `:192` |
| Trocar o fuso do juiz para UTC | `futuro longo no mesmo dia` aceitou `16:3x`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33`, `:189` |
| Pular rascunhos legados | `rascunho legado pontual` contou um título em vez de dois. Isolado, `rascunho legado futuro` perdeu a acusação de `14:4x`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:217`, `:221` |

Os mutantes de l7b/l7c descritos nos anexos também caíram. Usar a hora da autoria inverteu os vereditos de `13:36` e `15:34` nas três formas e nos dois dias. Limitar o blame à linha 10282 falhou no primeiro caso curto. Recortar até 10282 em relatos longos deixou um julgável e perdeu a acusação da linha 10389. `bin/tests/test_hora_da_secao_nao_e_futura.sh:188`, `:229`, `:238`

O RELATO saiu `rc=0`, com **2 julgáveis e 0 futuros**, em **11,193 s** com a árvore gravável e **14,141 s** com escrita na árvore bloqueada por Landlock e uma pasta temporária isolada. O kernel recusou o namespace do `bwrap`. O `git status --porcelain` foi idêntico antes e depois da execução gravável, com apenas o selo modificado. Nenhum arquivo de prova ficou na cópia. `app/docs/RELATO.md:10282`, `:10389`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:18`, `:286`

## 13/12 03:34 · sessao 26ba37059c26 · - · - · origem=Ronald (tmux)

- No PWA, o toque fecha a notificação e foca a primeira janela disponível ou abre `/`, que é o dashboard. A URL `/meu-atendimento/` enviada no WebPush é ignorada pelo worker. A rota declarada para o atendimento é `/chamados/meu-atendimento/`. O FCM recebe `tipo='disputa'`, título e corpo, sem URL explícita nesse fluxo. Navegação no APK [nao verificado]. `app/static/sw.js:102-108`, `app/core/urls.py:17,24`, `app/config/urls.py:28`, `app/chamados/urls.py:17`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/fcm_utils.py:73-81`.
- No atendimento web, o chamado visível conserva assunto, status e conversa, mas o questionário depende de `perguntas_disputa` e o formulário de `p.viva`. A aba Pendências exibe «Nenhuma pendência. O sistema não está pedindo nada de você.» apenas quando a lista de chamados está vazia. Um chamado de furo pode oferecer separadamente a declaração de hora. Na API, sem nenhuma pendência do colaborador, `em_disputa` é falso e `perguntas` é `[]`. `app/chamados/views.py:559-569,608-615`, `app/templates/chamados/partials/_card_atendimento.html:9-41,73-78,213-229`, `app/templates/chamados/meu_atendimento.html:116-128`, `app/api/views.py:2485-2487,2542-2557`.
- A guarda compartilhada `push_disputa_silenciado` é contextual e cobre a fábrica e o backfill. A cobrança por colaborador recusa zero pendências pelo leitor do app. A rota de recobrança também exige pergunta sem resposta e viva. A porta de repasse pode fechar pelo C7 antes do envio, mas a falta de ata conserva a disputa e ainda alcança o envio se `notificar_repasse` estiver ativo. Nenhuma dessas guardas verifica a pendência nas duas chamadas da varredura. `app/chamados/services/disputa_emissao.py:685-702,1315-1336,1901-1922`, `app/chamados/services/fabrica_da_celula.py:218`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/chamados/services/cobranca.py:45-48,140-157`, `app/chamados/views.py:1438-1456`.
- Para medir, `consulta_do_app` aplica C6 e L-130 e diferencia pendente de histórico. A sonda deve semear `tranca_em_lote` com o ID do usuário de sistema lido por `SELECT`, pois a resolução padrão usa `get_or_create`. O instrumento existente `diff_e3_sombra` já oferece a guarda de SQL e o padrão de semeadura. A fotografia mede pendências atuais e alcance configurado, pois o emissor descarta recibos e o sucesso FCM não inclui ID da disputa. `app/chamados/services/pergunta_no_app.py:45-79,106-118`, `app/chamados/juizes.py:1354-1364,1422-1424`, `app/core/utils.py:17`, `app/chamados/management/commands/diff_e3_sombra.py:30-38,109-117`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/fcm_utils.py:85-87`.
- Um retorno não vazio da geração não basta para decidir envio. A função recebe `(p, _criada)` e acrescenta `p` mesmo quando `_criada` é falso. Um teste com pergunta devolvida pela porta e sem pendência real mata o mutante de usar `bool(retorno)`. O padrão aplicável é uma fonte única para pendência, seguindo C6 e L-130. `app/chamados/services/disputa_emissao.py:446-481`, `app/chamados/services/pergunta_no_app.py:70-79,106-118`, `app/docs/PLANO-PADROES.md:44-49`.

## 13/12 03:34 · sessao 698354c660a0 · - · - · origem=Ronald (tmux)

- **API e kernel core:** `api_bater_ponto` registra a saída retroativa sem entrada como motivo `orfao_14h`, mas grava a data em `saida_sem_entrada`. O ramo da segunda entrada registra o mesmo motivo com contexto `entrada_sem_saida`. A pergunta depende de contexto próprio ou de fallback pela grade com `tipo_dia='trabalho'`. Sem isso, a geração retorna vazia e a disputa nova chama o push. O caso retroativo sem escala já tem fixture que confirma a entrada no ramo. Para testar só o `orfao_14h`, fornecer selfie válida. `app/api/views.py:627-651`, `app/api/views.py:738-760`, `app/api/views_core.py:616-640`, `app/api/views_core.py:727-749`, `app/chamados/services/disputa_emissao.py:47-91`, `app/chamados/services/disputa_emissao.py:349-375`, `app/chamados/services/disputa_emissao.py:684-687`, `app/api/tests/test_api_bater_ponto.py:197-232`.

- **PWA e cron da selfie:** PWA chama com `saida_sem_entrada` e dia de turno resolvido. O cron `marcar_foto_ausente_retro --apply` chama com `foto_ausente` e identidade da batida, revarrendo três dias. Uma pergunta canônica já existente em disputa fechada pode ser reutilizada sem nenhum filho na disputa nova. O gerador inclui o retorno mesmo com `_criada=False`. Fixture do cron: rodada cria pergunta datada, admin carimba e fecha, segunda rodada mantém candidata sem foto e reaproveita a canônica na disputa antiga. `app/ponto/services/triagem_batida.py:724-741`, `app/config/crons.py:734`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:45`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:61-74`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:93-103`, `app/chamados/models.py:2910`, `app/chamados/models.py:3305-3310`, `app/chamados/models.py:3543`, `app/chamados/services/disputa_emissao.py:481`, `app/ponto/tests/test_bug126_selfie_invisivel.py:65-78`.

- **Repasse de órfãos:** com ata ausente, o repasse mantém a disputa aberta, acende o aviso e ainda alcança o mesmo push se `notificar_repasse`. Ele fecha e retorna antes do push se `pode_fechar` e não houve abstenção. Os crons `detectar_ausencias`, `processar_alertas_turno` e `processar_alertas_avancados` chegam ao repasse com notificação padrão. A fixture de ausência de ata já confirma disputa aberta com zero perguntas e usa `notificar=False`. `app/chamados/services/disputa_emissao.py:1046`, `app/chamados/services/disputa_emissao.py:1131`, `app/chamados/services/disputa_emissao.py:1219-1222`, `app/chamados/services/disputa_emissao.py:1254-1257`, `app/chamados/services/disputa_emissao.py:1285-1288`, `app/chamados/services/disputa_emissao.py:1315-1335`, `app/ponto/management/commands/detectar_ausencias.py:816`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/processar_alertas_avancados.py:159`, `app/config/crons.py:398-400`, `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:51-61`, `app/chamados/tests/test_hx_disputa_muda.py:44-50`.

- **Sinais e silenciamento:** `fabrica_da_celula.perguntar`, quinto chamador de produção de `criar_ou_atualizar_disputa`, só é chamado sob silenciamento. Julgamento do cartório por sinais passa por essa fábrica, assim como o backfill. O silêncio é um `ContextVar`, inclusive para coleta de pushes previstos. Se o envio for agendado para depois do commit, a condição e o coletor precisam ser capturados no contexto do ato. `app/chamados/services/fabrica_da_celula.py:165-174`, `app/chamados/services/fabrica_da_celula.py:218-219`, `app/ponto/services/cartorio.py:1171`, `app/ponto/signals.py:105`, `app/ponto/signals.py:162-192`, `app/chamados/signals.py:230`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/chamados/services/disputa_emissao.py:1901-1922`.

- **Impacto:** a trilha grava origem do nascimento, e os retornos do Web Push e do FCM são descartados. O estoque atual pode medir vazias, sem pendente da própria disputa e sem pendente de todo o colaborador pela `consulta_do_app`. Entrega histórica e toque ficam [nao verificado]. Os sete casos de `batida_fora_escala_grave` no backlog pertencem à medida da disputa vazia, não à medida de push entregue. `app/chamados/services/disputa_emissao.py:608-615`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/services/pergunta_no_app.py:70-79`, `app/chamados/services/pergunta_no_app.py:106-118`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:2586`.

## 13/12 03:33 · sessao d133c719a860 · - · - · origem=Ronald (tmux)

- O erro de usar a lista retornada como prova de nascimento é verificável. `gerar_perguntas_disputa` acrescenta a pergunta mesmo com `_criada=False`, e `PerguntaDisputa.abrir` pode devolver uma pergunta de outra disputa. A cura pode transportar separadamente os nascimentos reais das duas etapas, preservar os retornos atuais e cruzar os IDs com `consulta_do_app`, que já determina o que está pendente. `app/chamados/services/disputa_emissao.py:295,449-481,684-702`; `app/chamados/models.py:3305-3320,3529,3541`; `app/chamados/services/pergunta_no_app.py:70-79,106-118`.
- O repasse sem ata é outro caminho para o mesmo texto. O teste existente comprova disputa aberta e zero perguntas com `notificar=False`. Com o default `True`, o ramo sem ata acende o alerta, conserva a disputa e alcança a chamada de push. `detectar_ausencias` chama o repasse pelo default. Na âncora, a conversa é aberta antes de avisar. `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:44-61`; `app/chamados/services/disputa_emissao.py:1046,1131,1217-1222,1323-1335,1414-1426`; `app/ponto/management/commands/detectar_ausencias.py:804-816`.
- A sonda de estoque pode chamar `consulta_do_app`, `com_webpush` e `canal_de_push`. `disputa_aberta` registra origem/motivos só no nascimento e `pergunta_emitida` só na inserção. O log FCM não correlaciona com ID de disputa e o Web Push retorna contagens que o emissor descarta. Alcance de entrega histórico [nao verificado]. `app/chamados/services/pergunta_no_app.py:70-79`; `app/core/canal.py:12-30`; `app/chamados/services/disputa_emissao.py:608-617,1933-1943`; `app/chamados/models.py:3546-3564`; `app/chamados/fcm_utils.py:85-86`; `app/chamados/push_utils.py:59-61`.
- Single Writer Principle e Fitness Functions sustentam, respectivamente, a decisão no emissor e o teste de comportamento. Ausência de motivo em `auditar_disputas` significa outra coisa e os detalhes incluem nomes. `app/docs/GLOSSARIO.md:12,14-15,26`; `app/docs/PLANO-PADROES.md:61-67`; `app/chamados/management/commands/auditar_disputas.py:172-197,211-224`.
- `app/chamados/models.py` é a interseção nominal documentada entre SAÍDA e ATOMICIDADE. Uma cura confinada a `app/chamados/services/disputa_emissao.py` e seu teste específico evita a coincidência nos arquivos registrados. Diff integral de SAÍDA c36 e do comboio ATOMICIDADE [nao verificado]. `app/docs/RELATO.md:1881,1993,2015,2058,2524-2527,3690,3862`; `app/docs/BACKLOG.md:2659`.
- Fiz uma seleção `sed` de 159 linhas na prova da porta, acima da dieta solicitada. [nao verificado]

## 13/12 03:33 · sessao 894b93690498 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar a cobertura do caso (j), alinhar a leitura do fonte ao censo e repetir a prova pareada | onde: bin/tests/test_leitores_de_chave.sh:94

**Bloqueios**

1. **Leitores perdeu parte da asserção de `materializacao.py`.** A main rejeitava qualquer registro `orfas.[]` nas linhas 177–181, em `producao` ou `lacunas`. A l5b exige a função `_plantio_preenche_furo_na_data` e uma posição da lambda `_h_ok`, hoje nas linhas 468–469. Contraprova por leitura: se o instrumento emitir um `orfas.[].hora` espúrio em `materializacao.py:179` e preservar o restante da saída, a asserção da main acusa e a nova deixa passar. A âncora nova cobre o sítio atual da lambda, mas o veto anterior saiu. `bin/tests/test_leitores_de_chave.sh:66` (main, diff anexado) · `bin/tests/test_leitores_de_chave.sh:92–116` · `app/chamados/services/materializacao.py:175–181,468–469` · `x_pedido.md:25`
2. **Leitores introduziu um falso vermelho para fonte Python com BOM UTF‑8.** O censo abre o fonte com `utf-8-sig`. A sonda nova abre o mesmo arquivo com `utf-8` e entrega o BOM ao `ast.parse`, que rejeita o texto. Confirmei a diferença em memória. Nesse cenário o censo aceita o fonte e o selo cai em (j) pelo código de retorno da sonda, antes de julgar a contaminação. `bin/leitores_de_chave.py:754–764` · `bin/tests/test_leitores_de_chave.sh:94,109–116`

**Três bloqueios anteriores**

- **Placar — curado na causa.** A prova da main nomeia o `sed` de BSO e o `-E` do `/bin/grep`. A candidata autoriza os dois argvs exatos e barra as quatro formas de redireção para arquivos numéricos antes do `eval`. O relato registra as 12 recusas. Continuam as três combinações de lastro e retido, a conferência do `TOTAL`, o argv de dry-run e os dois termos do rótulo. `x_provas.txt:2–9` · `x_entrega.md:7` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:499–500,561–566,588–603,654–666`
- **Consulta por `orfas` — curada na causa.** A main ainda declarava `_orfas_da_ata`, cujo lugar no leitor atual é `sobras_da_ata`. O código explica o `rc=2` por declaração sem sítio. O recorte da prova da main mostra o erro posterior de JSON vazio. A l5b corrige as declarações e volta a exigir `rc=0`, leitor e escritor na consulta por chave, além do `--todas`. O mutante que devolve 1 só nessa consulta cai em (a), conforme o relato. A execução direta da **l5 mutada** deu `124`. O `0` da l5 veio do replay de 26 respostas, portanto o verde integral dessa execução fica [nao verificado]. `bin/leitores_de_chave.py:73–84,684–696,825–829` · `app/escala/services/leitor_celula.py:247–267` · `bin/tests/test_leitores_de_chave.sh:52–82` · `x_provas.txt:24–29` · `x_entrega.md:8`
- **Teto — atendido nas rodadas relatadas.** Em cópia sem escrita, leitores levou 246,54 s e placar 2,24 s. Em raiz gravável, 198,38 s e 3,14 s. Leitores somou 137,84 s de CPU, abaixo do alvo de 150 s. Na l5b, (j) relê a mesma saída de (a), (k) guarda o `rc` da consulta que produziu o JSON, e (f)/(f2) partem do mesmo controle positivo com restauração entre os mutantes. As cópias de (f)/(f2)/(k)/(l) caíram para cinco arquivos e preservam os sítios declarados e as asserções locais. A perda de cobertura que encontrei em (j) está no filtro do resultado. `x_entrega.md:3,13–31` · `x_provas.txt:41–42` · `bin/suite_impacto_host.sh:13` · `bin/tests/test_leitores_de_chave.sh:67–116,137–184,192–221` · `bin/leitores_de_chave.py:65–102`

**Fila**

- Em (f)/(f2), cada mutante exige `rc=2`, diagnóstico exato de parâmetro ou função e stdout vazio. Em (k), exige-se a lacuna `RETURNS` com `rc=0` e a perda da semente. Em (l), segue a fragilidade da main de aceitar o JSON com as duas lacunas sem conferir o `rc` dessa consulta. As saídas individuais dos demais mutantes relatados ficam [nao verificado]. `bin/tests/test_leitores_de_chave.sh:152–184,208–221` · `x_entrega.md:9`
- As escritas e limpezas explícitas usam temporários. Em leitores, a data só mede duração. O placar já avaliava atribuições e `TOTAL` fora do censo, já podia ignorar uma falha do censo que deixasse a marca `CENSO`, e já lia a data em indicadores fora do `TOTAL`. BSO e escritas por cron têm fallbacks fora das asserções de lastro. O `git status` antes e depois consta no relato. A saída bruta e qualquer efeito em produção ficam [nao verificado]. `bin/tests/test_leitores_de_chave.sh:35–49,341` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:65–67,594–604,632–656` · `bin/placar_code.sh:197–211,382–384,546–550` · `x_entrega.md:3`

_2756 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
