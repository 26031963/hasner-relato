# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 14:19** · publicado em **30/11/2026 14:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 14:19 · sessao 42155135b4af · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

BLOQUEIA 8

**Causa da c10.** Sim. `P9 rc=3` é o retorno esperado do juiz ao listar a parada. O selo imprime essa linha antes de carregar `disco_estado.py` da cópia. Sem o arquivo, o `exec_module` falha antes da asserção de ponto fixo. A c11 copia o arquivo. Reproduzi a alternância em memória: o controle chegou a `igual` sem regravar e o mutante chegou a `gravou`, o que derruba a asserção `o disco regravou`. `bin/tests/test_rc_sem_colher.sh:73–78,973–1007,1826` · `bin/rc_sem_colher.py:769–780` · `bin/disco_estado.py:444–453`

**Quem carrega o quê.** O juiz importa `codex_admissao` e `hook_stop_fila1`. O hook carrega `disjuntor` para a faixa e a prova de censo. `paradas_no_topo` carrega `app/core/esteira_vigia.py` pelo caminho da cópia. A cópia mínima leva todos esses arquivos. Quem carrega `disco_estado.py` é o P9, que chama `no_topo_disco` diretamente. `retencao_disco` fica em outros caminhos do módulo. O Stop inteiro, usado em T1, chama `relato_afirma_com_prova.py` e carrega `orcamento_contexto`. `_COPIA_BIN=1` leva esses arquivos e a base do checador. `bin/rc_sem_colher.py:140–141,752–758` · `bin/hook_stop_fila1.py:478–485,826–830,1265–1268,1680–1689` · `bin/disco_estado.py:268–270,468–481` · `bin/relato_afirma_com_prova.py:54,62–77` · `bin/tests/test_rc_sem_colher.sh:70–78,983–993,1761–1762`

**Achados**

1. **O controle morde nos casos com sexto argumento.** Uma falha no controle acusa cópia incompleta antes da mutação. Após a troca, qualquer linha iniciada por `AssertionError` basta para `MORTO`, mesmo se vier de outra asserção. Nos 121 mutantes sem sexto argumento, qualquer retorno não zero continua contando como morte. T1 também aceita o bloqueio antecipado do checador, que sai com `rc=0`, pois só imprime o stdout e não o verifica. Conferi as 201 âncoras em memória. Sobreviventes ou mortes novas na execução integral [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1471–1483,1552–1581,1582–1833` · `bin/hook_stop_fila1.py:1714–1719`

2. **O despacho é destacado, mas o executor diverge de (b).** A gramática exige três linhas exatas, recusa `#` e fixa `wrapper.out` e `r.rc`. O executor reconfere os bytes sob a trava, usa `start_new_session=True` e retorna sem esperar. A marca usa a hora após o lançamento, antes de tentar a trava do RELATO. O laudo pede `/bin/sh` fixo com argumentos posicionais. O código entrega o texto do lançador a `/bin/bash -c`. `bin/rc_sem_colher.py:168–175,601–643,823–844,989–994`

3. **O selo de lançamento aceita uma chamada que o wrapper real recusa, e há dois `.rc` elegíveis para o construtor.** `D1-opcoes` passa `--construtor` com papel `verificador`. A gramática aceita e o stub devolve sucesso. O wrapper real recusa essa combinação e também recusa `construtor` sem a opção. Para uma chamada válida de construtor, o wrapper pode publicar `r.md.rc` e o lançador escreve `r.rc`. O juiz aceita ambos e escolhe pelo mtime. D14 usa o stub, que só produz o `.rc` do lançador. `bin/tests/test_rc_sem_colher.sh:1152–1166,1337–1348` · `bin/codex_pergunta.sh:534–535,723–735` · `bin/rc_sem_colher.py:169,261–270,618–643`

4. **A reserva ainda aceita baixa.** O executor atual só acrescenta a reserva e não usa a saída do wrapper para soltá-la. Mesmo assim, `_reservas` interpreta `-<hash>` como remoção. O selo D5/D5-2 usa a forma de três linhas e verifica a permanência após `75` e `2`, mas seus mutantes ainda dependem desse leitor aceitar a baixa artificial. Existência de baixas na trilha viva [nao verificado]. `bin/rc_sem_colher.py:786–809,833–842` · `bin/tests/test_rc_sem_colher.sh:1312–1322,1781–1783`

5. **O item 6 usa outro relógio.** Sem `.rc` e sem volta montada, `PROXIMO.md` recente adia a parada mesmo com `v.outro` vencido. Sem `PROXIMO.md`, um `v.outro` conhecido e vencido vira `desde=?`. O laudo pede os 900 s a partir de `v.outro` e `?` quando ele é zero. R17/R18 selam o comportamento divergente. A ordem do item 3 está correta: OCIOSA e PARADA são calculadas antes do despacho. `bin/rc_sem_colher.py:550–576,965–989` · `bin/tests/test_rc_sem_colher.sh:1044–1056`

6. **Há derivações paralelas.** `_abaixo_da_janela` repete a regra de posição que `no_topo_disco` já calcula, usando os mesmos classificadores do Stop. Para ocupação, PARADA e relance consultam o wrapper vivo, mas OCIOSA repete os demais critérios e pode listar uma cabeça com wrapper vivo sem lease. O predicado generalizado continua em `_prova_censo`, no hook, sem a extração para módulo comum pedida em 7b. O juiz de RC continua sendo um só. O timer e `ESPERA_UNICA` chamam o mesmo arquivo em modo despacho. O disco escreve sua própria linha, e as linhas `OBRA PARADA` usam o gravador do RELATO. `bin/rc_sem_colher.py:485–519,726–743,774–782,886–887,945–960,997–1001` · `bin/disco_estado.py:413–453` · `bin/hook_stop_fila1.py:813–857` · `bin/systemd/rc-sem-colher.service:5` · `bin/disjuntor.py:2149–2151`

7. **`passo` ainda tem dois significados.** Em `PROXIMO.md` é a ação declarada. No stdout de `OBRA PARADA`, `passo=` carrega o estado do BACKLOG. O topo já usa `proximo=` para a ação declarada. `bin/rc_sem_colher.py:575–576,718–722,857–862,1017–1018`

8. **A correção de decode do item 5 ficou pendente.** A chamada com timeout do checador do RELATO segue com `text=True` sem `errors='replace'`. O `except` amplo já existia. O despacho novo usa `try/finally` para fechar a trava. `bin/hook_stop_fila1.py:1684–1692` · `bin/rc_sem_colher.py:823–844`

**FILA**

- Fechar o contrato do executor, alinhar papel e opção com o wrapper, definir o único `.rc` elegível por lançamento e retirar a baixa da reserva. `bin/rc_sem_colher.py:261–270,618–643,786–842` · `bin/codex_pergunta.sh:534–535,723–735`
- Corrigir o relógio do item 6, compartilhar o cálculo da janela e a prova de ocupação, acertar o campo `passo` e aplicar a correção de decode. `bin/rc_sem_colher.py:485–519,550–576,726–743,1017–1018` · `bin/hook_stop_fila1.py:1684–1692`
- Exigir a asserção esperada por mutante e cobrir o contrato real do wrapper no selo. Selo integral da c11, contagem da frota antes/depois, ativação do timer e chamada do `vercodex` vivo [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1152–1166,1552–1581`

## 30/11 14:18 · sessao 3d4a910a02e7 · RAMO2-HERANCA-VAO · construtor · origem=Code

Escrevi a cura da c17b e cinco testes na cópia. No Partido, dentro do vão de até seis horas, a cobertura publica o dia da geometria quando o juiz confirma o fechamento na véspera e as duas pontas do novo par. A cauda herda o dia anterior. [Motor](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2583) · [Testes](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:138) [nao verificado]

**RED-CERTO.** Com o motor da c15b, os dois REDs originais e os cinco novos falharam por asserção, `rc 1`. Com a cura, o módulo passou com 13 testes, `rc 0`. [REDs originais](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:98) · [REDs novos](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:140) [nao verificado]

| Item | Mutante executado em memória | Resultado |
|---|---|---|
| 1 | Restaurou `_prev_dj` incondicional no vão. | `rc 1`, duas falhas. Voltaram 240 min de HE indevida no dia comum e zero de HE100-feriado onde se esperavam 240 min. [Asserções](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:98) |
| 2 | Inseriu uma segunda cópia do período de cobertura no mesmo dia publicado. | `rc 1`, três falhas. A HE diária passou de 40 min de HE50 para 2 h de HE50 e 6h40 de HE100. No feriado, a HE100 passou de 4 h para 7 h. Na semana do dia geométrico, a HE50 passou de 4 h para 8 h. [Ponto da mutação](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2723) · [Três REDs](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:140) | [nao verificado]
| 3 | Removeu a chamada do cálculo noturno no lançamento semanal. | `rc 1`. A parcela caiu para zero. Um único assert fixa **20 min de HE50 noturna no período de 14/06, 15h–22h20, e ⅓ h no mês**, com o comentário pedido. [Assert](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:160) |
| 4 | Acrescentou 1 h de reflexo de DSR ao lançamento semanal. | `rc 1`. A comparação integral da apuração detectou a diferença. O teste também compara todos os subtotais do espelho de 14/06 e todos os insumos do calculador entre as duas réguas. [Teste](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:167) | [nao verificado]

**O limite de campos do item 4 ficou pendente.** Contra a c15b, o lançamento semanal preenche também `minutos_extra` e o alerta em 14/06. A publicação em 08/06 muda a data da cobertura nos mapas do calculador. Com 08/06 previsto, a sonda também reproduziu uma falta a menos, `horas_falta` de 7h20 para zero e uma semana de DSR recuperada. [Lançamento semanal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3407) · [Mapas](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/alimentacao.py:73) · [Faltas e DSR](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2822)

**Rodadas com dublês de Django e ORM.** Partido 33, 12x36 93, semanal 10, alimentação/`he_pontas` 17 e herança 3, todos `rc 0`. O runner Django retornou `rc 1` antes de carregar os testes por falta de `django.core`. [Partido](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:96) · [12x36](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor.py:186) · [Semanal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_regua_excedente.py:75) · [Alimentação](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:114) · [Herança](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:297) · [Runner](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/manage.py:11) [nao verificado]

Commit reservado ao fluxo da sessão. Suíte com ORM, incidência em produção, palavra do Ronald sobre a noturna e certificações do Code e do opus **[nao verificado]**. [Rito do construtor](/home/ronald/wt-codex-ramo2-heranca-vao-000938/CLAUDE.md:387) [nao verificado]

## 30/11 14:18 · sessao de4d9c74eed1 · RAZAO-DA-SOBRA · construtor · origem=Code

Implementei os três bloqueios da c12. Os cinco REDs deram **rc 1 na c11** e **rc 0 na c12**. Os seis mutantes executados em memória deram **rc 1**. [REDs da c12](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:143)

| Bloqueio | Cura e mutante |
|---|---|
| 1. Foto de sobras | `tem_foto_de_sobras` reconhece os campos da foto, inclusive quando declaram zero. Com batida e ata só de `precedencia`, o espelho lê a grade viva e o PDF recebe a mesma sobra como `Desconhecida`. O mutante troca o predicado por `bool(ata)` e volta a entregar `[]`. [Leitor](/home/ronald/wt-codex-razao-da-sobra-121013/app/escala/services/leitor_celula.py:186) · [RED](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:143) |
| 2. Identidade | O espelho vincula as sobras uma vez e publica a mesma lista para tela e PDF. O RED misto compara a lista da tela ao texto do cartão, na mesma ordem, e exige as duas ocorrências. O mutante que descarta PK ausente perde `21:15 · Batida repetida`. O mutante do cabeçalho que volta a comparar só `HH:MM` apaga a anomalia de 11/11. Dois mutantes adicionais retiram a sobra do critério de abertura do cartão, um na faixa e outro no template. [Vínculo](/home/ronald/wt-codex-razao-da-sobra-121013/app/escala/services/leitor_celula.py:222) · [PDF](/home/ronald/wt-codex-razao-da-sobra-121013/app/relatorios/pdf_espelho.py:675) · [RED misto](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:161) · [RED do cabeçalho](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:195) |
| 3. Falha do builder | `montar_dias` chama o builder em um único ponto, protegido pelo tratamento existente. O RED injeta falha persistente e exige uma chamada, aviso registrado e entrega da linha. O mutante repõe a chamada fora do `try` e deixa escapar `RuntimeError`. [Espelho](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/espelho.py:573) · [RED](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:212) |

**Testes.** A bateria sem banco passou com **15 testes, rc 0**. Os vizinhos puros de ponto, escala e relatórios passaram com **26 testes, rc 0**, usando substitutos mínimos de importação. A execução normal dos vizinhos Django e do teste ORM tocado parou no import de `django.test`, **rc 1**. PDF real, ORM e certificação Code/opus [nao verificado]. [Bateria sem banco](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:46) · [Vizinho de escala](/home/ronald/wt-codex-razao-da-sobra-121013/app/escala/tests/test_remap_regua.py:25) · [Vizinho do PDF](/home/ronald/wt-codex-razao-da-sobra-121013/app/relatorios/tests/test_pdf_nao_calcula.py:28) · [Teste ORM](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_leitores.py:11) [nao verificado]

**Arquivos tocados.** Além do leitor, espelho, PDF e arquivo de REDs citados acima, alterei o template, a montagem do teste C7, o selo do recorte histórico e a asserção ORM que exige a impressão da sobra cujo PK saiu da linha. [Template](/home/ronald/wt-codex-razao-da-sobra-121013/app/templates/ponto/espelho.html:165) · [C7](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:108) · [O81](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_o81_celula_da_competencia.py:45) · [Asserção ORM](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_razao_sobra_leitores.py:179) [nao verificado]

## 30/11 14:16 · sessao fc82003a0178 · PISTA3-NA-ESTEIRA · verificador · origem=Code

**BLOQUEIA 1** — O isolamento ainda pode descartar um cabeçalho contraditório do próprio job e entregar ao certificador só o trecho que passa. [bin/suite.sh:515](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:515)

1. **Brancos e leitores.** A correção da ver10 fecha em `_rp_recibos_pouso` para `sha=`, `rc=` e `oom=`. Coletor e certificador usam a mesma expressão `[[:space:]]` em dois pontos distintos. O `id=` do coletor ainda é selecionado antes disso pelo `$1` do `awk`, que não separa CR, VT e FF. O certificador conta essas quatro chaves com `[[:space:]]` e exige espaços literais nas provas de presença. [bin/suite.sh:363](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:363) [bin/suite.sh:515](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:515) [bin/pista_certifica.sh:59](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/pista_certifica.sh:59)

   O lançador remoto é o emissor indicado pelo contrato. Sua implementação em produção é [nao verificado]. Na cópia, `suite.sh` publica `espera.job` com `mv`, relê em `esp` e passa o arquivo ao certificador, que o copia antes de analisar. A própria `suite.sh` ainda lê o cabeçalho e `oom=` com espaços literais no ramo legado, inclusive no pouso com espera não zero. A estimativa também lê o recibo remoto com espaço literal depois do ID. [bin/pista_certifica.sh:13](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/pista_certifica.sh:13) [bin/pista_certifica.sh:26](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/pista_certifica.sh:26) [bin/suite.sh:451](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:451) [bin/suite.sh:539](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:539) [bin/suite.sh:574](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:574) [bin/suite.sh:598](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:598)

2. **Caminhos do 71.** Conferi em memória: primeira leitura com cabeçalho normal e `rc=0`, sem `imagem=`. Segunda leitura com o recibo completo, seguida de `id=<mesmo job><CR>sha=<mesmo SHA> rc=1`, com SSH retornando 0. Com CR, VT ou FF, o `awk` usa a linha extra para fechar o bloco, mas não a conta como outro cabeçalho do pedido. A faixa selecionada contém só o recibo verde. A comparação retorna 0 e, se o log satisfizer as outras provas, o certificador pode retornar 0. [bin/suite.sh:515](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:515) [bin/suite.sh:550](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:550) [bin/pista_certifica.sh:61](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/pista_certifica.sh:61)

   Com um job, chaves únicas e valores estáveis, completar o recibo não dispara o comparador novo. Há 71 pela guarda de transporte se a primeira leitura retornar 0 com só o cabeçalho e a segunda retornar 255 com o recibo completo e válido. Nesse caso os bytes diferem do guardado e o pouso encerra antes do juiz. Outro caminho sem 71 é `oom=1 oom=0` aparecer pela primeira vez na segunda leitura: o comparador libera e o juiz recusa a duplicata, levando à VM. [bin/suite.sh:379](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:379) [bin/suite.sh:532](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:532) [bin/suite.sh:598](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:598) [bin/pista_certifica.sh:71](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/pista_certifica.sh:71)

3. **Juiz, campos e RED.** O comparador julga estabilidade entre leituras. O certificador decide o verde. `recibo_rc` guarda o status SSH que trouxe os bytes e `recibo_efetivo` governa o reaproveitamento. Os três REDs CR/VT/FF mordem a troca declarada: a comparação atual dá 71 e a antiga deixa o `rc=` repetido chegar ao juiz, cuja recusa leva à VM. `caso_verde_outro_job` também morde: com `sed -n 'p'`, a recusa continua possível pelo mesmo diagnóstico, mas o `cmp` acusa os bytes extras entregues ao juiz. Execução integral dos selos e do RED contra o objeto Git c12b [nao verificado]. [bin/suite.sh:391](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:391) [bin/suite.sh:536](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:536) [bin/tests/test_suite_pouso_na_pista.sh:395](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/tests/test_suite_pouso_na_pista.sh:395) [bin/tests/test_suite_pouso_na_pista.sh:618](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/tests/test_suite_pouso_na_pista.sh:618) [bin/tests/test_suite_pouso_na_pista.sh:868](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/tests/test_suite_pouso_na_pista.sh:868) [bin/tests/test_suite_pouso_na_pista.sh:913](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/tests/test_suite_pouso_na_pista.sh:913)

4. **Limite.** O delta usa a interface existente do certificador. A brecha demonstrada está no isolamento anterior à chamada e pode ser corrigida em `suite.sh`, dentro do limite da lista fechada. [bin/codex_pergunta.sh:280](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/codex_pergunta.sh:280) [bin/suite.sh:515](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:515) [bin/suite.sh:598](/home/ronald/codex_ws/2d6fb9165c21509b5ec5d3f6cc80a0544d2959e6/bin/suite.sh:598)

## 30/11 14:14 · sessao 87568d72fbf6 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

1. **A causa dos três casos em produção fica [nao verificado].** O código inclui `turno_aberto/saida_pendente` no julgamento de premissa morta. O catálogo aceita qualquer subcategoria de `turno_aberto`, e o consumidor chama `retratar_premissa_morta_colab`. O juiz procura **o turno daquele chamado** no núcleo, pela entrada declarada ou pelo dia. A ordem entre `Batida.criado_em` e `ChamadoColaborador.criado_em` não entra nessa decisão. `app/chamados/catalogo/premissa.py:43-49,106-134` · `app/chamados/reconciliador.py:96-115,140-159,287-302,1513-1523,1601-1626`

   - **Passivo ou dry.** As horas informadas são das marcações. O dado não traz os dois `criado_em`, então o nascimento antes do pouso e a chegada das saídas depois dos chamados ficam [nao verificado]. Na agenda da cópia, `reconciliar_chamados --alarme` roda a cada 15 minutos e só mede. Às 03:05 poderia rodar `processar_alertas_turno`, que escreve, mas em 30/11 seu recompute cobre **28/11 a 01/12** e sua leitura de turnos tem corte de 36 horas, fora dos três dias. `lavrar_perguntas_stale --apply` também cabe nesse horário e grava o veredito da pergunta. O `processar_cartorio --apply` está agendado às 06:27. Qual comando rodou às 03:05 e seu resultado ficam [nao verificado]. `app/ponto/models.py:25-27,78-82` · `app/chamados/models.py:79` · `app/config/crons.py:362,390-395,616` · `app/chamados/management/commands/reconciliar_chamados.py:16-29,64-81` · `app/ponto/management/commands/processar_alertas_turno.py:46-90` · `app/chamados/management/commands/lavrar_perguntas_stale.py:50-60,79-92`
   - **Onde o caso pode ficar preso.** `criar()` e `abrir()` emitem no nascimento de chamado de turno com célula. `recompute_turnos()` emite se a chave antes aberta `(data_turno, entrada_id)` deixa de estar aberta e existe célula no dia. No `post_save` da batida, a ordem é recompute, cartório, reconciliação. O pareador pode ler a ata anterior nessa primeira etapa, e o consumidor relê o núcleo sem reconstruí-lo. Assim, uma batida gravada pode coexistir com um turno ainda aberto no núcleo. Mesmo com a premissa morta, a retratação passa pelas guardas de retenção, competência entregue, furo e pergunta viva. Pareamento, estado do núcleo, fila e eventual recusa dos três casos ficam [nao verificado]. `app/chamados/models.py:1037-1046,1153-1166,691-712,783-837` · `app/ponto/nucleo.py:40-67,86-93` · `app/ponto/signals.py:19-36,136-140,211-223` · `app/ponto/turnos.py:1948-1952` · `app/chamados/reconciliador.py:558-599,1513-1543`

2. **A m2 preserva a regra de fechamento.** O delta fotografa as versões físicas das células e batidas antes de ler o relógio, confere essas versões sob trava e adia o lote diante de testemunha posterior ou concorrente, sem gastar tentativa. O processamento continua chamando o mesmo `retratar_premissa_morta_colab`, depois da célula. O delta atua sobre eventos pendentes e deixa a reconstrução do turno nas portas existentes. A ocorrência dessa corrida nos três casos fica [nao verificado]. As referências da m2 são às linhas de destino do anexo. `os6_m2_delta.diff`, `app/chamados/reconciliador.py:1490,1570,1593,1626` · `app/ponto/nucleo.py:40-67`

3. **Portas existentes, na ordem.** O vínculo das batidas `143572`, `145269` e `147158` com a borda final dos turnos de 01, 03 e 05/11, respectivamente, fica [nao verificado].

   - **Dry, por dia.** Para o colab 719, use `ponto.turnos.turnos_do_colab(colab, dia, dia)` e confira se a entrada do chamado pareia com o **PK exato** em `turno.saida`. Faça também a prévia da célula com `ponto.services.cartorio.julgar_celula(colab, dia, apply_=False, forcar=True)`. A geometria usa o papel da batida dado pela ata. Se a ata estiver defasada, a porta existente é relavrar a célula e repetir a leitura do par. Se o pareador continuar escolhendo outra borda, a correção de origem para esses IDs fica [nao verificado]. `app/ponto/turnos.py:1192-1205,1850-1871,1948-1952,2005-2009` · `app/ponto/services/cartorio.py:2078-2115`
   - **Apply, com o par confirmado.** Chame `ponto.nucleo.recompute_turnos(colab, dia, dia)` para materializar a saída e `ponto.services.cartorio.julgar_celula(colab, dia, apply_=True, forcar=True)` para relavrar a célula. O cartório pode carimbar a pergunta que a célula absolveu, reconciliar o chamado e rejulgar a célula após o fechamento. Se ainda houver resíduo sem evento pendente, a porta pontual é `ponto.portas.celula.emitir_evento_celula(cel)` dentro de `transaction.atomic()`, seguida de `python manage.py tenant_command consumir_eventos_celula --schema=juliani`. O consumidor trata primeiro a pergunta absolvida pela célula e depois a premissa do chamado. `app/ponto/nucleo.py:40-67` · `app/ponto/services/cartorio.py:1019-1049,1905-1932,2078-2115` · `app/ponto/portas/celula.py:981-1002` · `app/chamados/management/commands/consumir_eventos_celula.py:17-37` · `app/chamados/reconciliador.py:1513-1523`
   - **Porta manual para um chamado residual.** Com o núcleo atualizado, `python manage.py tenant_command reconciliar_fantasmas --schema=juliani --colab 719 --inicio AAAA-MM-DD --fim AAAA-MM-DD` é o dry. Use o mesmo dia nos dois limites e repita com `--apply` se o chamado esperado sair como `FANTASMA`. O comando também considera turno aberto da véspera. Para agir pelo PK exato, a unidade é `chamados.reconciliador.retratar_com_motivo(ch)`, depois de confirmar a premissa morta com `_veredito_premissa(ch)`. A transição grava `resolvido`. O estado literal `superado` é de duplicata legada e a porta `superar()` foi removida. A pergunta pode receber `celula_absolveu` pela célula ou `completude_turno` pelo fechamento com saída materializada, conforme a testemunha e as guardas do C6. `app/ponto/management/commands/reconciliar_fantasmas.py:144-162,179-197,245-294` · `app/chamados/reconciliador.py:248-302,558-620,695-707` · `app/chamados/catalogo/motor.py:111` · `app/chamados/models.py:860-864` · `app/chamados/services/disputa_emissao.py:2044-2048,2093-2126` · `app/chamados/juizes.py:1952-1960`

4. **Sonda para o `django shell`.** Usa o módulo e a subcategoria do emissor, `VIVOS` para chamados e `pergunta_viva` para perguntas. Conta pelo mês do dia do chamado, usando a saída que o pareador atribuiu à entrada. Sem entrada declarada, exige um único turno com entrada naquele dia. Para perguntas, usa o destino e, na ausência dele, o chamado da disputa. Sintaxe conferida. Contagens em banco [nao verificado]. `app/ponto/management/commands/processar_alertas_turno.py:324-353` · `app/chamados/models.py:50-79,3866-3873` · `app/colaboradores/models.py:321` · `app/chamados/catalogo/motor.py:24` · `app/chamados/juizes.py:89-130,914-955,2354-2358` · `app/chamados/reconciliador.py:140-159` · `app/chamados/services/fio.py:97-117` · `app/ponto/models.py:82` · `app/ponto/turnos.py:2941-2968,3100-3129` · `bin/gate_cobranca.sh:20-25`

   ```python
   from collections import Counter, defaultdict
   from datetime import timedelta

   from django.db import connection, transaction
   from django.db.models import Q
   from django.utils import timezone
   from django_tenants.utils import schema_context

   from chamados.catalogo.motor import VIVOS
   from chamados.juizes import chave_do_turno, dia_do_fato, pergunta_viva
   from chamados.models import ChamadoColaborador, PerguntaDisputa
   from chamados.services.fio import chamado_que_lista
   from ponto.turnos import CargaDaJanela

   empresas = (2, 3, 4)
   chamados_por_mes = Counter()
   perguntas_por_mes = Counter()
   por_dia = defaultdict(list)
   qualificados = {}

   with schema_context("juliani"), transaction.atomic():
       with connection.cursor() as cursor:
           cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
       agora = timezone.now()

       chamados = ChamadoColaborador.objects.filter(
           colaborador__empresa_id__in=empresas,
           modulo_origem="turno_aberto",
           subcategoria="saida_pendente",
           status_local__in=VIVOS,
       ).select_related("colaborador", "celula").order_by("pk")

       for chamado in chamados.iterator(chunk_size=1000):
           dia = dia_do_fato(chamado, fortes=True)
           if dia is not None:
               por_dia[dia].append(chamado)

       for dia, grupo in sorted(por_dia.items()):
           colabs = {c.colaborador_id: c.colaborador for c in grupo}
           # CargaDaJanela carrega as batidas por batidas_apuraveis.
           carga = CargaDaJanela(colabs.values(), dia - timedelta(days=1), dia)
           for chamado in grupo:
               chave = chave_do_turno(chamado)
               turnos = [
                   t for t in carga.turnos(chamado.colaborador)
                   if t.entrada is not None
               ]
               if chave is None:
                   pares = [t for t in turnos if t.data_turno == dia]
               else:
                   pares = [
                       t for t in turnos
                       if str(t.entrada.timestamp)[:19].replace("T", " ") == chave
                   ]
               if len(pares) != 1:
                   continue

               saida = pares[0].saida
               if saida is None or saida.criado_em <= chamado.criado_em:
                   continue
               grupo_mes = (chamado.colaborador.empresa_id, dia.strftime("%Y-%m"))
               qualificados[chamado.pk] = grupo_mes
               chamados_por_mes[grupo_mes] += 1

       ids = tuple(qualificados)
       perguntas = PerguntaDisputa.objects.filter(
           Q(chamado_destino_id__in=ids)
           | Q(chamado_destino__isnull=True, disputa__chamado_id__in=ids)
       ).select_related(
           "disputa__colaborador__empresa", "celula", "chamado_destino"
       ).prefetch_related("decisoes").order_by("pk")

       for pergunta in perguntas.iterator(chunk_size=500):
           if pergunta_viva(pergunta, agora=agora):
               perguntas_por_mes[qualificados[chamado_que_lista(pergunta)]] += 1

   meses = sorted({dia.strftime("%Y-%m") for dia in por_dia})
   print("empresa mes chamados_vivos perguntas_vivas")
   for mes in meses:
       for empresa in empresas:
           chave = (empresa, mes)
           print(empresa, mes, chamados_por_mes[chave], perguntas_por_mes[chave])
   ```

## 30/11 14:13 · sessao dce0c4e8042f · - · - · origem=Ronald (tmux)

Para os três dias, a porta de materialização é `ponto.nucleo.recompute_turnos(colab, dia, dia)`. Primeiro conferir em dry com `ponto.turnos.turnos_do_colab(colab, dia, dia)` se a saída retornada para a entrada do chamado é exatamente a batida fornecida. O recompute materializa a saída escolhida pelo pareador e emite evento se a entrada antes aberta deixou de estar aberta e há célula. A associação dos três IDs a esse resultado está [nao verificado]. `app/ponto/turnos.py:1850-1871,1920-1928,2005-2010`, `app/ponto/nucleo.py:40-67,86-93`.

Depois, usar `ponto.services.cartorio.julgar_celula(colab, dia, apply_=False, forcar=True)` no dry e repetir com `apply_=True` na aplicação. A lavra grava ata e `tem_saida` e, quando a pergunta é absolvida, o cartório pode aplicar E2, reconciliar o chamado e reexecutar o julgamento. Se a célula ainda acusa, uma pergunta sem carimbo pode seguir viva mesmo com saída presente, pois C6 verifica o carimbo antes de aplicar a regra da lâmpada do marco. `app/ponto/services/cartorio.py:1019-1049,1905-1932,2078-2115`, `app/chamados/juizes.py:1524-1536,1547-1584`.

Se restar chamado de premissa morta, `python manage.py tenant_command reconciliar_fantasmas --schema=juliani --colab 719 --inicio 2026-11-01 --fim 2026-11-05` é dry e `--apply` usa S128. O comando inclui toda a faixa e considera aberto também turno da véspera. Para os três PKs exatos, o equivalente de escrita é `chamados.reconciliador.retratar_com_motivo(ch)`, após confirmar a premissa com `_veredito_premissa(ch)` e a decisão do gate com `ch.reconciliaria()` fora de transação `READ ONLY`, pois o gate trava quando há atomic. O estado escrito é `resolvido` e a antiga porta `superar()` foi removida. `app/ponto/management/commands/reconciliar_fantasmas.py:144-162,195-197,245-294`, `app/chamados/reconciliador.py:97-100,258-290,558-620`, `app/chamados/models.py:661-681,761-778,860-864`.

E2 usa a via `celula_absolveu` e alcança perguntas em disputa fechada. S128 usa `completude_turno` quando há saída materializada para motivo compatível, com seleção de disputa aberta e guardas de vitalidade. O roteiro administrativo mencionado em `app/docs/PROMPTS.md:3190` tem semântica diferente, pois `Resolver dia` pode criar marcas e registra `admin_decidiu` nas perguntas que fecha. `app/chamados/reconciliador.py:651-653,695-707,740-794`, `app/chamados/services/disputa_emissao.py:2044-2048,2093-2126`, `app/chamados/juizes.py:1952-1960`, `app/ponto/services/veredito_celula.py:190-203,298-335,351-357`.

## 30/11 14:13 · sessao b2c35598fee8 · - · - · origem=Ronald (tmux)

A sonda deve identificar a dupla `categoria='turno_aberto'` e `subcategoria='saida_pendente'`, aplicar `status_local__in=VIVOS` e agrupar por `colaborador.empresa_id` e pelo mês do dia do turno. O emissor grava também `modulo_origem='turno_aberto'`, `data_turno` e `entrada_timestamp`. A dupla categoria/subcategoria inclui eventual acervo com módulo divergente. `app/ponto/management/commands/processar_alertas_turno.py:324-353`, `app/chamados/models.py:50-79`, `app/chamados/catalogo/motor.py:19-31`, `app/colaboradores/models.py:321`.

Para cada chamado, obtenha `dia_do_fato(ch, fortes=True)` e `chave_do_turno(ch)`. Use `turnos_do_colab(ch.colaborador, dia, dia)` e identifique, pela entrada normalizada, o turno que o chamado nomeia. Para legado sem a chave, aceite somente turno com entrada inequívoca no dia ou reporte identidade indeterminada. Conte somente quando `t.saida` estiver em `batidas_apuraveis(ch.colaborador).filter(pk=t.saida.pk, criado_em__gt=ch.criado_em)`. A geometria trata a meia-noite, as pausas e o papel vindo da ata. `app/chamados/juizes.py:89-130`, `app/chamados/juizes.py:2354-2358`, `app/chamados/reconciliador.py:131-158`, `app/ponto/turnos.py:1192-1205`, `app/ponto/turnos.py:1834-1852`, `app/ponto/turnos.py:1948-1952`, `app/ponto/turnos.py:2005-2009`, `app/ponto/turnos.py:2941-2968`, `app/ponto/models.py:82`.

Para perguntas, selecione `Q(chamado_destino_id__in=ids) | Q(chamado_destino__isnull=True, disputa__chamado_id__in=ids)` e conte cada pergunta com `pergunta_viva(p, agora=agora)` na mesma empresa/mês do chamado apontado por `chamado_que_lista(p)`. O contexto recomendado é `with schema_context('juliani'), transaction.atomic():`, com `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY` antes das consultas ORM. Resultados da sonda [nao verificado]. `app/chamados/models.py:1914-1920`, `app/chamados/models.py:2717-2738`, `app/chamados/models.py:3866-3873`, `app/chamados/services/fio.py:97-117`, `app/chamados/juizes.py:914-955`, `app/tenants/cron.py:7-25`.

## 30/11 14:13 · sessao 64c2392662c4 · - · - · origem=Ronald (tmux)

O motivo histórico dos três registros permanece [nao verificado]. O dado não fixa `ChamadoColaborador.criado_em`, `Batida.criado_em`, a atribuição da saída pelo pareador, o estado do núcleo, a fila, a recusa da porta ou o comando executado às 03:05. O pouso em 05/11 20:2x consta de `app/docs/BACKLOG.md:2156`. A cronologia da gravação não é dedutível da data do turno (`app/ponto/management/commands/processar_alertas_turno.py:324-352`).

- `reconciliar_chamados --alarme` é vigia */15, sem escrita ou opção `--apply`. `processar_alertas_turno` roda */5 e escreve, mas em 30/11 seu recompute recorta [28/11, 01/12] e sua leitura usa o limite de 36h. Se este foi o comando das 03:05, os três dias ficaram fora. O cartório canônico está agendado às 06:27 com `--apply`. Uma chamada manual do cartório sem essa opção seria dry, e o apply comum pode pular por impressão estável. `app/config/crons.py:362,392-395,616`, `app/chamados/management/commands/reconciliar_chamados.py:16-29,38-42`, `app/ponto/management/commands/processar_alertas_turno.py:46-90`, `app/ponto/management/commands/processar_cartorio.py:25-41`, `app/ponto/services/cartorio.py:1432-1449`.
- A regra viva cobre o módulo `turno_aberto` com qualquer subcategoria e usa o turno pela entrada declarada ou pelo dia, incluindo o veto posicional. A ordem entre `criado_em` do chamado e da batida não faz parte do veredito. O `post_save` chama recompute, cartório e reconciliação. `recompute_turnos` só emite se sumir a chave aberta `(data_turno, entrada_id)` e houver célula, e `criar()` exige módulo de turno com célula. O emissor usual deste subtipo usa `abrir()`, que já produz o evento por sua própria porta. `app/chamados/catalogo/premissa.py:43-49,106-132`, `app/chamados/reconciliador.py:96-115,140-159,257-290,1513-1523,1601-1626`, `app/ponto/signals.py:19-36,136-140,211-223`, `app/ponto/nucleo.py:40-66,86-93`, `app/chamados/models.py:1040-1046,1153-1166`, `app/ponto/management/commands/processar_alertas_turno.py:324-354`.
- Há caminhos compatíveis com o dado sem prova do ocorrido: bulk/raw ou falha best-effort do recompute, ausência de mudança no pareamento, evento que recebe baixa após decisão de premissa viva ou recusa sem exceção, e retenções de pergunta/justificativa, competência entregue ou decisão do fechamento. `app/ponto/signals.py:1-5,19-36,211-223`, `app/ponto/turnos.py:1326-1385,1421-1457`, `app/chamados/reconciliador.py:558-599,1548-1557,1612-1621`, `app/chamados/models.py:683-716,783-837`.
- O estado literal `superado` é legado. A unidade S128 usa `resolvido` e pode carimbar a pergunta pela via `completude_turno` conforme a testemunha. Um dry verifica o pareamento por `turnos_do_colab` e a célula por `julgar_celula(..., apply_=False, forcar=True)`. Se o pareamento dá os PKs esperados, aplicar `recompute_turnos`, relavrar a célula e drenar o consumidor. Para uma célula sem evento, a porta direcionada é `emitir_evento_celula(cel)` sob `atomic`; `--semear` percorre um universo amplo. Se a ata está defasada, a relavratura pode precisar vir antes do recompute, pois o pareador lê o papel da marca pela ata. Havendo geometria ainda incompatível, as três horas não selecionam a correção. `app/chamados/models.py:860-864`, `app/chamados/reconciliador.py:602-626,1427-1447`, `app/chamados/services/disputa_emissao.py:2093-2125`, `app/chamados/juizes.py:1944-1960`, `app/ponto/turnos.py:1850-1871,1948-1952`, `app/ponto/nucleo.py:40-66`, `app/ponto/services/cartorio.py:2078-2115`, `app/ponto/portas/celula.py:981-1002`, `app/chamados/management/commands/consumir_eventos_celula.py:17-37`.
- O Registro de OS7 para estes três dias escolhe RESOLVER DIA pelo admin. A implementação tem outra semântica de encerramento, pode flipar ou plantar faltantes, recomputa e fecha o fio via admin. O efeito da operação em produção e a atribuição dos PKs literais seguem [nao verificado]. `app/docs/PROMPTS.md:3190`, `app/ponto/services/veredito_celula.py:273-335,351-364`.

## 30/11 14:12 · sessao 0878244577f5 · E4C-F5-82-FALTA · construtor · origem=Code

**E4C-F5-82-FALTA c7 aplicada na cópia sobre `0c765d3de`.** Compilei os Python alterados, conferi o diff e rodei 38 verificações estáticas em memória. As sondas abaixo executaram trechos da cópia com dublês, sem banco. A suíte Django, os REDs e os mutantes de integração ficam com o Code e o opus verificador [nao verificado]. [Catraca do turno](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:548) · [Catraca do relógio](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_selo_teste_sem_relogio.py:66)

### Arquivos tocados e REDs

1. **Reabertura administrativa.** A ação e o formulário conferem com `43d0f921c`. O POST volta a eleger a fechada na hora e aceita o payload anterior. Removi os dois testes que exigiam recarga e restaurei os payloads dos POSTs existentes. A proteção do questionário segue na sua própria rota. [Ação](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/acoes_disputa.py:264) · [Formulário](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/templates/chamados/partials/modal_fio.html:428) · [POST sem aberta](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:37) · [Questionário](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/views.py:1418)
   - **RED do POST.** Reintroduzir a exigência de ID e contador fez a sonda pedir recarga com o payload anterior. A c7 reabriu a disputa. [Teste R1](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:143) [nao verificado]
   - **RED da trava.** O teste agrupa as aquisições pela transação da porta e exige que a pergunta chegue ao irmão vivo. Repor o `atomic` externo e a pré-trava da c6, mantendo o payload anterior, fez a sonda pedir a trava do chamado antes da D2 fechada. Na c7, a migração pediu D2 antes dos dois chamados. [Teste de ordem](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:197) · [Trava da migração](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:2519) [nao verificado]

2. **API.** As abertas do próprio colaborador são eleitas por `-aberta_em, -pk`, pelo mesmo seletor direto do fio. A consulta do app volta a preencher os destinos por PK crescente, com queda para o pai quando o destino está fora de `VIVOS`. [API](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/views.py:1014) · [Seletor do fio](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:136)
   - **REDs e mutantes.** O dicionário de `main` elegeu a aberta mais antiga na sonda. A eleição por destino da c6 devolveu o ID da disputa da pergunta validada, ausente do cartão. Apagar o `setdefault` deixou o cartão sem ID, e retirar o teste de `VIVOS` deixou a pergunta no destino resolvido. Retirar `-pk` também fez o empate da sonda eleger a menor PK. [Duas abertas](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/tests/test_chamados_v2_destino.py:77) · [Validada fora do cartão](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/tests/test_chamados_v2_destino.py:91) · [Queda para o pai](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/tests/test_chamados_v2_destino.py:62) · [R3](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:316) [nao verificado]

3. **Explicação.** A carga de batidas voltou ao explicador, dentro do `try` de cada cartão. As externas seguem ordenadas por `(data_evento, pk)`, e o R4 voltou ao comparativo de custo de `main`. [Proteção do cartão](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:443) · [Carga avulsa](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/explicador.py:172)
   - **REDs e mutantes.** Restaurar a carga externa antes do `try` propagou `ValueError` pela data legada inválida. Na c7, a sonda preservou a explicação sadia. Retirar a ordenação externa quebrou a sequência do A8. Deixar de entregar as perguntas externas já carregadas ao explicador aumentou as recargas por disputa no dublê do R4. [Isolamento](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:348) · [A8](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:331) · [R4](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:379)

### Fora do recorte

- **Único FAIL da c6.** `test_MORDE_gatilho_ausente` falhou na checagem do subprocesso, antes de avaliar o mutante. O Node registrou `Chromium encerrou (0)` e devolveu código 1. O teste, o executor Chromium e `base.html` conferem com `43d0f921c`. A causa da saída do Chromium fica [nao verificado]. [FAIL no log](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/c6/inteira/suite.log:7846) · [Traceback](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/c6/inteira/suite.log:7895) · [Asserção do subprocesso](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574)
- **A3/A4 e custo.** A triagem reservou a decisão sobre o universo do cartão e do POST para outra volta. A janela de `data_hora` distante e o custo da testemunha de perguntas validadas já vêm de `main` e ficaram fora da lista fechada. [Projeção do cartão](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:374) · [Janela de batidas](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/explicador.py:172) · [Testemunha de batida](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/juizes.py:805)

## 30/11 14:11 · sessao 7a47c37332f0 · PISTA3-NA-ESTEIRA · construtor · origem=Code

**Cura entregue em dois arquivos.** Em `bin/suite.sh`, o coletor usa `[[:space:]]`, a mesma classe de brancos do certificador. Quando a releitura contradiz um campo já coletado, a rota retorna `ERRO-INFRA PISTA`, rc 71, antes de buscar o log, chamar o juiz ou entrar na VM. [bin/suite.sh:373](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:373) · [bin/suite.sh:530](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:530) · [bin/pista_certifica.sh:61](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/pista_certifica.sh:61)

**RED-CERTO.** Em `bin/tests/test_suite_pouso_na_pista.sh`, acrescentei um caso para cada branco, CR, VT e FF. Na base c12b, os três chegaram ao juiz e à VM com rc 7. Com a cura, os três deram rc 71 após exatamente duas leituras, sem log, juiz ou VM. O mutante restaura `IFS` de espaço/tab e normaliza apenas a quebra de linha. Os três voltaram a falhar pelo mesmo rc 7 da base. [bin/tests/test_suite_pouso_na_pista.sh:395](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:395) · [bin/tests/test_suite_pouso_na_pista.sh:731](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:731) · [bin/tests/test_suite_pouso_na_pista.sh:868](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:868)

**Vizinho de pouso.** A única falha do selo na base foi `recibo_sem_isolamento/caso_verde_outro_job`. A asserção antiga perdeu poder porque a c12b usa o mesmo diagnóstico para job divergente e chaves repetidas. O caso agora compara os bytes entregues ao juiz com o bloco isolado. O mutante que troca o filtro por `sed -n 'p'` falha nessa comparação. As demais linhas `RED` do anexo são falhas esperadas dos mutantes, inclusive os rc 71 de `ok_antes_do_juiz`, `oom_antes_do_juiz` e `job_antes_do_juiz`. [bin/pista_certifica.sh:67](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/pista_certifica.sh:67) · [bin/tests/test_suite_pouso_na_pista.sh:627](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:627) · [bin/tests/test_suite_pouso_na_pista.sh:721](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:721) · [bin/tests/test_suite_pouso_na_pista.sh:920](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:920) · [bin/tests/test_suite_pouso_na_pista.sh:948](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:948) [nao verificado]

| Selo | Resultado local |
|---|---|
| `test_suite_pouso_na_pista.sh` | **rc 0**. [bin/tests/test_suite_pouso_na_pista.sh:976](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:976) |
| `test_suite_rota_pista.sh` | **rc 125 da guarda de execução**. Interrompi no preparo, antes da criação de `.gitignore` e do `git commit` da fixture. Resultado do selo [nao verificado]. [bin/tests/test_suite_rota_pista.sh:142](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:142) | [nao verificado]
| `test_pista_certifica.sh` | **rc 0**. [bin/tests/test_pista_certifica.sh:163](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_pista_certifica.sh:163) |

## 30/11 14:11 · sessao a17aa4eaf47c · - · - · origem=Ronald (tmux)

A guarda cobre a corrida original para versões externas de `CelulaDia` e `Batida` antes do lote. A classe permanece aberta no cron de stale e nos callbacks pós-commit. `app/chamados/reconciliador.py:1493–1547,1573–1609`, `app/chamados/management/commands/lavrar_perguntas_stale.py:57–89`.

- **Cron e avulso.** `lavrar` lê T0 antes do juiz. Em T1 entra uma batida registrada no horário anterior do slot. O juiz consulta o horário da marca sem teto em `criado_em`, e a lavra grava `sim` em T0. O leitor entre T0 e T1 exclui a batida dos marcos históricos e pode aceitar esse `sim`. `app/chamados/veredito_lavrado.py:166–185,215–236,256–285`, `app/chamados/juizes.py:240–252,866–872`, `app/ponto/registro_batida.py:176–181`.
- **Outbox pós-commit.** P1 já carimbada e respondida tem o fio religado à célula cuja lâmpada concorda. Seu save agenda o beco. P2 na mesma disputa, já validada e ainda sem carimbo, fica fora da retratação síncrona. Com pai e destinos terminais, o beco chama S128. Entre o commit do lote e o novo atomic do beco pode entrar a batida do slot de P2. O ContextVar continua em T0, e S128 consulta a batida e grava `sim`/`julgado_em=T0`. `app/chamados/rejuncao.py:130–152`, `app/chamados/juizes.py:1511–1514,1531–1543`, `app/chamados/reconciliador.py:701–707,768–778,1594–1609`, `app/chamados/signals.py:232–243`, `app/chamados/services/becos.py:25–67,80–94`, `app/chamados/services/disputa_emissao.py:2023–2043,2075–2079,2133–2160`, `app/chamados/models.py:3576–3585`. Reprodução concorrente [nao verificado].
- **Travas.** Consumidor toma Colaborador → células → batidas e só depois executa as portas usuais. Flip toma Colaborador → Batida. Edição de célula pode pedir Colaborador após travar a célula. A célula concorrente pulada produz diferença no conjunto e aborta o trabalho do lote. `registrar_batida` não toma dono antes do `INSERT`, então a FK pode esperar pela trava nova do consumidor. O caso de deadlock identificado é a primeira `DecisaoHE` para o mesmo par colaborador/dia: o admin insere e espera o dono na checagem da FK, e o consumidor que detém o dono tenta inserir a mesma chave única e espera o admin. `app/chamados/reconciliador.py:1530–1547,1594–1602,1661–1664`, `app/chamados/models.py:3023–3026,511–522`, `app/ponto/services/flip_batida.py:20–26`, `app/ponto/portas/celula.py:642–681`, `app/ponto/management/commands/gerar_celulas.py:252–265`, `app/chamados/services/contexto.py:101–104`, `app/ponto/registro_batida.py:170–180`, `app/ponto/views.py:535–553`, `app/ponto/portas/he.py:65–69,158–208,351–390`, `app/ponto/migrations/0069_decisao_he.py:26–42`. DDL e execução PostgreSQL [nao verificado].
- **Fila.** A rodada seguinte refaz foto e relógio no cron de um minuto. A saída exige conjunto estável e nenhum marco ou evento pendente posterior. Contenção repetida pode manter pendente indefinidamente, sem consumir as cinco tentativas. Retenção apaga apenas eventos baixados. Espera de dono e custo da foto podem exceder 45 s, pois o teto só é consultado após a página. `app/config/crons.py:394`, `app/chamados/reconciliador.py:1377–1381,1416–1438,1530–1547,1573–1591,1611–1625`.
- **Dinheiro e 09.** Fechar a última disputa pode disparar retomada pós-commit de regularização e criar batida. O caminho de adição usa a porta de recálculo de `FechamentoMensal`; correção e remoção gravam batida diretamente por `save/delete`. A guarda da 09 filtra empresas exportadas no gravado mensal. A lavra reativa da célula tem porta própria e pode gravar ata, veredito e carimbos de dia passado. `app/chamados/signals.py:124–148`, `app/chamados/services/regularizacao_ext.py:57–83,122–189,211–225`, `app/ponto/registro_batida.py:147–180,195–198`, `app/ponto/services/fechamento.py:37–43,640–658,971–997,1941–1985`, `app/ponto/services/cartorio.py:1984–1985,2172–2199`, `app/ponto/portas/celula.py:1127–1135,1226–1253`.
- **Verificação em memória.** 23 testes passaram. No módulo de cinco, retirar toda a guarda causou quatro falhas, e retirar só a comparação de versões causou uma falha na reescrita que preserva `criado_em`, ambas com zero erros. Os testes usam `atomic` simulado e `RawSQL` abstraído. `app/chamados/tests/e4_apoio.py:8–16`, `app/chamados/tests/test_os6_consumidor_horizonte_memoria.py:31–45,143–147,191–230`.

## 30/11 14:10 · sessao 56bb821ede21 · RAMO2-HERANCA-VAO · construtor · origem=Code

**PAREI no item 3.** A sonda reproduziu os 240 min de HE50 semanal, mas, quando o último período de 14/06 termina às 22h20, o lançamento também muda dois campos fora da lista do aval: `minutos_extra_50_noturna` de **0 para 20 min** e `horas_extra_50_noturna` de **0 para ⅓ h**. A própria `semanal_44` chama o cálculo dessa parcela. [Lançamento semanal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3400) · [Campo do período](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:1115) · [Total mensal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:338)

**Arquivos tocados:** nenhum. A cura foi executada em memória. `git status --short` e `git diff --name-only` retornaram vazio em `app` e `bin`.

### Campos medidos

- **Caso diurno do anexo.** A cobertura passou de 07/06 para 08/06. Em 14/06, `minutos_extra` e `minutos_extra_50` passaram de 0 para 240, surgiu o alerta semanal e `horas_extra_50` mensal passou de 0 para 4 h. No espelho de 14/06, `total_extras` e `total_extras_50` passaram de 0 para 4 h. `he_pontas_por_dia[14/06]` passou de `[]` para `[(15:00, 18:20, 240, 0)]`. [Dia da jornada](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2608) · [Lançamento](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3395) · [Total mensal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:324) · [Espelho](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/espelho.py:112) · [Pontas](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/alimentacao.py:101) [nao verificado]
- **Com 08/06 marcado como dia previsto.** Em outra sonda, a publicação do dia geométrico também limpou `datas_falta`, reduziu `dias_falta` de 1 para 0 e `horas_falta` de 7h20 para 0. `semanas_dsr_ok` passou de 4 para 5 e `semanas_dsr_perdido` de 1 para 0. [Faltas](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2816) · [DSR com direito](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2845) · [DSR perdido](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2870) [nao verificado]

### RED, mutante e rc

| Recorte em memória, com dublês de Django e ORM | Base | Sonda |
|---|---:|---:|
| [Partido](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:77) | `rc 1` · 37 testes, 2 falhas | `rc 0` · 37 testes | [nao verificado]
| [12x36](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor.py:186) | `rc 1` · 95 testes, 1 erro | `rc 1` · 95 testes, o mesmo [erro de importação de `TipoEscala`](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_12x36_art59a.py:73) | [nao verificado]
| [Semanal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_regua_excedente.py:75) e [tolerância](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_tolerancia_he.py:49) | `rc 0` · 10 testes | `rc 0` · 10 testes | [nao verificado]

1. **Partido.** O mutante restaurou a atribuição incondicional de `_prev_dj` no vão de até seis horas. O módulo focal voltou a `rc 1`, com as duas falhas de asserção em 8 testes: 240 min de HE onde se esperava 0 e 0 min de HE100-feriado onde se esperavam 240. [Mutação](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2610) · [Asserções](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:77) [nao verificado]
2. **Dupla contagem.** Os três novos REDs e seus mutantes, para HE diária, HE100/feriado e cobertura já computada no dia geométrico, ficaram pendentes pela parada do item 3. [nao verificado]

O runner Django retornou `rc 1` antes de carregar os testes, por falta de `django.core`. Suite com ORM, incidência em produção, DIFF de frota e certificações do Code e do opus **[nao verificado]**. [Entrada do runner](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/manage.py:11) [nao verificado]

## 30/11 14:09 · sessao d09de0093248 · TELA-DIZ-TIPO-DO-TOQUE · leitura · origem=Code

**Tipo16 fica com quatro entregas**: paridade da resposta de dedup, selo da V2 pela rota real, primeiro toque legado na volta do almoço e coerência de tipo no PDF. `app/ponto/services/triagem_batida.py:671` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:157` · `app/relatorios/pdf_espelho.py:67`

As referências `main:` usam o lado anterior do diff fornecido. Para arquivos ausentes do diff, uso a linha correspondente da cópia. A identidade do `main` atual e os efeitos em produção ficam [nao verificado].

| Item | D/P/L | arquivo:linha | O que fazer |
|---|---|---|---|
| **1. Dedup escolhe batidas diferentes** | **D** | `main:app/ponto/services/triagem_batida.py:666` · `main:app/api/views.py:531` · `main:app/api/views_core.py:517` · `app/ponto/services/triagem_batida.py:674` · `app/ponto/tests/test_dedup_retratada_c2.py:215` | A ordem e a janela são herdadas. A obra amplia a divergência pública ao dar ao legado a frase e o horário da candidata diferente, enquanto o teste de paridade só oferece uma candidata. Unificar a seleção antes de serializar, com a janela ancorada no instante efetivo. |
| **2. Três leituras do relógio na fila de flip** | **P** | `main:app/ponto/services/flip_auto.py:34` · `main:app/ponto/services/flip_auto.py:126` · `main:app/ponto/services/flip_auto.py:148` · `main:app/ponto/services/flip_auto.py:263` · `main:app/ponto/services/flip_auto.py:268` | Passar o `T` da rodada às duas fontes. Cobrir a inclusão na borda `T − 7 dias` mesmo quando o relógio avança durante a rodada. |
| **3. Ato futuro apaga a validação lida pelo C6** | **P** | `main:app/chamados/juizes.py:1504` · `main:app/chamados/models.py:4568` · `main:app/chamados/models.py:4579` · `main:app/chamados/models.py:4597` · `main:app/chamados/models.py:4673` | Aplicar o horizonte antes da redução. Resposta em `T−1s` e validação em `T` dão `pergunta_viva=False` em `T`, mesmo com devolução em `T+1s` na trilha. |
| **4. Fila e procedência leem carimbos com sentidos diferentes** | **P** nas duas pontas | `main:app/ponto/services/flip_auto.py:128` · `main:app/chamados/models.py:3734` · `main:app/ponto/services/procedencia_batida.py:72` · `main:app/ponto/services/procedencia_batida.py:87` · `app/ponto/services/espelho.py:774` · `app/relatorios/pdf_espelho.py:956` | Na fila, consultar a validação vigente pelo ato e aplicar o corte ao instante dela. Na procedência comum ao espelho e ao PDF, distinguir materialização de validação e atribuir data e autor ao ato correspondente. |
| **5. Casca da V2** | **D** no selo da obra. **P** na ligação da rota. | `main:app/templates/ponto/bater_ponto_v2.html:1` · `main:app/ponto/tests/test_camera_alternativa_previa.py:148` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254` · `app/core/context_processors.py:210` | A nova matriz herda um loader que força a casca. Fechar a prova pela rota real, com a V2 usando `base_tpl`. |
| **6. Batida de chão para em runtime** | **D** na volta do almoço pelo legado. **P** na selfie V2, na recusa por oposta e na baixa PWA. **L** nos 403 documentados. | **D** `app/templates/ponto/triagem/apto.html:88` · `app/ponto/views.py:339` · `app/ponto/services/triagem_batida.py:631`. **P** `main:app/templates/ponto/bater_ponto_v2.html:323` · `main:app/ponto/registro_batida.py:168` · `main:app/static/pwa.js:158`. **L** `app/docs/LEIS.md:78` · `app/docs/BACKLOG.md:2435` · `app/colaboradores/models.py:295` | O formulário agora envia `E` na volta do almoço e alcança a confirmação antes da porta. Corrigir esse percurso. A colisão ganha um retrato na resposta e continua recusando a gravação. `ferias` e `desligado` têm decisão pendente do DP. A ocorrência de valores fora do catálogo de situações fica [nao verificado]. |
| **7. PDF interpreta o tipo por conta própria** | **D** | `app/relatorios/pdf_espelho.py:67` · `app/relatorios/pdf_espelho.py:106` · `app/relatorios/pdf_espelho.py:884` · `app/ponto/services/resposta_batida.py:20` · `app/ponto/tests/test_glifo_saida.py:93` | O diff troca os códigos locais por constantes do modelo nesses pontos, mas o PDF passa a divergir do serializador que usa o catálogo e reconhece `X` como desconhecido. Usar o catálogo na legenda e dar ao tipo desconhecido uma representação distinta, com o horário preservado. `X` em produção [nao verificado]. |

### Lista fechada para o construtor tipo16

1. **Dedup.** Com `S` vivas às `18:00` (`id=1`) e `18:02` (`id=2`), enviar `S` às `18:03` ao POST legado e aos dois kernels. Os três devem devolver `id=2`, o timestamp dessa batida e “Saída já registrada às 18:02”, sem chamar a porta. Acrescentar o caso com candidata só depois do toque para cobrar a mesma borda nos três caminhos, preservando a janela de `±5 min` dos kernels como critério proposto. `app/ponto/services/triagem_batida.py:671` · `app/api/views.py:527` · `app/api/views_core.py:513` · `app/ponto/tests/test_dedup_retratada_c1.py:262`;
2. **V2 nas duas cascas.** Fazer GET autenticado em `/ponto/bater-v2/` e `/ponto/bater-v2/?app=1` com o loader normal. Conferir o template-base efetivamente renderizado e executar a matriz do leitor nas duas páginas. Restaurar o `extends 'base.html'` literal deve deixar vermelho o caso `?app=1`. `app/ponto/urls.py:12` · `app/ponto/views.py:379` · `app/templates/ponto/bater_ponto_v2.html:1` · `app/ponto/tests/test_camera_alternativa_previa.py:144` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254`
3. **Primeiro toque legado na volta do almoço.** Com `E 07:02`, `S 12:01` e relógio em `12:30`, submeter uma vez o formulário renderizado pelo GET. O primeiro POST deve gravar `E` às `12:30` com uma chamada à porta. O teste atual espera zero chamadas nesse POST. `app/ponto/tests/test_bater_legado_tipo_sugerido.py:84` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:149` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:165` · `app/ponto/services/triagem_batida.py:706`
4. **Tipo no PDF.** Gerar o espelho com uma marcação `X` e o catálogo de teste `E=Chegada`, `S=Partida`. Cobrar horário visível e representação distinta de `S` para `X`, legenda com `Chegada` e `Partida` e os dois sentidos válidos preservados. `app/relatorios/pdf_espelho.py:106` · `app/relatorios/pdf_espelho.py:164` · `app/ponto/tests/test_dedup_retratada_c2.py:370` · `app/ponto/tests/test_glifo_saida.py:93`

### Fila dos P

- **2 — O258 / CHAMADO-X-JUIZ-EM-RALELO** é a referência provável para o relógio da rodada de `flip_automatico`. `app/docs/BACKLOG.md:1633` · `app/ponto/services/flip_auto.py:248`
- **3 — `E4D-CONTRATO-ATO-FUTURO`**, com o C6 como consumidor, é o dono provável do corte temporal da leitura. `app/docs/BACKLOG.md:2270` · `app/chamados/juizes.py:1504`
- **4a — `E4D-PROJECAO-UM-ESCRITOR`** é o dono provável da leitura de validação pelo ato na fonte de recusas do flip. `app/docs/BACKLOG.md:831` · `app/ponto/services/flip_auto.py:128`
- **4b — `O7 / ORIGEM-DA-BATIDA`** é o dono provável da frase compartilhada por espelho e PDF. `app/docs/BACKLOG.md:1403` · `app/ponto/services/procedencia_batida.py:54`
- **5 — `TELA-DIZ-O-QUE-O-SERVIDOR-DISSE`** é a referência provável para a ligação herdada da rota. A correção é pré-requisito do selo real listado no item 5. `app/docs/BACKLOG.md:2452` · `app/core/context_processors.py:194`
- **6 — `TRIAGEM-OFFLINE-SEM-CAMERA`** para a selfie impeditiva da V2. **`BO-0611-05-RESTO-DA-CLASSE`** para a recusa por oposta em 60/300 s. **`PWA-SYNC-NAO-DIZ-STATUS`** para a baixa do `ignorada_intervalo`. `app/docs/BACKLOG.md:2515` · `app/docs/BACKLOG.md:2514` · `app/docs/BACKLOG.md:2453`

## 30/11 14:05 · sessao 22cc5152f175 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 7

1. **Dedup ainda escolhe batidas diferentes.** Com duas saídas vivas às 18:00 e 18:02 e um toque `S` às 18:03, o POST legado devolveu `id=1`, “Saída já registrada às 18:00”. Os dois kernels devolveram `id=2`, “Saída já registrada às 18:02”. Reproduzido em memória. O legado pega a primeira da ordem crescente e os kernels invertem a ordem. A janela também diverge: o legado termina no instante do POST, os kernels incluem até cinco minutos depois do instante efetivo. O serializador é comum, mas recebe fatos diferentes. `app/ponto/turnos.py:2969` · `app/ponto/services/triagem_batida.py:670` · `app/api/views.py:527` · `app/api/views_core.py:513`

2. **A fila de flip usa três leituras do relógio.** A rodada captura `T` e chama as duas fontes sem repassá-lo. Em memória, um par cuja segunda batida cai exatamente em `T − 7 dias` entrou com a fonte em `T` e sumiu com a fonte em `T + 1 µs`. A fonte de recusas também calcula o próprio corte. `app/ponto/services/flip_auto.py:31` · `app/ponto/services/flip_auto.py:116` · `app/ponto/services/flip_auto.py:144` · `app/ponto/services/flip_auto.py:263`

3. **C6 deixa um ato futuro apagar a validação do instante consultado.** Com resposta em `T−1s`, validação em `T` e devolução em `T+1s`, reproduzi `pergunta_viva=True` ao julgar em `T`. Entregando ao mesmo redutor apenas os atos até `T`, o resultado foi `False`. A leitura reduz a sequência inteira antes de o C6 aplicar o corte. `app/chamados/juizes.py:1502` · `app/chamados/models.py:4667` · `app/chamados/models.py:4568` · `app/chamados/models.py:4592`

4. **A fila e a legenda continuam lendo carimbos com sentidos diferentes.** Uma pergunta com `via_resolucao=paridade_recusada`, motivo que aponta a batida vizinha e validação vigente na trilha fica fora da fila se `validada_em` estiver vazio. A fila filtra a coluna, embora exista a face SQL da leitura do ato. No outro sentido, reproduzi uma marcação manual cuja pergunta só tinha `materializada_em`: a procedência imprimiu “Resposta validada”. A mesma frase chega ao espelho e ao PDF. `app/ponto/services/flip_auto.py:128` · `app/chamados/models.py:3734` · `app/ponto/services/procedencia_batida.py:70` · `app/ponto/services/procedencia_batida.py:86` · `app/ponto/services/espelho.py:774` · `app/templates/core/_origem_batida.html:14` · `app/relatorios/pdf_espelho.py:956`

5. **A rota V2 continua presa a `base.html`.** Em `/ponto/bater-v2/?app=1`, o processador oferece `base_tpl=base_app.html`, mas o template estende `base.html` literalmente. O teste faz a segunda casca aparecer substituindo `base.html` no loader. Ele exercita o JS com os dois markups, mas deixa passar a ligação incorreta da rota real. `app/ponto/urls.py:12` · `app/core/utils.py:67` · `app/core/context_processors.py:194` · `app/ponto/views.py:379` · `app/templates/ponto/bater_ponto_v2.html:1` · `app/ponto/tests/test_camera_alternativa_previa.py:144`

6. **Batida de chão ainda para em runtime.** Na volta do almoço do próprio teste (`E` 07:02, `S` 12:01, toque 12:30), o botão legado agora sugere `E`, mas o primeiro POST renderiza confirmação e nem chama a porta. A hora da batida só é capturada no ramo alcançado pelo segundo POST. Na V2, sem selfie o JS retorna antes do envio. Nos três caminhos, uma oposta na janela de 60/300 s, fora da exceção de marco próprio, pode impedir a gravação. Se o toque estava na fila PWA, o `200 ignorada_intervalo` já basta para baixar o item. Os dois kernels também devolvem 403 para `desligado`, `ferias` e demais situações fora de `ativo`/`afastado`, dívida expressa na L-030. `CLAUDE.md:147` · `app/docs/LEIS.md:78` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:84` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:157` · `app/ponto/views.py:339` · `app/ponto/services/triagem_batida.py:631` · `app/templates/ponto/bater_ponto_v2.html:338` · `app/templates/ponto/bater_ponto_v2.html:365` · `app/ponto/registro_batida.py:21` · `app/ponto/registro_batida.py:114` · `app/ponto/registro_batida.py:174` · `app/static/pwa.js:158` · `app/api/views.py:401` · `app/api/views_core.py:387`

7. **O PDF ainda interpreta o tipo por conta própria.** Passei `X` ao desenhador em memória: saiu o mesmo triângulo de `S`, que a legenda chama de “saida”. Para esse mesmo tipo gravado, o serializador informa “tipo fora do catálogo”. A legenda do PDF também conserva os textos locais `entrada`/`saida` quando o catálogo usado pela tela e pelos kernels muda para `Chegada`/`Partida`. O teste do glifo cobre apenas `E` e `S`. Ocorrência de `X` em produção [nao verificado]. `app/relatorios/pdf_espelho.py:61` · `app/relatorios/pdf_espelho.py:106` · `app/relatorios/pdf_espelho.py:884` · `app/ponto/services/resposta_batida.py:7` · `app/ponto/services/resposta_batida.py:20` · `app/ponto/tests/test_dedup_retratada_c2.py:370` · `app/ponto/tests/test_glifo_saida.py:93`

### Os cinco bloqueios do tipo14

| Achado | Resultado no tipo15 |
|---|---|
| 1. Segundo escritor e reconsulta do legado | **Curado na classe da serialização.** Dedup, reúso e colisão usam os mesmos serializadores no POST legado, no kernel UI e no core. A colisão usa o retrato devolvido pela porta e sobrevive à retratação posterior. A paridade da **seleção** do dedup só passou no caso com uma candidata, como mostra o bloqueio 1. `app/ponto/services/triagem_batida.py:671` · `app/ponto/services/triagem_batida.py:719` · `app/api/views.py:529` · `app/api/views.py:660` · `app/api/views_core.py:515` · `app/api/views_core.py:651` · `app/ponto/tests/test_dedup_retratada_c2.py:215` · `app/ponto/tests/test_dedup_retratada_c2.py:315` |
| 2. RED sem mordida | **Curado na classe testada do leitor V2.** Em V8 com DOM simulado, o JS atual passou 8/8. O mutante que sempre usa o aviso padrão passou 6/8: falhou nos dois casos de mensagem rica. A matriz do repositório aplica esses mesmos casos às duas cascas. A ligação da rota é o bloqueio 5. `app/templates/ponto/bater_ponto_v2.html:182` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254` |
| 3. Relógio da fila de flip | **Não curado.** `app/ponto/services/flip_auto.py:34` · `app/ponto/services/flip_auto.py:126` · `app/ponto/services/flip_auto.py:268` |
| 4. Horizonte do C6 | **Não curado.** `app/chamados/juizes.py:1504` · `app/chamados/models.py:4579` |
| 5. Validação pela coluna e legenda ambígua | **Não curado.** `app/ponto/services/flip_auto.py:128` · `app/ponto/services/procedencia_batida.py:72` · `app/ponto/services/procedencia_batida.py:86` |

### Quem escreve e quem lê

| Resposta | Escritor | Leitor |
|---|---|---|
| `ok` | Os kernels UI e core escrevem o envelope com `tipo=batida.tipo` e a hora local do fato. `mensagem_batida_registrada` escreve a frase. `app/api/views.py:781` · `app/api/views_core.py:775` · `app/ponto/services/resposta_batida.py:16` | O JS V2 escolhe pelo `status`, exige `E`/`S`, confere o formato do timestamp e usa o tipo devolvido para a cor. Exibe `mensagem` via `textContent`. `app/templates/ponto/bater_ponto_v2.html:160` · `app/templates/ponto/bater_ponto_v2.html:169` |
| `ja_registrada` | `resposta_batida_existente` escreve os três campos a partir da batida encontrada. `resposta_se_reutilizada` delega ao mesmo escritor. `app/ponto/services/resposta_batida.py:49` · `app/ponto/services/resposta_batida.py:61` | O JS V2 usa `status` e `mensagem`. Campo ausente, vazio ou não textual cai no aviso padrão. `app/templates/ponto/bater_ponto_v2.html:182` |
| `ignorada_intervalo` | A porta escolhe a oposta e devolve seus dados. `resposta_se_colidiu` escreve o JSON com `id` e `tipo` **da oposta**. `sucesso=True` acompanha tanto essa recusa quanto o `ok`, de modo que o booleano sozinho não prova gravação. `app/ponto/registro_batida.py:116` · `app/ponto/registro_batida.py:168` · `app/ponto/services/resposta_batida.py:28` · `app/api/views.py:781` | O JS V2 usa `status` e `mensagem`, com aviso padrão. A fila offline só exige HTTP 2xx e JSON legível para remover o item pelo `b.id` local. `app/templates/ponto/bater_ponto_v2.html:182` · `app/static/pwa.js:153` |
| Sucesso HTML do legado | A triagem escreve `sucesso`, `tipo_batida`, `rotulo_batida` e `hora_registro`. A view renderiza esse contexto e repassa diretamente o JSON nos ramos de dedup, reúso e colisão. `app/ponto/services/triagem_batida.py:719` · `app/ponto/services/triagem_batida.py:755` · `app/ponto/views.py:369` | O JS legado faz `.submit()` e o template mostra os campos do contexto. No V2, o JS faz `fetch` para a API. Ambas as bases fornecem `pwa.js` e o toast de `_dialogo.html`. A matriz de resposta reside no template V2. `app/templates/ponto/triagem/apto.html:4` · `app/templates/ponto/triagem/apto.html:228` · `app/templates/ponto/bater_ponto_v2.html:375` · `app/templates/base.html:20` · `app/templates/base.html:388` · `app/templates/base_app.html:20` · `app/templates/base_app.html:145` |

**Juiz e porta de gravação.** O juiz registrado de próximo tipo é `proximo_tipo_de`. A triagem, o dashboard e os dois kernels ao vivo o consultam. O POST legado grava o tipo recebido do formulário, que renderiza a sugestão. Os três caminhos chamam `registrar_batida`. Rodei o censo de escrita da cópia: sete sítios atribuíveis à família batida, todos na porta declarada. O `except Exception` de `veredito_celula` já constava no trecho anterior do diff fornecido. A alteração ali lê `conflito['motivo']` e mantém o `raise ValueError` existente. `app/core/juizes.py:217` · `app/ponto/services/triagem_batida.py:193` · `app/core/views.py:255` · `app/api/views.py:556` · `app/api/views_core.py:542` · `app/templates/ponto/triagem/apto.html:88` · `app/ponto/services/triagem_batida.py:706` · `app/api/views.py:645` · `app/api/views_core.py:636` · `app/core/censo_escritas.py:720` · `app/core/portas.py:103` · `app/ponto/services/veredito_celula.py:325`

**Dinheiro, célula e competência exportada.** A obra toca o caminho de escrita da célula ao adaptar a recusa de `registrar_batida` dentro de `veredito_celula`. O diff fornecido altera o transporte do motivo de F6. Para ajustes institucionais, F6 continua consultando o mensal `aprovado`/`exportado`. A batida de chão passa por fora de F6 e, quando criada, dispara o recálculo da competência do fato pela porta existente. Exportação vigente é a pergunta de K6. A proteção adicional do recálculo genérico vale para as competências cadastradas em `GUARDA_COMPETENCIA`. Efeito em valores, células ou exportações reais [nao verificado]. `app/ponto/services/veredito_celula.py:328` · `app/ponto/services/veredito_celula.py:358` · `app/ponto/janelas.py:75` · `app/ponto/registro_batida.py:160` · `app/ponto/registro_batida.py:182` · `app/ponto/services/fechamento.py:1941` · `app/ponto/services/fechamento.py:971` · `app/ponto/services/fechamento.py:1688` · `app/folha/export.py:661` · `app/docs/LEIS.md:156`

### FILA

- **Verificação de pouso.** Em memória, C1–C4 passaram **47 testes** com ORM e transporte simulados. Restaurar isoladamente a resposta curta do legado ou a reconsulta na colisão produziu **duas falhas por mutante**, uma por kernel. Metadados reais do ORM, Chromium, suíte Django completa, APK e produção [nao verificado]. O hash foi tomado do enunciado. A identidade Git da cópia, sem `.git`, fica [nao verificado]. `app/ponto/tests/test_dedup_retratada_c2.py:59` · `app/ponto/tests/test_dedup_retratada_c2.py:215` · `app/ponto/tests/test_dedup_retratada_c2.py:315` · `app/ponto/tests/test_dedup_retratada_c3.py:52` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165`
- **Outras lacunas dos selos.** A checagem estrutural aceitou um retorno sintético `dict(mensagem=texto_local)` nos três caminhos. No JS V2, uma mensagem só de espaços ficou em branco e `2026-99-99T07:43:21+99:99` passou como timestamp de `ok` em memória. Emissão desses valores pelos caminhos normais [nao verificado]. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:240` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:294` · `app/templates/ponto/bater_ponto_v2.html:173` · `app/templates/ponto/bater_ponto_v2.html:186`
- **Outro leitor do conflito.** Na materialização do par, o código ainda reconsulta todas as opostas para distinguir choque entre irmãs de choque com batida alheia. Se a alheia for retratada entre a recusa e a reconsulta, a classificação pode mudar. `app/ponto/registro_batida.py:168` · `app/chamados/services/materializacao.py:1633`

## 30/11 14:03 · sessao b1c2d0455aed · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

**1. Releitura contraditória de pouso cai na VM.** Reproduzi em memória um job já aceito, com mesmo ID e SHA e SSH `0` nas duas leituras. A primeira traz só o cabeçalho com `rc=0`. A segunda traz `rc=0 <CR>rc=1` no cabeçalho e completa o corpo com `imagem=… oom=0`. O coletor enxerga o mesmo `rc=0` nas duas leituras e publica a segunda. Com log válido, o certificador conta dois `rc=`, devolve `1` e a rota segue para a trava da VM. Trocando apenas `<CR>` por `<TAB>`, a coleta retorna `ERRO-INFRA PISTA`, rc `71`, antes de buscar o log. VT e FF reproduzem o caminho do CR. `bin/suite.sh:372`, `bin/suite.sh:526`, `bin/suite.sh:549`, `bin/suite.sh:597`, `bin/suite.sh:646`, `bin/pista_certifica.sh:61`, `bin/pista_certifica.sh:69`

A seção 3 permite repetir o pouso na VM após recusa do certificador. Neste cenário, a divergência já existe **entre duas leituras** e deveria parar na coleta, como exige o selo para mudança ou perda de campo. O `255` com bytes contraditórios continua dando `71` pela comparação bruta. Também reproduzi a sequência inversa: se o `rc=1` após CR some na segunda leitura, o bloco final certifica. `CLAUDE.md:101`, `CLAUDE.md:102`, `bin/suite.sh:365`, `bin/suite.sh:531`, `bin/tests/test_suite_pouso_na_pista.sh:380`

**Certificador.** O item 1 da ver9 está fechado na classe de tokens delimitados por `[[:space:]]` no bloco entregue ao juiz. `id=`, `sha=`, `rc=` e `oom=` contam uma vez cada, mesmo se a repetição tiver valor idêntico. A presença literal continua exigida. Todo ` rc=` ou ` oom=` contado pela c11 também conta agora, e as presenças obrigatórias garantem pelo menos uma ocorrência na c11. Assim, nenhum recibo recusado pela c11 passa por causa deste delta. `bin/pista_certifica.sh:59`, `bin/pista_certifica.sh:64`, `bin/pista_certifica.sh:67`, `bin/pista_certifica.sh:69`, `bin/pista_certifica.sh:71`

Com um `rc=0` válido, `RC=1`, `xrc=1` e `causa=rc=1` passam como tokens de outras chaves. Um segundo `rc=1=outro` conta como `rc=` e derruba a certificação. Um `rc=0=rc=1` sozinho falha na presença literal de `rc=0`. Reproduzi esses casos no recorte. `bin/pista_certifica.sh:64`, `bin/pista_certifica.sh:69`

**Selo e delta.** O `so_espaco` morde: o original deu `1` e o mutante deu `0` com linha `CERTIFICA` no caso do tab. Sem a âncora `# GRAMATICA`, o `sed` devolve bytes idênticos e a guarda `cmp` marca `FAIL=1`. Os blobs anterior e posterior dos dois arquivos conferem com o delta fornecido. Zero `except`, zero `|| true` e nenhum teto alterado pelo delta. `bin/tests/test_pista_certifica.sh:55`, `bin/tests/test_pista_certifica.sh:131`, `bin/tests/test_pista_certifica.sh:149`, `bin/tests/test_pista_certifica.sh:162`, `bin/pista_certifica.sh:54`, `bin/suite.sh:438`, `bin/suite.sh:509`

**Leitores.**

- `bin/suite.sh` isola e compara as releituras, lê o bloco publicado e entrega o arquivo bruto ao juiz. O ramo histórico tem leitura própria de cabeçalho, `rc` e OOM. A quebra observada é a classificação da releitura descrita acima. `bin/suite.sh:514`, `bin/suite.sh:545`, `bin/suite.sh:552`, `bin/suite.sh:573`, `bin/suite.sh:597`
- `test_suite_pouso_na_pista.sh` compara os bytes com `cmp` e delega ao juiz real. As asserções de OOM e identidade usam trechos preservados dos diagnósticos. `bin/tests/test_suite_pouso_na_pista.sh:51`, `bin/tests/test_suite_pouso_na_pista.sh:60`, `bin/tests/test_suite_pouso_na_pista.sh:309`, `bin/tests/test_suite_pouso_na_pista.sh:605`
- `test_suite_rota_pista.sh` usa `oom=0 oom=1` no recorte `--only appA`. A guarda histórica continua dando `71` sem VM, como o selo exige. A inteira `pouso_ok` usa um único `oom=0` e chama o juiz real. `bin/tests/test_suite_rota_pista.sh:35`, `bin/tests/test_suite_rota_pista.sh:80`, `bin/tests/test_suite_rota_pista.sh:82`, `bin/tests/test_suite_rota_pista.sh:276`, `bin/tests/test_suite_rota_pista.sh:295`, `bin/tests/test_suite_rota_pista.sh:334`, `bin/suite.sh:578`

**FILA.** Os dois casos herdados seguem reproduzíveis no recorte: log com `FAILED` pode certificar com as demais provas satisfeitas, e recibo com `oom=0` sem `imagem=` pode chegar ao juiz ao fim das três tentativas. O ponteiro da cópia é `ORDEM-VIVA-2911-1700`. `bin/pista_certifica.sh:100`, `bin/pista_certifica.sh:106`, `bin/suite.sh:549`, `bin/suite.sh:559`, `app/docs/BACKLOG.md:8`

Emissão desses recibos pelo lançador real, primeira inteira desta volta com duração e carimbo, estado da main, vínculo Git do snapshot ao commit e execução integral dos selos [nao verificado]. [nao verificado]

## 30/11 14:01 · sessao 508af6c75a94 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei **C, uma guarda por colaborador na entrada do consumidor**. Antes de ler `agora`, o consumidor registra as versões de células e batidas dos colaboradores com eventos pendentes. Antes de executar qualquer etapa, compara essas versões sob trava e confere os carimbos e o outbox. Se houve mudança, se uma linha está em escrita concorrente ou se há testemunha posterior, o lote fica pendente sem baixa nem tentativa. A exclusão local por dia da m1 saiu, e o corte `criado_em <= agora` da fila continua em vigor. `chamados/reconciliador.py:1493–1547,1573–1618` `chamados/rejuncao.py:126–152`

**Por que C.** A2 baseada no outbox perde batidas sem evento. Acrescentar só um filtro por `Batida.criado_em` ainda perde uma inversão de tipo que conserva esse carimbo. A comparação de versões cobre os dois casos. B protege a data da lavra, mas permite que a religação e a retratação já tenham agido sobre a testemunha posterior. A guarda antecede essas etapas e preserva o relógio e os juízes existentes. `ponto/services/flip_batida.py:41–55` `chamados/reconciliador.py:1521–1547,1594–1602,1629–1665` `chamados/veredito_lavrado.py:256–285`

**Existe batida posterior sem evento correspondente.** `registrar_batida` grava a marca. O núcleo só pede emissão quando fecha um turno aberto e encontra a célula do dia. O cartório só emite pelo save quando os campos gravados incluem `veredito` ou `ata`. O `INSERT` de `EventoCelula` é de `emitir_evento_celula`. Ocorrência em produção [nao verificado]. `ponto/registro_batida.py:170–181` `ponto/nucleo.py:57–66,86–93` `ponto/portas/celula.py:978–1002`

**RED, GREEN e mutantes**

| Execução | Saída |
|---|---|
| RED em `8ffc493f4` | `Ran 3 tests` · `FAILED (failures=3)` · `rc 1`. Nos três casos, o reaponte foi para o credor 6 e a leitura às 10:00:30 aceitou `sim` lavrado às 10:00 com a versão da batida gravada às 10:01. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:65–72,218–226` |
| GREEN | `test_os6_*`: `Ran 23 tests` · `OK`. `test_os6_consumidor_horizonte_memoria`: `Ran 5 tests` · `OK`. Os dois testes da m1 passaram. Ajustei o segundo para exigir que o evento elegível do colaborador adiado receba baixa só no ato seguinte. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:59–72,229–249` |
| Mutante em memória | Trocar a chamada da guarda por `adiar = False` reproduziu as três falhas, `rc 1`. Suprimir só a comparação de versões reproduziu a falha da batida reescrita com `criado_em` preservado, `rc 1`. `chamados/reconciliador.py:1537–1547,1600–1602` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:71–72,218–226` |

**Quem mais lê os campos.** O vigia de hora, a ponta pequena e a métrica do evento mais velho leem `EventoCelula.criado_em`. A fila e o contador de mortos leem `processado_em` e `tentativas`. Os marcos de célula e batida alimentam a invalidação da lavra na tarefa do dia e no raio-X. A foto genérica guarda os campos das células, eventos e perguntas. `ponto/services/vigia_de_hora.py:107–123` `ponto/services/ponta_pequena.py:110–118` `chamados/reconciliador.py:1416–1438` `chamados/veredito_lavrado.py:151–212` `chamados/services/tarefa_do_dia.py:485–495` `chamados/services/raiox.py:31–48` `chamados/services/foto_e4b.py:247–252,269–273`

A transação agora mantém as travas durante o trabalho do lote. Os ensaios foram em memória. SQL efetivo, concorrência e custo dessas travas em PostgreSQL [nao verificado]. A certificação fica com o Code e o opus verificador. `chamados/reconciliador.py:1521–1547,1597–1602` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:192–217` `CLAUDE.md:388–389`

## 30/11 13:59 · sessao 0571aab5ce8c · RAZAO-DA-SOBRA · verificador · origem=Code

BLOQUEIA 3

1. **Fonte da razão, c10(a) — cura só o caso do dia com `ata={}`.** Nesse caso, tela e PDF passam a ler `orfas_grade` e a mostrar `Desconhecida`. Se a célula tem batida e a ata contém **só `precedencia`**, `montar_dias` trata o dicionário como foto de sobras, pula a grade viva e entrega `[]` aos dois. Essa forma de ata pode sair do julgamento unitário de hoje: sem marco vencido, o cartório pula a lavra, mas o chamador ainda carimba `precedencia`. A presença de algum conteúdo em `ata` está respondendo também se existe uma foto de sobras. `app/ponto/services/espelho.py:709` · `app/escala/services/leitor_celula.py:190` · `app/relatorios/pdf_espelho.py:556` · `app/ponto/services/cartorio.py:1440` · `app/ponto/services/cartorio.py:2181` · `app/ponto/portas/celula.py:1249`

2. **Identidade em ata mista, c10(f) — cura só os casos com PK visível e as ambiguidades legadas que chegam à porta.** Exemplo: a foto contém o PK 31 às `21:15` e uma sobra legada às `21:16`. Se o PK 31 sai da linha e só o PK 32 é candidato às `21:16`, a tela mostra as duas ocorrências; o PDF vincula a legada e perde a do PK 31. O mapa aceita o PK ausente e a lista sem vínculo recebe apenas legadas. O teste ORM anterior já retira PKs do universo, mas confere os asteriscos, deixando a perda da ocorrência lavrada sem asserção. Outro leitor do mesmo campo ainda perde a identidade pelo minuto: uma sobra às `21:15` de 10/11 suprime no cabeçalho do PDF a anomalia `Entrada sem saída em 11/11 21:15`. `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/escala/services/leitor_celula.py:234` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:684` · `app/relatorios/pdf_espelho.py:846` · `app/ponto/adaptador_motor.py:39` · `app/ponto/tests/test_razao_sobra_leitores.py:164`

3. **Nova chamada fora do tratamento de erro.** Numa janela com trecho histórico, se o builder falha na primeira chamada, o `except` existente registra a falha e segue com grade vazia. Ao encontrar uma linha com batida e ata vazia, a c11 chama o mesmo builder de novo, fora do `try`. O cache guarda retornos bem-sucedidos. Se a falha persistir, ela sobe pela tela e pelo PDF. O RED injeta um builder que sempre retorna uma grade. O delta anexo acrescenta zero cláusulas `except`. `app/ponto/services/espelho.py:501` · `app/ponto/services/espelho.py:548` · `app/ponto/services/espelho.py:586` · `app/ponto/services/espelho.py:711` · `app/ponto/views.py:162` · `app/relatorios/pdf_espelho.py:536` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:53`

### Demais bloqueios da c10 e checklist

- **CxR sem medida, c10(f) — cura a classe da abstenção na fonte e na leitura da foto c10.** `None` vira `DESCONHECIDA`, `False` mantém `PERIODO_ADICIONAL` e `True` mantém `PERIODO_FORA_ESCALA_CADASTRO`. A foto antiga com `PERIODO_ADICIONAL` e medida `None` é corrigida numa cópia em memória. Restaurar a decisão booleana derruba a asserção de `None`; retirar a correção da foto derruba a asserção de tela/PDF. A atualização da foto após mudança da cobertura CxR continua em fila. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:127`
- **Selo do coletor, c10(e) — cura o caso cobrado, com mordida comportamental.** Mantendo a chamada à porta e trocando o mapa efetivo por `HH:MM → DESCONHECIDA`, os PKs 31 e 32 do mesmo minuto são marcados e o aberto cai de 1 para 0. O RED exige `[31]`, um aberto, o instante do PK 32 e a data certa, com e sem ata. A catraca AST só veda chaves cruas. Retirar a impressão de `sobras_sem_batida` deixa o RED verde por inspeção, pois ele só confere o retorno do coletor. Na competência com mensal, a chamada real de `folha_manda` ainda pode sobrescrever `turnos_abertos` e preservar a lista filtrada de datas; o RED usa `Mock` nessa chamada. Execução dos mutantes e da suíte [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:101` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:142` · `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:860` · `app/relatorios/cartao_pela_celula.py:112` · `app/relatorios/cartao_pela_celula.py:352`
- **Segundo juiz e derivação paralela.** O caminho novo delega a grade ao builder existente. `sobras_por_batida` vincula uma sobra já declarada a uma batida exibida. Os juízes registrados continuam respondendo pelo turno, pelo marco previsto e pelo turno vivo. Para a razão, o PDF perdeu seu seletor paralelo. O supra ainda tem um ramo que lê `dia` quando recebe `ata=None` e, numa ata só legada, narra apenas as horas. Tela e PDF usam o mesmo rótulo para o código recebido, mas ainda derivam os abertos por caminhos diferentes. A folha lê a grade lavrada para causa e o mensal para as rubricas do TXT. `app/core/juizes.py:215` · `app/ponto/services/espelho.py:437` · `app/ponto/services/espelho.py:505` · `app/escala/services/leitor_celula.py:216` · `app/ponto/supra_juiz.py:527` · `app/relatorios/pdf_espelho.py:556` · `app/folha/causas.py:39` · `app/folha/export.py:836`
- **Segundo escritor e relógio.** As novas atribuições do leitor e do coletor são em memória. A foto continua passando por `lavrar_veredito` e `carimbar`. O novo caminho da grade recebe `agora` da borda. O relógio ambiente continua alcançável nos caminhos preexistentes de `folha_manda` chamado pelo espelho e do cartório unitário. `app/escala/services/leitor_celula.py:195` · `app/relatorios/pdf_espelho.py:556` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/ponto/services/espelho.py:505` · `app/ponto/services/espelho.py:1337` · `app/relatorios/cartao_pela_celula.py:419` · `app/ponto/services/cartorio.py:2140` · `app/ponto/services/cartorio.py:2161`

### Quem escreve e quem lê

| Campo ou valor | Escritores e leitores |
|---|---|
| **`ata.orfas`, `ata.n_orfas`, `ata.razoes_orfas`** | A grade produz as sobras finais e `ata_do_dia` monta a foto, usando o leitor alterado também na **escrita** de `razoes_orfas`. A porta atribui e persiste. `carimbar_precedencia` copia a ata e escreve sua própria chave. Leem a projeção o espelho, a grade da célula, o supra, o placar e o helper do cartão. Causa de folha, materialização e cluster também têm leituras de `orfas`. `app/escala/utils.py:2160` · `app/escala/utils.py:2193` · `app/ponto/services/cartorio.py:768` · `app/ponto/services/cartorio.py:798` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/ponto/portas/celula.py:1249` · `app/ponto/services/espelho.py:709` · `app/escala/services/leitor_celula.py:470` · `app/ponto/supra_juiz.py:527` · `app/ponto/services/cartorio.py:810` · `app/relatorios/cartao_pela_celula.py:294` · `app/folha/causas.py:43` · `app/chamados/services/materializacao.py:464` · `app/ponto/services/cluster_espurio.py:29` |
| **`batida_id`, `instante`, `data`, `tipo`, `hora`, `razao`, `escala_nao_descreve`** | `razao_da_sobra` escreve os sete campos. A porta lê PK para vínculo, hora ou instante para apresentação e `escala_nao_descreve` para compatibilidade. O placar lê razão, PK, instante e hora. `data` e `tipo` da ocorrência viajam no dict; leitura direta desses dois campos pelos consumidores alterados [nao verificado]. A porta de registro grava `Batida.timestamp` e `Batida.tipo`; o espelho usa o mapa do juiz por PK e publica as batidas da linha. `app/escala/orfa_classe.py:129` · `app/escala/services/leitor_celula.py:180` · `app/escala/services/leitor_celula.py:195` · `app/escala/services/leitor_celula.py:221` · `app/ponto/services/cartorio.py:811` · `app/ponto/registro_batida.py:170` · `app/ponto/services/espelho.py:466` · `app/ponto/services/espelho.py:591` · `app/ponto/services/espelho.py:787` |
| **`orfas_grade`, `sobras_sem_batida`, `Batida.orfa`, `Batida.razao_orfa`** | `montar_dias` publica `orfas_grade`; template e coletor leem. O coletor publica `sobras_sem_batida` e escreve os dois atributos em memória. O render lê a lista e os atributos para desenhar marcações, legenda e observações. Os instantes marcados alimentam a filtragem dos abertos; `folha_manda` lê as datas e o render lê as entradas. `app/ponto/services/espelho.py:871` · `app/templates/ponto/espelho.html:249` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:684` · `app/relatorios/pdf_espelho.py:846` · `app/relatorios/pdf_espelho.py:936` · `app/relatorios/pdf_espelho.py:987` · `app/relatorios/cartao_pela_celula.py:402` |
| **`DESCONHECIDA` e `Desconhecida`** | A fonte escreve o código para turno completo sem medida CxR. O leitor escreve o código na normalização da foto, na lacuna legada e na projeção visual sem ata. `rotulo_da_sobra` fornece o texto, inclusive para código fora do catálogo. Filtro Django, PDF e supra chamam o formatador. O placar lê o código e agrega também ocorrências com identidade incompleta em `sobras_sem_razao`. `app/escala/orfa_classe.py:54` · `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/escala/services/leitor_celula.py:204` · `app/escala/services/leitor_celula.py:210` · `app/core/templatetags/hasner_filters.py:22` · `app/relatorios/pdf_espelho.py:854` · `app/ponto/supra_juiz.py:538` · `app/ponto/services/cartorio.py:811` |
| **Medida CxR, versão, janela e Art. 62** | O cron grava o snapshot CxR; `cxr_lavrado` lê a última lavra e a grade consulta `cobertos` e `itens` pela competência. O cartório declara `REGRA_VERSOES`, `versao_para` lê e o cartório usa a versão na impressão e na guarda da ata. As bordas da tela e do PDF produzem `agora`; o espelho passa janela e instante à grade. A grade e o leitor de célula produzem as marcas de isenção, `_celulas_isencao` projeta as horas e o PDF mantém o fallback para créditos do Art. 62. `app/ponto/management/commands/lavrar_cxr_do_motor.py:27` · `app/ponto/services/cxr_na_lista.py:142` · `app/ponto/services/cxr_na_lista.py:165` · `app/escala/utils.py:1019` · `app/ponto/services/cartorio.py:161` · `app/ponto/services/cartorio.py:284` · `app/ponto/services/cartorio.py:1475` · `app/ponto/services/cartorio.py:1496` · `app/ponto/views.py:101` · `app/relatorios/pdf_espelho.py:1055` · `app/ponto/services/espelho.py:505` · `app/escala/utils.py:899` · `app/escala/services/leitor_celula.py:245` · `app/ponto/services/espelho.py:366` · `app/relatorios/pdf_espelho.py:542` |

### MÃO ÚNICA

**Sim pela classificação do delta.** Em dinheiro, os caminhos inspecionados levam as rubricas ao mensal, a causa à presença de `orfas` e a retenção à célula. **Em célula exportada, há alcance indireto:** uma relavra de competência exportada v5 ou posterior pode persistir a razão nova pela porta existente, pois a inclusão usa o horizonte da versão. **Na 09**, o ramo normal está abaixo da v5, a leitura usa o mensal gravado quando há exportação vigente e a porta de recálculo barra a escrita nesse caso. O TXT armazenado tem escritor próprio. O PDF histórico pode mudar marcações e dias em aberto. Igualdade de dinheiro, atas, mensal e hashes do TXT da 09 em produção [nao verificado]. `CLAUDE.md:255` · `app/folha/export.py:836` · `app/folha/causas.py:43` · `app/folha/export.py:1438` · `app/ponto/services/cartorio.py:161` · `app/ponto/services/cartorio.py:1496` · `app/ponto/services/cartorio.py:1962` · `app/ponto/services/fechamento.py:659` · `app/ponto/services/fechamento.py:976` · `app/folha/models.py:174` · `app/relatorios/pdf_espelho.py:565`

### FILA

- **Atualização da CxR e placar.** Ganhar cobertura muda o cálculo novo, mas a impressão pode continuar igual e a próxima rodada pular a lavra. No placar, uma abstenção legítima com PK e instante completos entra no mesmo contador que uma ocorrência sem identidade. `app/escala/utils.py:1019` · `app/ponto/services/cartorio.py:498` · `app/ponto/services/cartorio.py:1486` · `app/ponto/services/cartorio.py:811`
- **Caminhos históricos.** `forcar`, fato novo e `precedencia` continuam podendo alcançar a célula da 09. `nunca_bateu` ainda usa o default de `ata_do_dia`; sobra apurável chegando a esse ramo [nao verificado]. Na parcial noturna, a razão usa o deslocamento desde a meia-noite da linha e a apuração ainda lê a hora legada em `HH:MM`. Impacto em produção e o caso col306 com ORM [nao verificado]. `app/ponto/services/cartorio.py:1324` · `app/ponto/services/cartorio.py:1501` · `app/ponto/services/cartorio.py:2181` · `app/escala/orfa_classe.py:77` · `app/ponto/turnos.py:2745` · `app/ponto/tests/test_razao_sobra_lavra.py:194`
- **Verificação da entrega.** Os sete blobs finais da cópia conferem com os prefixos do delta fornecido. Histórico dos commits, execução dos REDs e do PDF real, espúria, borda da folha e tetos SQL [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:1` · `app/ponto/tests/test_razao_sobra_leitores.py:134` · `app/relatorios/tests/test_cartao_marca_espuria.py:70` · `app/folha/tests/test_borda_celula.py:11` · `app/ponto/tests/test_selo_chokepoint_escrita.py:491`

## 30/11 13:58 · sessao 49219b8ec2ab · INVENTARIO-PELA-REGRA · leitura · origem=Code

## (a) Roteiro e leitores

O R5 existente fixa **10/2026** e as empresas **2/3/4**. Ele tira a `foto2` depois da primeira rodada de cartório com `apply` e recálculo, repete a rodada e tira a `foto3`. O delta depende desses dois estados. A sonda abaixo mede **estoque gravado atual** e devolve `null` para nascidos, mortos e alterados. `bin/r5_idempotencia_frota.py:26–27,40–101,104–133` · `app/ponto/services/fechamento.py:528–550`

| Leitura | Fonte |
|---|---|
| Janela inclusiva de cada empresa | `janela_fechamento` delega a `corte_da_empresa` e `periodo_apuracao`. `app/ponto/janelas.py:10–21,36–57` |
| Célula e ata | `celulas_do_periodo` carrega a célula gravada. A ata é `CelulaDia.ata`. `app/escala/alimentacao.py:54–78` · `app/escala/models.py:1783–1791` |
| Chamado | Leitura de `ChamadoColaborador` por empresa, com a abrangência sem recorte de data do R5. O subtotal de vivos usa `VIVOS` do catálogo. `bin/r5_idempotencia_frota.py:59–62` · `app/chamados/models.py:50–72` · `app/chamados/catalogo/motor.py:19–32` |
| `DiaPago` | Leitura do modelo gravado por `mes` e `ano`, incluindo ajustes e todas as versões, como no recorte do R5. `bin/r5_idempotencia_frota.py:64–69` · `app/ponto/models.py:314–326` |
| Hash do `FechamentoMensal` | `_hash_dos_fechamentos` lê o gravado e devolve a impressão digital da empresa. O R5 histórico usa uma projeção por colaborador para o diff. `app/ponto/management/commands/lavrar_dias_pagos.py:54–78` · `bin/r5_idempotencia_frota.py:71–77` |
| Órfãs | `orfas_pela_lampada_sem_evento` já aplica o veredito e exclui perguntas de colaboradores com evento pendente vivo. A sonda recorta os PKs retornados por `data_evento`, na janela da empresa. `app/chamados/reconciliador.py:1166–1176,1182–1233,1325–1341,1389–1392` · `app/chamados/models.py:2719–2729` |
| Retidos e BECO | `dias_que_seguram` entrega os colaboradores retidos por `furo_espelho` e os dias acusadores. O cruzamento com (a) usa o PK do colaborador. Para (e), a sonda lê a trilha indicada para um chamado de um colaborador-dia ainda retido. `app/folha/fora_da_folha.py:124–183` · `app/chamados/models.py:416–449,718–745,828–837` · `app/chamados/reconciliador.py:466–509,587–598` · `app/core/models.py:285–307` |

## (b) Script

O envelope seleciona a sombra e abre o shell no tenant `juliani`. O próprio envelope prepara a credencial e os grants, cria uma cópia temporária da sonda e registra a execução. A entrega aqui é o texto do script. `bin/sonda_leitura.sh:93–105,115–164,216–218,235–251`

```python
from datetime import date
import json

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.reconciliador import orfas_pela_lampada_sem_evento
from colaboradores.models import Colaborador, Empresa
from core.models import LogAuditoria
from escala.alimentacao import celulas_do_periodo
from folha.fora_da_folha import dias_que_seguram
from ponto.janelas import janela_fechamento
from ponto.management.commands.lavrar_dias_pagos import Command as ComandoDiaPago
from ponto.models import DiaPago, FechamentoMensal

NAO_VERIFICADO = "[nao verificado]"


def contagem_pks(pks):
    pks = sorted(set(pks))
    return {"total": len(pks), "pks": pks}


def guardas_registradas(casos, pares_retidos, chamados):
    if casos is None:
        return NAO_VERIFICADO

    acoes_retratacao = {
        "retratacao_retida_irma_orfa",
        "retratacao_retida_justificativa_alheia",
        "retratacao_retida_competencia_entregue",
    }
    motivos_fechamento = {
        "dia_furado_para_a_folha",
        "conversa_exige_decisao_humana",
        "pergunta_viva_na_competencia_aberta",
    }

    por_guarda = {}
    for colab_pk, dia_iso, chamado_pk, trilha_pk in casos:
        if (colab_pk, date.fromisoformat(dia_iso)) not in pares_retidos:
            continue
        chamados.values_list("pk", flat=True).get(pk=chamado_pk, colaborador_id=colab_pk)
        chave, usuario_pk = NAO_VERIFICADO, None
        if trilha_pk is not None:
            linha = LogAuditoria.objects.values("acao", "valor_depois", "usuario_id").get(
                pk=trilha_pk, modelo="ChamadoColaborador", objeto_id=chamado_pk,
            )
            acao = linha["acao"]
            depois = linha["valor_depois"] or {}
            if depois.get("dia", dia_iso) != dia_iso:
                raise ValueError("O dia gravado na trilha do BECO diverge do caso informado.")
            motivo = depois.get("motivo")
            if acao in acoes_retratacao:
                chave = acao
            elif acao == "fechamento_recusado" and motivo in motivos_fechamento:
                chave = motivo
            usuario_pk = linha["usuario_id"]
        por_guarda.setdefault(chave, []).append({
            "colaborador_pk": colab_pk,
            "chamado_pk": chamado_pk,
            "log_auditoria_pk": trilha_pk,
            "usuario_pk": usuario_pk,
        })
    return {
        guarda: {"total": len(linhas), "linhas": linhas}
        for guarda, linhas in por_guarda.items()
    }


def sonda(mes, ano, empresa_pks=(2, 3, 4), *, nominal_beco_a=None, retencoes_e=None):
    desconhecido = dict.fromkeys(("nascidos", "mortos", "alterados"))
    saidas = []
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema(), current_user")
            if cursor.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError("Execute pelo envelope de leitura da sombra, tenant juliani.")

        agora = timezone.now()
        for empresa_pk in empresa_pks:
            empresa = Empresa.objects.get(pk=empresa_pk)
            ini, fim = janela_fechamento(mes, ano, empresa)
            colab_pks = list(
                Colaborador.objects.filter(empresa_id=empresa_pk).values_list("pk", flat=True)
            )
            celulas = celulas_do_periodo(colab_pks, ini, fim)
            chamados = ChamadoColaborador.objects.filter(colaborador__empresa_id=empresa_pk)
            competencia = {"colaborador__empresa_id": empresa_pk, "mes": mes, "ano": ano}
            dias_pagos = DiaPago.objects.filter(**competencia)

            alarme_pks = orfas_pela_lampada_sem_evento(
                agora=agora, colaborador_ids=colab_pks,
            )
            orfas = list(PerguntaDisputa.objects.filter(
                pk__in=alarme_pks,
                disputa__colaborador__empresa_id=empresa_pk,
                data_evento__range=(ini, fim),
            ).values_list("pk", "disputa__colaborador_id", "data_evento"))

            retencao = dias_que_seguram(empresa, mes, ano, hoje=timezone.localdate(agora))
            pares_retidos = {
                (colab_pk, dia["data"])
                for colab_pk, (_, dias) in retencao["dias"].items()
                for dia in dias
            }
            retidos = set(retencao["furo"])
            nominal = (nominal_beco_a or {}).get(empresa_pk)
            casos_e = (retencoes_e or {}).get(empresa_pk)
            orfas_em_dia_retido = [
                (pk, colab_pk) for pk, colab_pk, dia in orfas
                if (colab_pk, dia) in pares_retidos
            ]
            if nominal is not None:
                nominal = set(nominal)
                if any(type(pk) is not int or pk < 1 for pk in nominal):
                    raise ValueError("Informe o nominal do BECO com PKs inteiros positivos.")

            saidas.append({
                "empresa_pk": empresa_pk,
                "competencia": f"{mes:02d}/{ano}",
                "janela_inclusiva": [ini.isoformat(), fim.isoformat()],
                "delta_foto3_menos_foto2": {
                    "estado": NAO_VERIFICADO,
                    **dict.fromkeys(
                        ("celula_ata", "chamado", "dia_pago", "fechamento_mensal"),
                        desconhecido,
                    ),
                },
                "estoque_gravado_atual": {
                    "celulas_na_janela": len(celulas),
                    "celulas_com_ata_na_janela": sum(c.ata is not None for c in celulas.values()),
                    "chamados_empresa_sem_recorte_de_data": chamados.count(),
                    "chamados_vivos_empresa_sem_recorte_de_data": chamados.filter(
                        status_local__in=VIVOS,
                    ).count(),
                    "dia_pago_tipos_e_versoes_da_competencia": dias_pagos.count(),
                    "dia_pago_ajustes_da_competencia": dias_pagos.filter(
                        tipo=DiaPago.TIPO_AJUSTE,
                    ).count(),
                    "fechamentos_da_competencia": FechamentoMensal.objects.filter(
                        **competencia,
                    ).count(),
                    "hash_do_gravado_empresa": ComandoDiaPago()._hash_dos_fechamentos(
                        empresa, mes, ano,
                    ),
                },
                "orfas_encerraveis_sem_evento_vivo_na_janela": contagem_pks(
                    pk for pk, _, _ in orfas
                ),
                "orfas_do_alarme_em_dia_retido_por_furo_espelho": contagem_pks(
                    pk for pk, _ in orfas_em_dia_retido
                ),
                "retidos_por_furo_espelho": contagem_pks(retidos),
                "retidos_por_furo_espelho_no_beco_a_por_colaborador": (
                    NAO_VERIFICADO if nominal is None
                    else {
                        "colaboradores": contagem_pks(retidos.intersection(nominal)),
                        "perguntas_do_alarme_em_dia_retido": contagem_pks(
                            pk for pk, colab_pk in orfas_em_dia_retido if colab_pk in nominal
                        ),
                    }
                ),
                "beco_e_guardas_registradas_em_dias_ainda_retidos": guardas_registradas(
                    casos_e, pares_retidos, chamados,
                ),
            })

    for saida in saidas:
        print(json.dumps(saida, ensure_ascii=False, sort_keys=True))


# A: {empresa_pk: [colaborador_pk, ...]}.
# E: {empresa_pk: [(colaborador_pk, "AAAA-MM-DD", chamado_pk, log_auditoria_pk), ...]}.
sonda(11, 2026, nominal_beco_a=None, retencoes_e=None)
```

## (c) `[nao verificado]`

- **Delta R5 e idempotência de 11/2026.** Faltam as duas fotos da sequência de rodadas. A foto atual fornece as cardinalidades e o hash gravado da empresa no instante da leitura. `bin/r5_idempotencia_frota.py:40–101,104–133` · `app/ponto/management/commands/lavrar_dias_pagos.py:54–78`
- **Cruzamento nominal de (a) e guardas efetivas de (e).** O `RELATO` registra os totais anteriores e aponta para o nominal de (a). Os PKs para a junção e as trilhas vinculadas aos casos de (e) não vieram no recorte. Mesmo com o nominal de (a) por colaborador, a coincidência com o dia histórico fica `[nao verificado]`. A trilha de (e) evidencia a guarda do ato registrado. `app/docs/RELATO.md:15333` · `app/chamados/models.py:416–427` · `app/chamados/reconciliador.py:466–509,587–598`
- **Execução na sombra e valores resultantes** `[nao verificado]`. A sintaxe foi compilada em memória.

## 30/11 13:58 · sessao ee87749e0385 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 3

1. **C1 — cura o disparo intercalado, mas deixa passar mudança de registro sem amarra.** A fase 3 relê todas as obras sob a mesma trava e devolve `rc 3` se alguma estiver PARADA. O `registro` que ela compara só é entregue para obra com `arvore_solta`. Cenário reproduzido em memória: W está LIVRE, sem amarra, com uma volta Codex procedente. Durante o `git log --all` de Z, Ronald rearma W. A volta sai de `codex` e entra em `rearmado`. As duas leituras de W entregam `LIVRE, {}` e o merge devolve `rc 0`, embora o registro tenha mudado. O item 6 pede `rc 4` nesse caso. `bin/disjuntor.py:141`, `bin/disjuntor.py:1315`, `bin/disjuntor.py:1429`, `bin/disjuntor.py:1544`, `bin/disjuntor.py:1563`, `bin/disjuntor.py:1646`, `bin/disjuntor.py:1905`.

2. **C4 — cura o `rc 9` que chega intacto ao executor.** `_mutante` exige função declarada em `CASOS` e rejeita `rc 0` e `rc 9`. O caso pode esconder a falha de preparo: se `_merge` falhar ao montar `MERGE_HEAD` e devolver 9, `c_merge_completa_so_no_merge` devolve 3, que o executor aceita como morte do mutante. Confirmei essa conversão em memória com o corpo do caso da cópia. `bin/tests/test_b3_solta_sozinho.sh:106`, `bin/tests/test_b3_solta_sozinho.sh:1075`, `bin/tests/test_b3_solta_sozinho.sh:1092`, `bin/tests/test_b3_solta_sozinho.sh:1112`.

3. **C5 — protege o ID novo, mas o selo fica aquém da classe.** Se o PreToolUse negar com `rc 0` sem gravar um ID novo, a checagem de estado falha. O substituto com transcript inexistente exercita a ausência de efeito. A execução do selo com `permissionDecision: deny` e `rc 0` fica **[nao verificado]**. Há um caso concreto que passa indevidamente: o selo do rearme intercalado chama `_pretool_sh` duas vezes com `c1`. Se a primeira gravar `c1` e a segunda negar antes da varredura com `rc 0`, a segunda aceita o `c1` antigo. O `rc 3` final também pode vir do disparo da primeira chamada. Uma negativa antes da varredura ocorre, por exemplo, quando o pedido final está sem obra. `bin/tests/test_b3_solta_sozinho.sh:762`, `bin/tests/test_b3_solta_sozinho.sh:890`, `bin/disjuntor.py:3008`, `bin/disjuntor.py:3066`, `bin/disjuntor.py:3135`, `bin/disjuntor.py:3160`.

## FILA

| Item | Resultado |
|---|---|
| **C2** | **Cura a classe** de chave recém-contada cujo selo não se localiza. Qualquer lookup vazio torna a entrada incompleta. Um selo encontrado que declara reprovação sem árvore conserva o tratamento anterior. O caso `r#1` exige `rc 3` e tem mutante próprio. `bin/disjuntor.py:974`, `bin/disjuntor.py:1335`, `bin/disjuntor.py:1355`, `bin/tests/test_b3_solta_sozinho.sh:1036`, `bin/tests/test_b3_solta_sozinho.sh:1271`. |
| **C3** | **Cura a classe no estado admitido pelo laudo.** Com triagem, `{}` é rearmado sem ganhar a marca, e chave ausente nasce com `True`. Para um valor `None` já armazenado, o efeito diverge de `r is None`: `setdefault` preserva `None` e o `.get` seguinte levanta `AttributeError`. Nenhum dos escritores inventariados grava esse valor. A condição mantida é a âncora de `cx7`. `bin/disjuntor.py:1037`, `bin/disjuntor.py:1336`, `bin/disjuntor.py:1361`, `bin/disjuntor.py:1637`, `bin/tests/test_disjuntor.sh:1793`. |
| **C6** | **Cura o selo do leitor no cenário pedido**, com a ressalva de C4. O caso parte de LIVRE com amarra válida, testa `False` e chave ausente (`null` na fixture apaga a chave), e exige `rc 4` em ambos. O mutante tira `completo=True` só do merge. `bin/tests/test_b3_solta_sozinho.sh:831`, `bin/tests/test_b3_solta_sozinho.sh:1069`, `bin/tests/test_b3_solta_sozinho.sh:1275`, `bin/disjuntor.py:1895`. |

**LIMITE.** Os três textos coincidem com o literal do laudo após normalizar espaços. Na cópia, LEI-AKITA roda depois do B3, em `commit_msg.sh:43`. `bin/disjuntor.py:1072`, `bin/disjuntor.py:1121`, `bin/disjuntor.py:1839`, `bin/commit_msg.sh:39`, `bin/commit_msg.sh:43`.

**Classes já reprovadas.** `estados_b3` usa um `julga_b3` e reaplica o mesmo `estado_b3` à leitura compartilhada. A persistência dos cinco campos passa por `_com_estado` sob `flock`. Os vetos das amarradas precedem um único `git log --all`, seguido da leitura final de todas as obras, com a lacuna de C1 na comparação. A CLI do merge, o Stop e o PreToolUse fornecem o relógio na borda. O fallback para chamada direta com `agora=None` já existia. O delta fornecido não acrescenta `except`. `False` registra perda conhecida e a marca ausente deixa o histórico sem certificação. Os dois leitores exigem exatamente `True`. `bin/disjuntor.py:351`, `bin/disjuntor.py:1040`, `bin/disjuntor.py:1093`, `bin/disjuntor.py:1131`, `bin/disjuntor.py:1285`, `bin/disjuntor.py:1525`, `bin/disjuntor.py:1538`, `bin/disjuntor.py:1901`, `bin/disjuntor.py:3129`, `bin/disjuntor.py:3617`, `bin/hook_stop_fila1.py:1572`.

### Quem escreve e quem lê

| Campo | Escritores | Leitores |
|---|---|---|
| `arvores_completas` | `_b3_nova` inicia `True`; `decide_b3` grava `False` ao contar uma perda. `bin/disjuntor.py:1037`, `bin/disjuntor.py:1355`. | `_historico_b3`, para a candidatura e para o merge. `bin/disjuntor.py:1048`, `bin/disjuntor.py:1476`, `bin/disjuntor.py:1895`. |
| `arvore_solta` | `decide_b3` grava na solta e apaga no DESENHO. `_rearma_sob` apaga no rearme. `bin/disjuntor.py:1393`, `bin/disjuntor.py:1420`, `bin/disjuntor.py:1649`. | `decide_b3` seleciona as amarras, `estado_b3` entrega a árvore e o registro, e `merge_obra` compara a árvore que vai pousar. `bin/disjuntor.py:1315`, `bin/disjuntor.py:1429`, `bin/disjuntor.py:1564`, `bin/disjuntor.py:1883`. |
| `arvores_reprovadas` | `decide_b3` acrescenta o OID na transação da reprovação. `bin/disjuntor.py:1345`. | `_historico_b3` serve à admissão pelo escritor e ao veto na candidatura e no merge. `bin/disjuntor.py:1047`, `bin/disjuntor.py:1346`, `bin/disjuntor.py:1476`, `bin/disjuntor.py:1895`. |
| `liberado` | `decide_b3` acumula chaves consumidas por solta ou DESENHO. `bin/disjuntor.py:1390`, `bin/disjuntor.py:1417`. | `decide_b3` evita recontagem de reprovações e voltas Codex, `_candidata_solta` exclui aprovadores e o selo consulta o ID. `bin/disjuntor.py:1353`, `bin/disjuntor.py:1363`, `bin/disjuntor.py:1475`, `bin/tests/test_b3_solta_sozinho.sh:767`. |
| `reprovados` | `_b3_nova` inicia a lista, `decide_b3` acrescenta e zera nas liberações, `_migra_limiar` arquiva e zera, e `_rearma_sob` arquiva e zera. `bin/disjuntor.py:1037`, `bin/disjuntor.py:1356`, `bin/disjuntor.py:1392`, `bin/disjuntor.py:1419`, `bin/disjuntor.py:879`, `bin/disjuntor.py:1646`. | Contagem e disparo, candidatura, arquivamento e checagem do selo. `bin/disjuntor.py:1368`, `bin/disjuntor.py:1470`, `bin/disjuntor.py:876`, `bin/disjuntor.py:1644`, `bin/tests/test_b3_solta_sozinho.sh:767`. |

O **Stop** delega a leitura e as transições do B3 a `julga_b3` e usa as contagens retornadas para avisar. O **`commit_msg.sh`** chama a porta `--merge-obra` com a árvore do índice e recusa qualquer `rc` diferente de zero. Os dois acessam os campos pela porta do disjuntor. `bin/hook_stop_fila1.py:1576`, `bin/hook_stop_fila1.py:1805`, `bin/commit_msg.sh:20`, `bin/commit_msg.sh:33`, `bin/disjuntor.py:3617`.

**[nao verificado]** O hash por metadados Git, o estado de produção e a execução integral dos selos no último hash. A cópia não contém `.git`. O `rc 0` e os 84 mutantes são relato do handback, que situa os testes vizinhos em `59a2ad03f`. A revisão foi somente leitura, com checagem de sintaxe e sondas isoladas em memória.

## 30/11 13:57 · sessao a93624ac55eb · - · - · origem=Ronald (tmux)

- **Fonte tela/PDF — cura o caso.** Na mesma linha, ambos recebem `orfas_grade` e abstêm da razão viva quando falta ata. Porém, se a foto aponta um PK que saiu do universo exibido, a tela conserva a razão e o PDF a descarta. O teste ORM já tira um PK da linha e verifica apenas a marcação asteriscada. `app/ponto/services/espelho.py:709` · `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:860` · `app/ponto/tests/test_razao_sobra_leitores.py:164`.
- **Identidade e abertos — cura o caso de minutos coincidentes com segundos distintos.** No B13, entrada e saída têm o mesmo instante. O juiz mantém a entrada aberta e solta a saída como órfã. O PDF marca o PK certo, mas exclui a entrada aberta pelo timestamp compartilhado. O RED usa `:10` e `:40`; com timestamps idênticos, o coletor entrega zero abertos por inspeção. `app/ponto/turnos.py:85` · `app/ponto/turnos.py:1487` · `app/relatorios/pdf_espelho.py:562` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163`.
- **CxR — cura a semântica do triestado e a projeção da foto c10.** Ainda pode haver foto com a mesma impressão e razões diferentes: o cron passa a cobrir o colaborador, o cálculo novo muda, a rodada normal pula a ata e `forcar` pode regravá-la. O cartório usa o helper alterado na própria lavra. Uma célula v5 de competência exportada pode receber a nova razão pela porta existente, pois a guarda é por versão e impressão. Na 09 v1, o ramo normal omite a razão, com caminhos anteriores de relavra e precedência. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/ponto/services/cxr_na_lista.py:142` · `app/ponto/services/cartorio.py:798` · `app/ponto/services/cartorio.py:1475` · `app/ponto/services/cartorio.py:1490` · `app/ponto/services/cartorio.py:1960` · `app/ponto/portas/celula.py:1238`.
- **Derivação e erro.** Tela conta os abertos do motor e PDF aplica a exclusão própria. O delta tem zero `except` novos, mas a chamada nova à grade sem ata fica fora do tratamento anterior. Se o builder falha ali, o erro sobe pela tela e pelo PDF. `app/core/juizes.py:909` · `app/ponto/services/espelho.py:436` · `app/ponto/services/espelho.py:586` · `app/ponto/services/espelho.py:711` · `app/relatorios/pdf_espelho.py:536` · `app/relatorios/pdf_espelho.py:565`.
- **Folha/TXT.** A folha lê a ata pela grade da célula. Causa lê presença de órfãs, retenção lê a célula e eventos do TXT leem o mensal. Equivalência com banco e regressão em produção [nao verificado]. `app/folha/export.py:329` · `app/folha/export.py:388` · `app/folha/causas.py:43` · `app/folha/export.py:1438`.

_9525 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
