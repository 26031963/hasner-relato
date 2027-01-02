# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 01:54** · publicado em **02/01/2027 01:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 01:54 · sessao 9f409550f7e4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: sanar o registro de CPF | onde: app/core/recusa_critica.py:78

1. **VERDE — Placar.** A variável local foi renomeada nos dois usos. A chave JSON continua `lido_em`, como espera o JavaScript. A cura elimina o falso positivo do contrato P13. (`app/chamados/views.py:1031-1042`, `app/templates/chamados/painel_gestao.html:290-292`, `app/pautas/tests/test_contract_um_escritor.py:24-31`)

2. **VERDE — Relógio.** `SupervisorLavradoTest` agora toma emprestados os dois métodos, equilibrando o início e o fim do congelamento. O outro empréstimo de classe congelada localizado também está pareado. (`app/chamados/tests/test_supervisor_grudado.py:148-152`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:27`)

   A confirmação de todos os arquivos alterados pelo comboio ficou pendente porque a cópia não contém `.git`. [nao verificado]

3. **VERDE — Cartão da Central.** O teste conserva a igualdade exata do endereço, incluindo a volta, e acrescenta recorte e supervisor. Mantém as verificações de destaque, aviso e rolagem. Nenhuma cobrança anterior foi afrouxada. (`app/folha/tests/test_os6_botao_do_dia_c6.py:238-256`, `app/templates/chamados/painel_gestao.html:505-507`)

4. **BLOQUEIA — Registro da recusa.** O registrador grava `user.pk:username`. O cadastro de colaboradores usa o CPF como `username`, portanto a nova chamada pode gravar o CPF integral de quem foi barrado. O código da casa estabelece o uso de ID para evitar essa exposição. (`app/core/recusa_critica.py:78-84`, `app/colaboradores/views.py:1432-1443`, `app/core/middleware.py:132-133`)

   - **Verde:** preserva a resposta 403 e seu texto. (`app/colaboradores/views.py:3323-3325`)
   - **Fila:** itens ausentes, data ou hora inválida e categoria inválida continuam saindo pelo `render` direto, sem registro de recusa crítica. (`app/colaboradores/views.py:3334-3349`)

5. **VERDE — Cerca.** Os dois modelos são importados dentro da função que os utiliza. A direção exigida pelo A16 foi restaurada. Não encontrei consumidor externo dos nomes removidos nem ciclo de importação criado pela cura. (`app/ponto/services/geofence.py:13-19`, `app/ponto/services/geofence.py:434-454`, `app/core/tests/test_contract_direcao_a16.py:123-136`)

6. **FILA — Brecha no selo do relógio.** O selo examina chamadas `ast.Call`, mas o empréstimo que causou o vazamento é uma atribuição. Assim, o selo sequer detectaria a versão defeituosa anterior. Convém fazê-lo cobrar também empréstimos por atribuição. (`app/core/tests/test_selo_freeze_setup_nao_emprestado.py:74-94`, `app/chamados/tests/test_supervisor_grudado.py:152`)

**Verificação final:** a suíte inteira após as cinco curas permanece [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 01:54 · sessao 534a35222622 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: verde | proximo: construir o lote 4, na vez do aval | onde: app/chamados/juizes.py:1940

O C17 pode ser aposentado. Seu único chamador de produção é o instrumento `diff_e3_sombra`. Os leitores de negócio já consultam a tarefa do dia. A retirada autorizada é compatível com a L-111. `app/chamados/management/commands/diff_e3_sombra.py:144`; `app/docs/LEIS.md:139`.

Conferi também a retirada das ligações da pirâmide, simulada exclusivamente em memória. O saldo de arestas ficou zerado. O defeito plantado no juiz substituto foi detectado. `app/core/management/commands/gerar_diagrama.py:1048`.

Os dois anexos foram lidos pelo texto fornecido. Eles estão ausentes da cópia em disco. A identificação do hash pelo Git ficou [nao verificado].

## 1. Onde estão as duas respostas

| Lugar | Situação |
|---|---|
| `app/chamados/juizes.py:1940` | C17, porta antiga. Aposentar o corpo inteiro. |
| `app/chamados/services/tarefa_do_dia.py:826` | Conta vigente da porta, do dono e dos verbos. |
| `app/chamados/services/tarefa_do_dia.py:1238` | Projeção pública `porta_da_tarefa`. Fica. |
| `app/core/juizes.py:313` | Registro da autoridade antiga. Sai. |
| `app/core/juizes.py:315` | Registro da autoridade vigente, `tarefa_do_dia`. Fica. |
| `app/chamados/management/commands/diff_e3_sombra.py:144` | Único chamador da porta antiga. Sai o arquivo inteiro. |
| `app/config/crons.py:917` | Registro do instrumento de uma vez. Sai pela sessão. |

### Casos em que as respostas divergem

Estas são diferenças entre os dois juízes existentes na cópia, anteriores à aposentadoria.

| Caso | C17 | Resposta certa da tarefa |
|---|---|---|
| Chamado A na fila e pergunta pendente sob B | `porta_fila`, fila A, fio colab | `porta_app`, fila vazia, verbos de A e B, fio colab. `app/chamados/tests/test_e3_portas_tarefa.py:56` |
| Pergunta pendente no aplicativo, com âncora fora da fila | Pode ficar sem porta | `porta_app`, colab. L-129 e LU-07. `app/docs/LEIS.md:151`; `app/chamados/services/tarefa_do_dia.py:864` |
| Pergunta respondida sob âncora viva, registrada ou silenciada | Pode ficar sem porta | Admin, `porta_acao`, validar quando há modal. LU-03. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:274` |
| Pergunta devida pelo colab enquanto o painel apresenta validar | Fio determinado pelo verbo do painel | Colab, enquanto a resposta for exigível pelo aplicativo. `app/docs/LEIS.md:151`; `app/chamados/tests/test_e3_portas_v6_sem_banco.py:16` |
| Residual `cobrar`, sem pergunta exigível | Colab | Sem dono por esse residual. `app/chamados/services/tarefa_do_dia.py:868` |
| Residual `historico` ou verbo `None` | Porta residual, fio chamado | Sem porta por esse residual. LU-02. `app/docs/CORTES.md:900`; `app/chamados/tests/test_e3_portas_tarefa.py:588` |
| Chamado sem FK de célula, ligado pelo dia forte | C17 depende da célula | Porta do dia forte quando o chamado estiver na fila. `app/chamados/services/tarefa_do_dia.py:840`; `app/chamados/tests/test_e3_portas_tarefa.py:601` |
| Ação direta do DP oferecida pelo Resolver dia | Sem porta | Admin, `porta_acao`, `resolver_dia`. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:314` |
| Desconhecimento da tarefa, sem rota | C17 carece desse estado | Envelope `nao_sei=True`, rota `None`. `app/chamados/services/tarefa_do_dia.py:1238` |

### Casos já curados ou concordantes

- Fila com residual `decidir`, sem pergunta, publica `porta_fila`, admin e ação `decidir`. LU-01. `app/chamados/tests/test_e3_portas_tarefa.py:47`; `app/docs/CORTES.md:899`.
- Isento com residual `decidir` conserva a porta e o fio admin, sem criar ação de instância. `app/chamados/tests/test_e3_portas_tarefa.py:73`.
- Pergunta respondida sob âncora terminal, sem modal, fica sem porta. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:137`.
- Os verbos continuam vindo da partição do painel. `app/chamados/services/tarefa_do_dia.py:846`.

A aposentadoria conserva todas essas respostas vigentes. `x_1_aval.txt:8`, anexo fornecido.

## 2. Registro, motor e gravação

Em `app/core/juizes.py`, retirar:

- Constante `_C17`, linha 138.
- Registro, linha 313.
- Classificação na camada 2, linha 1593.
- Nove composições, linhas 1756–1773.
- Três limites, linhas 2419–2474.

A simulação dessas retiradas, juntamente com a exclusão dos dois respondedores antigos, produziu saldo de arestas `([], [], set())`. `app/core/management/commands/gerar_diagrama.py:1004,1048`.

**O novo alvo do defeito da pirâmide** é `escala/services/regeneracao.py::cobranca_orfa`, que possui limite inscrito para `ponto/juiz_batida.py::periodos_do_dia`. `app/core/juizes.py:2140`.

Plantei em memória uma chamada direta a `periodos_do_dia()` dentro de `cobranca_orfa`. A guarda respondeu:

```text
limite mudou de sitios
escala/services/regeneracao.py::cobranca_orfa
ponto/juiz_batida.py::periodos_do_dia
```

Resultado conferido pelo corpo real da guarda. `app/core/tests/test_piramide_dos_juizes.py:121`; `app/core/management/commands/gerar_diagrama.py:1063`.

O lote dispensa alterações em `models.py`, motor, migrations e escritores. A operação consiste em retirar um respondedor de leitura, seu comparador e as respectivas dependências de teste. `app/chamados/juizes.py:1971`; `x_1_aval.txt:16`, anexo.

## 3. Quem mais lê

### Produção

| Leitor | Autoridade que já consulta |
|---|---|
| Folha, lista de retidos e detalhe individual | `porta_da_tarefa`. `app/folha/fora_da_folha.py:74,265,361` |
| Retrato e botões da folha | `porta_da_tarefa`. `app/folha/retrato_folha.py:1267` |
| Publicação dos destinos da retenção | `porta_da_tarefa`. `app/folha/portas_retencao.py:305` |
| Pauta dos discordantes | `_fio_do_dia`, que lê a tarefa. `app/ponto/services/pautas_dos_discordantes.py:87` |
| Vigia do fio morto | Rota e fio da tarefa. `app/chamados/services/vigia_fio.py:646` |
| Furo sem canal | Rota e desconhecimento da tarefa. `app/chamados/services/furo_sem_canal.py:98` |
| Cadastro x Realidade, beco C11 | Presença da porta publicada pela tarefa. `app/escala/services/cadastro_realidade.py:558` |
| Aplicativo, API e questionários | Consulta do app e exigências da tarefa. `app/api/views.py:2506,2518` |
| Gestão de campo | Exigências das perguntas e fio dos verbos. `app/core/views_gestao_campo.py:95,105,232,247` |
| Robô de cobrança e aviso de pendência | `consulta_do_app()['pendentes']`. `app/chamados/services/cobranca.py:48`; `app/chamados/services/aviso_pendencia.py:9` |
| Comandos da manhã | `lavrar_furo_sem_canal`, `lavrar_retrato_folha` e `vigiar_fio_morto`. `app/config/crons.py:596,1796,1883` |
| Pautas sob ordem | `dias_sem_fio`. `app/ponto/management/commands/pautas_discordantes.py:71` |
| Backfill E4b | Censo de alcance e tarefa do dia. `app/chamados/management/commands/backfill_fio_morto_e4b.py:81,90` |

**Funções que ficam**

- `alimentar_portas`, utilizada por Cadastro x Realidade e pelo vigia. `app/escala/services/cadastro_realidade.py:546`; `app/chamados/services/vigia_fio.py:609`.
- `fio_pelos_verbos`, utilizada pela tarefa e pela gestão de campo. `app/chamados/services/tarefa_do_dia.py:870,899`; `app/core/views_gestao_campo.py:105`.
- `alimentar_fila`, utilizada pela carga da tarefa. `app/chamados/services/tarefa_do_dia.py:765`.

### Testes que usam diretamente a porta antiga [nao verificado]

| Teste ou preparação da cena | Destino | [nao verificado]
|---|---|
| `app/ponto/tests/test_cxr_tela_le_o_motor.py:354,379` | Retirar a asserção antiga de `_beco`. A prova equivalente pela tarefa, incluindo ausência de desconhecimento, já está na linha 388. Preservar os três testes C11 das linhas 411, 422 e 431. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:74` | Retirar a chamada antiga. A ausência de porta da tarefa já é comprovada na linha 81. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:237` | Perguntar à projeção da tarefa ou aproveitar sua asserção equivalente na linha 251. O residual `decidir` tem porta. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:258` | Retirar a asserção antiga da linha 281. A tarefa responde admin, validar, `porta_acao`. |
| `app/chamados/tests/test_e3_leitores_c17_chamadores.py:94` | `_so_fila` passa a perguntar à projeção vigente. As oito verificações dos leitores ficam. |
| `app/chamados/tests/test_e3_leitores_c17_chamadores.py:188` | Manter o selo dos leitores e adaptar o `mock.patch` da linha 194 com `create=True`. |
| `app/core/tests/test_piramide_dos_juizes.py:121` | Transferir o defeito para `cobranca_orfa`, conforme ensaio acima. |

### Inventário do teste original da porta [nao verificado]

Todos os itens seguintes estão em `app/chamados/tests/test_o261e_f5b_juiz_porta.py`.

| Linha e teste | Destino | [nao verificado]
|---|---|
| 94, `_juiz` | Passar a ler a projeção de `tarefa_do_dia(self.c, DIA, AGORA)`. |
| 133, Ricardo sem porta no C17 | Sai. |
| 137, Ricardo na folha | Fica. Retirar asserção duplicada da porta antiga. |
| 144, Ricardo na folha e vigia | Fica. Preservar as testemunhas de leitura da tarefa. |
| 158, A/B | Muda. `porta_app`, fila vazia, verbos A/B conservados, colab. |
| 171, somente fila | Muda. Manter expectativa literal de admin, ação decidir e chamado correspondente, pela tarefa. |
| 183, silenciado | Sai a caracterização exclusiva da porta antiga. As regras vigentes estão em `app/chamados/tests/test_e3_portas_tarefa.py:106,493`. |
| 206, respondida sob âncora na fila | Muda. Preservar admin e validar. A fila da porta vigente contém a âncora do dono. `app/chamados/tests/test_e3_portas_tarefa.py:308`. |
| 215, registrado | Pergunta à tarefa. Sem porta quando o Resolver dia inexiste. |
| 221, alimentação em lote do C17 | Sai. |
| 250, auxiliar do verbo do painel, usado pelos testes 266 e 270 | Muda. Comparar os verbos da tarefa aos do painel e conservar a expectativa de `porta_acao`, fila vazia, admin. | [nao verificado]
| 274, âncora arquivada | Retirar a asserção de ausência da porta antiga. Manter admin pelo modal vigente. |
| 293, membro com verbo `None` | Muda. A tarefa conserva `{a.pk: None}` no mapa, sua porta é `None` e a folha diz `nada`. |
| 314, oferta direta administrativa | Fica integralmente. |
| 334, escada do fio | Fica integralmente. A função possui leitores vivos. |
| 344, registrado fora da fila | Fica integralmente. |
| 354, presença do C17 no registro | Sai. |

### Comparador, testes sem banco e mutantes [nao verificado]

Este é o restante necessário para que a retirada não deixe testes com dependências de arquivos apagados. [nao verificado]

| Arquivo e linha | Destino |
|---|---|
| `app/chamados/tests/test_e3_diff_sombra.py:19` | Apagar o arquivo. Seus 12 testes sustentam o instrumento, incluindo guarda SQL, classificação A/B e projeções. Preservar o contrato próprio de `porta_da_tarefa`, descrito abaixo. |
| `app/chamados/tests/test_e3_pendentes_app.py:145` | Catraca passa de um chamador permitido para zero. |
| `app/chamados/tests/test_e3_pendentes_app.py:150` | Defeito de retorno ao C17 passa a produzir um chamador indevido. |
| `app/chamados/tests/test_e3_pendentes_app.py:171` | Sai o contrato exclusivo da função aposentada. |
| `app/chamados/tests/test_e3_pendentes_app.py:120,125,161` | Ficam os selos de escopo, import por apelido, atribuição e `getattr`. |
| `app/chamados/tests/test_e3_r3_c6_sem_banco.py:199` | Sai auxiliar `diff` e os dois testes de `K4InstrumentoLeOFioPublicado`. |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:167` | Sai a comparação D2. Fica o caso do drawer na linha 142. |
| `app/chamados/tests/test_e3_portas_v6_sem_banco.py:119` | Manter as asserções da porta e da folha. Retirar somente as projeções do comparador, linhas 130–135. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:24` | Sai `test_diff_AB`. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:91` | `test_fachada` passa a provar diretamente a projeção vigente, incluindo o envelope `nao_sei`. |
| `app/chamados/tests/e3_volta7_apoio.py:74,80,144` | Retirar carregamento do C17 e `comparar_ab`. O auxiliar `_juiz` do cenário lê a tarefa. |
| `app/chamados/tests/e3_v8_apoio.py:69` | Retirar o dublê da função aposentada. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:43,261` | Retirar entrada `diff` da matriz e seu teste. Preservar os outros leitores. |
| `app/chamados/tests/e3_mutantes.py:52,117` | Retirar os nove mutantes exclusivos do comparador e a constante `DIFF`. |
| `app/chamados/tests/e3_mutantes.py:85` | Preservar `fila_aceita_sem_verbo`, aproveitando o teste vigente que comprova `{pk: None}`. |
| `app/chamados/tests/e3_mutantes.py:143` | Preservar os cinco defeitos sintéticos de retorno ao C17. |
| `app/chamados/tests/e3_r3_c6_mutantes.py:38` | Retirar os três mutantes exclusivos das projeções K4 do comparador. |
| `app/chamados/tests/e3_volta7_mutantes.py:17` | Retirar `diff_AB` de `INVERTIDOS`. Conservar os mutantes da projeção vigente. |
| `app/chamados/tests/e3_v8_mutantes.py:34` | Retirar a mutação dependente do C17 real. A catraca AST continua cobrindo o retorno do leitor antigo. |

### Selos e documentos

- Conservar a proibição nominal em `PROIBIDOS`, inclusive import, atributo e string. `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:21,48,105`.
- Conservar a proibição do import antigo no Haiku. `app/folha/tests/test_haiku_fora_da_folha.py:284`.
- Conservar o selo de alvo único dos mutantes. Ele acusará arquivo apagado se o catálogo permanecer. `app/chamados/tests/test_e3_mutantes_alvo.py:15`.
- A base histórica `bin/tests/juizes_antes_da_trava.txt` prescinde de alteração neste lote. A busca pelo C17 nela foi vazia. O corte de nascimento está em `app/docs/CORTES.md:865`.
- Acertar a descrição viva do C17 em `app/docs/JUIZES.md:95` e regenerar os mapas de `app/docs/MAPA-JUIZES.md:118` e `app/docs/MAPA.md:191`.
- Dar baixa na pendência exclusiva do instrumento em `app/docs/BACKLOG.md:2684`.
- Os cortes e relatos históricos ficam como registro dos acontecimentos. `app/docs/CORTES.md:865,870`; `app/docs/LEIS.md:134`.

**Arquivo em possível conflito com obra viva:** `app/chamados/juizes.py`. Há registro de cópia da CENTRAL-DE-ACAO-LISTA com `juizes.py` e `resolver_caso.py` modificados. A situação atual dessa cópia está [nao verificado]. `app/docs/RELATO.md:27357`.

## 4. A medida

| Medida | Antes | Depois esperado |
|---|---:|---:|
| Chamadores de produção do C17 | 1 | 0 |
| Perguntas declaradas em `JUIZES` | 108 | 107 |
| Autoridades distintas registradas | 95 | 94 |
| Composições associadas ao C17 | 9 | 0 |
| Limites associados ao C17 | 3 | 0 |

Contagem estática conferida no registro e nas ligações da cópia. `app/core/juizes.py:313,1593,1756,2419`; `app/chamados/management/commands/diff_e3_sombra.py:144`.

**Impacto esperado do lote:** zero colaboradores com mudança de resposta, zero minutos e zero competências afetadas. Os leitores vivos já pedem a tarefa. Essa é também a expectativa do aval fornecido. A medição efetiva em produção está [nao verificado]. `x_1_aval.txt:3,8`, anexo; `app/folha/fora_da_folha.py:74`.

### Consulta de leitura para a sessão

Antes de apagar o instrumento, medir no mesmo universo explícito de colaborador-dia e no mesmo instante com fuso. A unidade é o dia e a pessoa é contada distintamente.

O próprio comparador já possui as projeções por consumidor, porém a lista `row['colabs']` inclui todos os colaboradores do recorte. Ela carece de contagem distinta exclusiva dos divergentes. `app/chamados/management/commands/diff_e3_sombra.py:147–161`.

A seguinte sonda proposta pode ser executada pela sessão na cópia anterior à retirada, dentro do envelope de leitura da casa. `bin/sonda_leitura.sh:142,239`.

```python
from collections import Counter, defaultdict
from chamados.juizes import alimentar_portas, porta_alcancavel_do_dia
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa
from chamados.management.commands.diff_e3_sombra import projecoes, casos_do_par
from colaboradores.models import Colaborador
from escala.models import CelulaDia

def medir(ini, fim, agora):
    dias = list(CelulaDia.objects.filter(
        data__range=(ini, fim)
    ).values_list('colaborador_id', 'data', 'pk'))

    colabs = Colaborador.objects.in_bulk({cid for cid, _, _ in dias})
    alim = alimentar_portas(
        [pk for _, _, pk in dias], colabs=colabs.values(), agora=agora)
    carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora)

    totais = Counter()
    pessoas = defaultdict(set)

    for cid, dia, pk in dias:
        tarefa = carga.tarefa(colabs[cid], dia)
        antes = projecoes(porta_alcancavel_do_dia(pk, alimentacao=alim))
        depois = projecoes(porta_da_tarefa(tarefa))

        for caso in casos_do_par(pk, alim, tarefa):
            for leitor in antes:
                mudou = antes[leitor] != depois[leitor]
                chave = (caso, leitor, 'mudou' if mudou else 'igual')
                totais[chave] += 1
                pessoas[chave].add(cid)

    for chave in sorted(totais):
        print(*chave, totais[chave], len(pessoas[chave]))
```

Usar a proteção de cursor de somente leitura e a alimentação da tranca com o usuário de sistema existente, como faz o comando atual. A janela e o instante são parâmetros da sessão. `app/chamados/management/commands/diff_e3_sombra.py:30,101–118`.

Essa consulta mede a diferença histórica entre as autoridades. Para o impacto da aposentadoria, comparar a saída da **tarefa vigente** nas duas árvores, sobre os mesmos fatos. Esperado zero diferenças em rota, fio, fila, verbos e ação. Resultado em produção [nao verificado].

## 5. Perguntas de lei

Nenhuma pergunta de lei impede este lote.

- L-002 determina uma autoridade para os leitores. `app/docs/LEIS.md:60`.
- L-111 determina a retirada do respondedor órfão e dos testes que o sustentam. `app/docs/LEIS.md:139`.
- L-110 determina que os casos sejam certificados pela regra. `app/docs/LEIS.md:138`.
- L-129 define a prioridade do colaborador que deve resposta. `app/docs/LEIS.md:151`.
- LU-01, LU-02, LU-03, LU-04 e LU-07 resolvem os casos de residual, modal e rota. `app/docs/CORTES.md:899–905`.
- A autorização literal para retirar a função e o comparador está no lote 4. `x_1_aval.txt:8`, anexo.

## 6. BRIEF pronto para o construtor

**OBRA: PIRAMIDE-DOS-JUIZES — lote 4**

Teto de 10 linhas de produto e 60 de teste que entram. Duas voltas. Retiradas não contam. Respeitar a vez das obras vivas. `x_1_aval.txt:13–16`, anexo. [nao verificado]

### leitores:

```text
app/folha/fora_da_folha.py:74 — porta e fio publicados
app/folha/retrato_folha.py:1267 — portas do retrato
app/folha/portas_retencao.py:305 — destinos da retenção
app/ponto/services/pautas_dos_discordantes.py:87 — fio da pauta
app/chamados/services/vigia_fio.py:646 — alcance e papel
app/chamados/services/furo_sem_canal.py:98 — canal do dia
app/escala/services/cadastro_realidade.py:558 — beco
app/chamados/services/tarefa_do_dia.py:765 — alimentação da fila
app/chamados/services/tarefa_do_dia.py:870 — escada residual
app/core/views_gestao_campo.py:105 — fio dos verbos
app/api/views.py:2518 — exigências do aplicativo
```

### escritores:

```text
app/chamados/juizes.py:1940 — apagar porta_alcancavel_do_dia
app/chamados/management/commands/diff_e3_sombra.py:20 — apagar arquivo
app/core/juizes.py:138 — retirar constante, registro, camada, nove composições e três limites
app/chamados/services/tarefa_do_dia.py:40 — acertar descrição da aposentadoria
app/core/tests/test_piramide_dos_juizes.py:121 — transplantar defeito
app/chamados/tests/test_e3_pendentes_app.py:145 — catraca zero; retirar contrato antigo
app/chamados/tests/test_e3_leitores_c17_chamadores.py:94 — acertar cena e mock
app/chamados/tests/test_o261e_f5b_juiz_porta.py:94 — aplicar inventário individual acima
app/chamados/tests/test_e3_diff_sombra.py:19 — retirar testes do instrumento
app/chamados/tests/test_e3_r3_c6_sem_banco.py:199 — retirar K4
app/chamados/tests/test_e3_r3_c14_sem_banco.py:167 — retirar D2
app/chamados/tests/test_e3_portas_v6_sem_banco.py:130 — retirar asserções do DIFF
app/chamados/tests/test_e3_volta7_

[truncado em 20000 de 25134 caracteres]

## 02/01 01:54 · sessao 48b7cee07ee1 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 5 com a reconciliacao da guarda e os cortes registrados | onde: app/core/juizes.py:191

## 1. A lista certa

**Os cinco podem sair do registro geral.** Dois deles precisam permanecer no cadastro próprio dos prazos. As cinco funções continuam atendendo seus leitores atuais. A simulação em memória confirmou que a guarda admite a nova configuração. `app/core/juizes.py:254,294,769,1347`; `app/config/crons.py:2182`; `app/core/management/commands/gerar_diagrama.py:1004`.

| Função | Onde está a conta | Quem usa a resposta |
|---|---|---|
| `lembrete_fim_turno` | `app/ponto/turnos.py:3716` | Cron de alertas, `app/ponto/management/commands/processar_alertas_turno.py:118` |
| `turno_aberto_ha` | `app/ponto/turnos.py:3673` | Cron de alertas avançados, `app/ponto/management/commands/processar_alertas_avancados.py:63` |
| `resumo_atestados` | `app/ponto/services/alertas_ausencia.py:36` | Tela de ausências, `app/ponto/views.py:2341,2656` |
| `escala_descreve_a_pessoa` | `app/escala/services/escala_descreve.py:19` | Gaveta do Resolver e aviso de escala, `app/chamados/views_resolver.py:70,564,631` |
| `abono_oferecido_no_dia` | `app/colaboradores/services/calendario.py:115` | Calendário e porta de gravação do Resolver, `app/colaboradores/services/calendario.py:1077`; `app/ponto/services/veredito_celula.py:548` |

### O destino de cada um

- **Lembrete.** Sai do registro e da camada em `app/core/juizes.py:261,1557`. Continua obrigatório no cadastro `JUIZES_DO_PRAZO` e no cadastro da delegação. O selo usa esse cadastro para distinguir quem decide de quem apenas executa. `app/config/crons.py:2183,2311`; `bin/tests/test_papel_prazo_nao_deriva.sh:260,335`.
- **Turno aberto.** Mesmo destino em `app/core/juizes.py:258,1556`. Permanecem o cadastro do prazo e sua autoridade. `app/config/crons.py:2182,2309`.
- **Resumo de atestados.** Saem registro, camada, duas composições e a linha da base histórica da trava. `app/core/juizes.py:294,1575,1701-1704`; `bin/tests/juizes_antes_da_trava.txt:43`.
- **Descrição da escala.** Saem registro, camada e duas composições. O teste que compara o dicionário inteiro da família escala precisa acompanhar a retirada. A exceção do selo que protege a medida continua válida. `app/core/juizes.py:1347,1645,2107-2112`; `app/escala/tests/test_contract_juiz_escala.py:164`; `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:135`.
- **Oferta de abono.** Saem registro, camada, seis composições e o limite entre `tarefa_do_dia` e essa função. As composições pertinentes ao veto passam a ser representadas pelo novo juiz do ato humano. `app/core/juizes.py:769,1643,2089-2106,2690-2702`.

Nenhum dos cinco foi encontrado como autoridade individual procurada no registro geral para tomar uma decisão de negócio. Os selos gerais leem o registro para montar seu universo. O selo específico dos prazos usa o cadastro próprio. `app/core/mapa/contrato.py:158-199`; `app/core/tests/test_piramide_dos_juizes.py:45-61`; `bin/tests/test_papel_prazo_nao_deriva.sh:260-266`.

### Regras que já funcionam

| Caso | Resposta correta |
|---|---|
| Turno inexistente, encerrado ou sem entrada | `None`. Se aberto, horas desde a entrada. `app/ponto/turnos.py:3673-3683` |
| Escada de turno aberto | N3 conforme o fim previsto ou 8 h sem previsão, N5 a partir de 24 h, emergência a partir de 72 h. `app/ponto/turnos.py:3686-3703` |
| Lembrete no limite de 240 segundos | Incluído. Entre 6 e 9 minutos depois do fim podem sair dois lembretes. `app/ponto/turnos.py:3711-3724` |
| Atestado atravessa o corte da competência | Conta os dias cobertos dentro da competência, com registros distintos. `app/ponto/services/alertas_ausencia.py:36-55` |
| Escala com oito dias examináveis e mais de 20% divergentes | Acende o aviso. A divergência exige mais de 60 minutos. `app/escala/services/escala_descreve.py:40-65` |
| Abono em dia com batida, futuro ou ausência incompatível | Recusa. No dia corrente sem batida, a oferta depende das condições previstas e do veto ao ato. `app/colaboradores/services/calendario.py:115-143` |

Nesses lugares a conta já está na função chamada pelo consumidor. A retirada do registro não tem diferença funcional prevista. `app/ponto/management/commands/processar_alertas_turno.py:118`; `app/ponto/management/commands/processar_alertas_avancados.py:63`; `app/ponto/views.py:2341`; `app/chamados/views_resolver.py:70`; `app/colaboradores/services/calendario.py:1077`.

## 2. A tranca e o novo juiz

### Tranca

| Pergunta | Autoridade atual | Situação |
|---|---|---|
| K4, a competência está trancada? | `app/ponto/services/fechamento.py:1862` | Repete a consulta |
| K7, qual é a tranca viva? | `app/ponto/services/fechamento.py:1849` | Já curado, pergunta a `tranca_viva` |
| Consulta comum | `app/ponto/services/fechamento.py:1855` | Já existe |

Conservar o retorno antecipado de K4 quando não há empresa e substituir sua consulta duplicada por:

```python
return tranca_viva(empresa_id, mes, ano).exists()
```

O filtro permanece empresa, mês, ano e `reaberto_em__isnull=True`. K4 continua devolvendo booleano e K7 continua devolvendo a linha ou `None`, por `.first()`. Uma consulta com empresa, zero sem empresa. Como as funções estão no mesmo módulo, não nasce import nem ciclo. `app/ponto/services/fechamento.py:1849-1869`.

| Estado | K4 | K7 |
|---|---|---|
| Sem empresa ou sem registro | `False` | `None` |
| Tranca sem carimbo de reabertura | `True` | Registro |
| Tranca reaberta | `False` | `None` |

A fonte dessas respostas é `app/ponto/services/fechamento.py:1849-1869`.

### Ato humano

`motivo_que_barra_ato_humano` já é a composição que decide a recusa. Deve entrar no registro como juiz de camada 2, sem alteração no corpo. `app/ponto/services/fechamento.py:2048-2115`.

As decisões que ele já toma são:

- A competência vem do fato ou da competência lavrada informada, incluindo as demais datas atingidas pelo ato. `app/ponto/services/fechamento.py:2059-2070`.
- Se houver TXT em qualquer competência do ato, todas as competências tocadas precisam passar pela tranca. `app/ponto/services/fechamento.py:2081-2088`.
- Holerite publicado do próprio colaborador veta mesmo sem TXT no ato. `app/ponto/services/fechamento.py:2089-2090`.
- Havendo TXT no ato, a guarda da competência também pode vetar. `app/ponto/services/fechamento.py:2091-2095`.
- F6, quando solicitada, continua aplicável às competências sem TXT. `app/ponto/services/fechamento.py:2096-2115`.

A nova autoridade tem cinco composições efetivas, com K4, K9, K10, F6 e `janela_atual`. `app/ponto/services/fechamento.py:2062,2079,2086,2094,2112`; `app/ponto/services/dia_pago.py:800`.

## 3. As duas datas do chamado

**Há uma correção de endereço importante.** Na cópia, `data_do_chamado` está definida no catálogo. `dia_do_fato` está em `chamados/juizes.py`. `app/chamados/catalogo/modulos.py:241`; `app/chamados/juizes.py:92`.

Registrar as duas perguntas:

| Pergunta | Autoridade |
|---|---|
| Que data foi declarada? | `app/chamados/catalogo/modulos.py:241` |
| De que dia o chamado trata? | `app/chamados/juizes.py:92` |

A primeira pergunta está registrada hoje com o rótulo ambíguo «qual o dia do chamado?». A segunda ainda não está na lista. `app/core/juizes.py:111,301`.

Os dois leitores têm razões legítimas para obter respostas diferentes.

| Caso | Data declarada | Dia do fato |
|---|---|---|
| Contexto declara dia 15 e célula aponta dia 14 | 15 | 14 |
| Célula existe e módulo não declara chave | Vazia | Dia da célula |
| Sem chave declarada, mas com `data_turno` válido | Vazia | `data_turno` |
| Sem data de contexto, com batida ou disputa identificável | Vazia | Dia identificado |
| Sem informação suficiente | Vazia | Vazio |

Esses resultados decorrem das duas funções reais. `app/chamados/catalogo/modulos.py:241-246`; `app/chamados/juizes.py:104-144`.

O catálogo inclusive documenta módulos cuja chave fica vazia deliberadamente porque o fato é identificado pela batida ou disputa. `app/chamados/catalogo/modulos.py:48-58`.

**Para preservar os leitores, conservar as definições nos endereços atuais.** Transferir a definição do catálogo para `juizes.py` pode criar dependência circular com `models.py` e quebra o dublê que extrai a função diretamente do catálogo. `app/chamados/juizes.py:13-16`; `app/chamados/models.py:5618-5620`; `app/chamados/tests/e3_v8_apoio.py:124-126`.

## 4. O tamanho real do acerto da guarda

Fiz a simulação em memória usando o próprio censo estático da Pirâmide, retirando os cinco nomes, incluindo os dois juízes e fazendo K4 delegar à consulta comum. `app/core/management/commands/gerar_diagrama.py:836,957-986,1004-1089`.

| Medida | Cópia atual | Proposta |
|---|---:|---:|
| Perguntas no registro | 108 | 105 |
| Autoridades distintas | 95 | 92 |
| Composições | 220 | 214 |
| Limites de arestas | 33 | 20 |
| Arestas efetivas | 253 | 234 |
| Ciclos | 0 | 0 |
| Pendentes das famílias | 237 | 237 |

Fonte da medida estática: `app/core/juizes.py:191,1517,1529,1658,2139`; `app/core/management/commands/gerar_diagrama.py:836-986`.

A guarda precisa de **19 novas composições, 25 retiradas, 14 limites retirados e um limite reexpresso**. O motivo é que, ao encontrar uma autoridade registrada, o censo para de atravessar seus auxiliares. `app/core/management/commands/gerar_diagrama.py:957-971`.

Acertos principais:

- `dia_do_fato` passa a concentrar suas seis ligações com a data declarada, vínculo, virada, correspondência de marcos, períodos do dia e vão da jornada. `app/chamados/juizes.py:119,136`; `app/ponto/turnos.py:2039,2060,2092`.
- Os leitores de `dia_do_fato` passam a declarar essa composição. Entre eles estão competência do chamado, pergunta viva, porta antiga, abertura, fabricação da disputa, silêncio por ausência e tarefa do dia. `app/chamados/juizes.py:303,1854,2685`; `app/chamados/models.py:1340`; `app/chamados/services/disputa_emissao.py:888`; `app/chamados/services/silencio_ausencia.py:64`.
- `cobranca_orfa` consulta `dia_do_fato(fortes=True)`. Mantém-se um limite identificado para essa ligação de camada 1 a 2, com seus dois sítios reais. Os cinco limites anteriores derivados desse caminho saem. `app/escala/services/regeneracao.py:138,151`; `app/core/juizes.py:2140,2158,2175,2307,2804`.
- `tarefa_do_dia` passa a declarar o novo veto humano. Quatro limites sobreviventes precisam perder os sítios que agora terminam nos novos juízes, nos pares abertura/vão, silêncio por ausência/vão, tarefa/F6 e tarefa/vão. `app/core/juizes.py:2209,2475,2602,2703`.

**Resultado da reconciliação em memória:** nenhuma declaração órfã, nenhuma diferença na catraca de arestas, nenhum ciclo e nenhuma incerteza nova. A suíte Django ainda não foi executada. `app/core/management/commands/gerar_diagrama.py:1004-1089,1200`.

Essa medida pertence à cópia lida. O construtor deverá repeti-la após os lotes anteriores, porque a árvore de entrada poderá mudar. `x_1_aval.txt:13` (anexo).

## 5. Brief para o construtor

**OBRA:** PIRAMIDE-DOS-JUIZES, lote 5.

**Escopo:** registro, composição, delegação de K4, selos e documentação derivada. Teto de 60 linhas de produto, 60 de teste, duas voltas, conforme `x_1_aval.txt:9,15` (anexo). [nao verificado]

### leitores:

```text
app/ponto/management/commands/processar_alertas_turno.py:118 — lembretes
app/ponto/management/commands/processar_alertas_avancados.py:63 — turno aberto
app/ponto/views.py:2341,2656 — resumo de atestados
app/chamados/views_resolver.py:70,564,631 — descrição da escala
app/colaboradores/services/calendario.py:142,240,253,993,1077 — veto e oferta de abono
app/ponto/services/veredito_celula.py:285,537,548,594,638 — validação dos atos
app/ponto/services/ausencia.py:1318,1322 — veto e tranca
app/ponto/services/flip_batida.py:48,92 — inversão de batida
app/ponto/services/justificativa.py:380,755 — justificativa
app/ponto/services/cartorio.py:1110 — ato na célula
app/ponto/services/declarar_dia.py:111 — declaração de dia
app/ponto/services/par_relampago_na_lista.py:339 — revisão de par
app/ponto/portas/celula.py:287,774 — portas da célula
app/ponto/views.py:1057,1158,1592,1704,3392 — painel e atos
app/ponto/services/fechamento.py:1932,2086,2132,2355,2453,2509 — tranca e veto
app/escala/folgas.py:147,309,451,533,885 — atos sobre folga
app/escala/management/commands/lavrar_foto_folgas.py:92 — lavratura
app/escala/services/furos_diarios.py:74 — recorte da tranca
app/escala/services/previsto_cego.py:134 — recorte da tranca
app/folha/services/gestao_fechamento.py:125 — oferta visual
app/chamados/services/tarefa_do_dia.py:635 — veto na tarefa
app/chamados/services/materializacao.py:905,960 — veto na materialização
app/colaboradores/services/pos_vinculo.py:74 — veto após vínculo
app/chamados/juizes.py:119,1180,1228,2614,2685 — data, tranca e competência
app/chamados/models.py:217,825,1147,1246,1340,1374,1452,2269,4062 — dia e tranca
app/chamados/signals.py:241 — dia do fato
app/chamados/reconciliador.py:46,1171 — dia do fato
app/chamados/canal.py:45 — dia do fato
app/chamados/services/fio.py:89,930 — dia do fio
app/chamados/services/disputa_vista.py:65 — dia no atendimento
app/chamados/services/disputa_emissao.py:236,844,888,1044,1238,1343 — duas datas
app/chamados/services/competencia_trancada.py:88,95,290 — tranca e dia
app/chamados/services/cobranca_folha.py:32 — data declarada
app/chamados/services/pergunta_no_app.py:177 — data declarada para aplicativo
app/chamados/rejuncao.py:83 — data declarada
app/chamados/services/silencio_ausencia.py:64 — dia do fato
app/chamados/services/celula_carimbada.py:57,92,151 — dia do fato
app/chamados/services/foto_e4b.py:275 — dia do fato
app/chamados/services/limbo_folgas.py:239,358 — dia do fato
app/chamados/services/resposta_tardia.py:41 — dia do fato
app/chamados/services/feriado_reavaliar.py:31 — dia do fato
app/chamados/services/vigia_loop.py:49 — dia do fato
app/chamados/services/materializacao.py:2489,2497 — dia do fato
app/escala/services/regeneracao.py:138,151 — dia forte
app/ponto/services/esmeril_espelho.py:228 — dia do fato
app/ponto/services/furos_vetados.py:105 — dia forte
app/ponto/services/cluster_espurio.py:70,116,258 — dia forte
app/ponto/services/cartorio.py:155 — dia forte
app/ponto/services/justificativa.py:26 — dia do fato
app/ponto/services/lastro.py:292,485 — dia do fato
app/ponto/services/faltas_de_hoje.py:65 — dia forte
app/ponto/services/cobertura.py:235 — data declarada
app/ponto/worklist.py:59 — dia do fato
app/ponto/management/commands/detectar_ausencias.py:409,567 — duas datas
app/ponto/management/commands/detectar_intervalo_ausente.py:131 — dia do fato
app/ponto/management/commands/reconciliar_grade.py:372 — dia do fato
app/ponto/management/commands/supra_juiz.py:172 — dia forte
app/ponto/management/commands/emitir_furo_retroativo.py:89 — dia forte
app/ponto/management/commands/reconciliar_fantasmas.py:177 — dia estruturado
app/ponto/management/commands/fechar_chamados_meio_periodo.py:65 — dia do fato
app/ponto/management/commands/mapa_divergencia.py:239,286 — duas datas
app/chamados/management/commands/auditar_invariantes_chamados.py:234,621,644,988,1373 — auditoria
app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:62 — dia do fato
app/chamados/management/commands/retratar_chamados_lei_cala.py:40 — dia do fato
app/api/views_mensageria.py:1464 — contador de famílias para o robô
app/core/mapa/contrato.py:158,182 — universo do selo
app/core/medida_turno_do_par.py:246,344 — medida do turno
bin/mao_unica.py:200,233 — classificação pela lista
bin/esmeril_turno_censo.py:201 — censo das autoridades de turno
app/config/crons.py:2182,2183,2309,2311 — cadastro próprio de prazos
```

As telas também leem a oferta pela grade e pelo formulário. `app/templates/colaboradores/partials/_calendario_grade.html:159,164`; `app/templates/ponto/partials/_veredito_dia.html:74`.

### escritores:

```text
app/core/juizes.py:111,191,1529,1658,2139 — registro, camadas, composições e limites
app/ponto/services/fechamento.py:1862 — única alteração funcional de produto
app/ponto/services/fechamento.py:1785,1817 — escritores existentes da tranca e reabertura
app/ponto/services/veredito_celula.py:496,654 — escritor existente do ato e ausência
app/chamados/models.py:1158,1197 — escritor existente do chamado
app/core/management/commands/gerar_diagrama.py:1538 — gerador dos derivados
bin/gerar_mapa_juizes.py:66 — gerador do mapa dos juízes
bin/gerar_cortes.py:23,24 — fonte e derivado dos cortes
```

Nenhum escritor novo é necessário. O modelo, o motor e as migrations ficam fora do diff. A consulta já existe e as portas atuais continuam gravando pelos mesmos caminhos. `app/ponto/services/fechamento.py:1785-1869`; `x_1_aval.txt:16` (anexo).

### decisoes:

- Os cinco saem da lista geral e preservam suas respostas e leitores. `app/core/juizes.py:258,261,294,769,1347`.
- Os dois prazos continuam registrados no cadastro de crons. `app/config/crons.py:2182-2183`.
- Competência com tranca viva responde `True` por `.exists()`, usando o mesmo filtro de K7. `app/ponto/services/fechamento.py:1849-1869`.
- Ato que toca competência com TXT verifica todas as trancas atingidas e preserva a recusa de holerite próprio, guarda e F6. `app/ponto/services/fechamento.py:2081-2115`.
- Data declarada responde pela chave do catálogo; dia do fato responde pela escada existente, com prioridade da célula. `app/chamados/catalogo/modulos.py:241`; `app/chamados/juizes.py:104`.
- O censo deve representar as ligações reais e conservar os limites existentes ainda pertinentes. `app/core/management/commands/gerar_diagrama.py:1004-1065`.

### Testes que cairão e acertos [nao verificado]

- `app/core/tests/test_piramide_dos_juizes.py:52` — cai se registro, camadas, composições e limites forem alterados pela metade.
- `app/core/tests/test_piramide_dos_juizes.py:65` — adaptar o ensaio de divisão de auxiliar para um limite sobrevivente, como `turno_aberto_de` → `vao_da_jornada`.
- `app/core/tests/test_piramide_dos_juizes.py:80` — substituir as três expectativas antigas de `cobranca_orfa` pelo limite pertinente ao dia do fato.
- `app/core/tests/test_piramide_dos_juizes.py:127` — retirar as duas expectativas de camada do abono e da descrição da escala.
- `app/escala/tests/test_contract_juiz_escala.py:164` — retirar a descrição da escala do dicionário esperado.
- `bin/tests/test_juiz_novo_tem_corte.sh:68,77` — registrar os cortes novos e retirar o resumo de atestados da base histórica.
- `app/core/tests/test_selo_diagrama_do_codigo.py:44` — regenerar `ARQUITETURA.mmd` e `MAPA.md`.
- `bin/tests/test_mapa_juizes.sh:53` — regenerar `MAPA-JUIZES.md`.

São vermelhos previstos por leitura e simulação, sem execução da suíte [nao verificado]. [nao verificado]

### RED e defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| K4 volta a consultar o modelo diretamente | Novo teste de delegação em `app/ponto/tests/test_marco_da_competencia.py:128` |
| K4 usa `ativo` como verdade ou faz consulta sem empresa | Novo teste de tranca viva, reabertura e número de consultas no mesmo arquivo | [nao verificado]
| Ato com TXT em uma competência deixa de conferir a outra | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1460-1497` |
| Sai uma composição necessária ou sobra um limite morto | `app/core/tests/test_piramide_dos_juizes.py:52` |
| Segunda chamada em uma ligação limitada | `app/core/tests/test_piramide_dos_juizes.py:65,323` |
| Surge ciclo entre autoridades | `app/core/tests/test_piramide_dos_juizes.py:159` |
| Célula perde prioridade sobre contexto | `app/chamados/tests/test_c5_regeneracao.py:32` |
| Data declarada deixa de respeitar a chave do catálogo | `app/chamados/tests/test_f4_catalogo.py:51` |

Adicionar um teste pequeno de presença das duas autoridades novas e ausência das cinco retiradas junto da guarda do registro. `app/core/tests/test_piramide_dos_juizes.py:42-63`.

### Estimativa contra o teto

| Arquivo | Linhas que entram |
|---|---:|
| `app/core/juizes.py` | 53–59 |
| `app/ponto/s

[truncado em 20000 de 25706 caracteres]

## 02/01 01:51 · sessao d325a22b13bf · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir o lote 3 com RED e conferir a vez de Uniformes | onde: app/ponto/management/commands/escalonar_chamados_supervisao.py:24

## 1. Os lugares que respondem hoje

| Lugar | Resposta de hoje | Resposta pela regra |
|---|---|---|
| `app/core/feriados.py:57` | Decide o alcance nacional, estadual e municipal. | Fica. É a fonte do feriado. |
| `app/colaboradores/models.py:1152` | Conta segunda a sexta, descontando feriados. | Mesmo número, perguntando a `dia_util` para cada data. |
| `app/colaboradores/services/uniformes.py:264` | Conta os dias úteis posteriores ao pedido. | Mesmo número, perguntando a `dia_util`. |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py:24` | Janela em UTC, sem descontar feriado. | Janela em Brasília, descontando feriados nacionais. |

### VT e VA

A conta do VT já foi curada quanto aos feriados. Os casos existentes devem continuar dando:

| Caso | Hoje | Depois |
|---|---:|---:|
| Setembro/2026 sem feriados | 22 | 22 |
| Com feriado nacional em 07/09 | 21 | 21 |
| Feriado no sábado | 22 | 22 |
| Dezembro/2026 com feriado municipal de Londrina, sem município informado | 23 | 23 |
| Mesmo mês, informando Londrina | 22 | 22 |

Fonte dos casos: `app/colaboradores/tests/test_dia_util_pelo_feriado.py:25-40`.

**O VA já tem sua própria conta no lote 1.** O valor mensal é multiplicado pelo número de colaboradores ativos da empresa. A quantidade de dias úteis não participa dessa multiplicação. Preserve `_custos_va`, inclusive o compartilhamento entre painel e detalhe financeiro. `app/inteligencia/views.py:83-88,181,476`.

O teste do lote 1 já fixa VA de R$ 200, VT de R$ 6,60 e total de R$ 206,60. `app/inteligencia/tests/test_piramide_lote1.py:70-82`.

### Uniformes

O dia do pedido é excluído. O dia final entra se for útil. O município é o do posto guardado no pedido. Entrega e recusa encerram a contagem. O vermelho começa quando os dias decorridos ultrapassam o prazo da peça. `app/colaboradores/services/uniformes.py:264-267,293-300` e `app/docs/CORTES.md:3866`.

Com pedido na sexta, 18/12/2026, feriado municipal dia 21 e nacional dia 22:

| Consulta | Hoje | Depois |
|---|---:|---:|
| Dia 18 | 0 | 0 |
| Domingo, dia 20 | 0 | 0 |
| Dia 25, no município | 3 | 3 |
| Dia 29, no município | 5 | 5 |
| Dia 23, sem município | 2 | 2 |

Fonte: `app/colaboradores/tests/test_uniformes.py:158-177`.

### Escalonamento N4

Considerando disputa elegível, aberta há pelo menos quatro horas e sem carimbo N4:

| Caso em Brasília | Hoje | Pela regra |
|---|---|---|
| Segunda, 05h | Escala | Espera |
| Segunda, 07h59 | Escala | Espera |
| Segunda, 08h | Escala | Escala |
| Segunda, 15h | Espera | Escala |
| Segunda, 16h | Espera | Escala |
| Segunda, 17h59 | Espera | Escala |
| Segunda, 18h | Espera | Espera |
| Sábado ou domingo | Espera | Espera |
| Feriado nacional, 12h | Escala | Espera |
| Feriado somente municipal ou estadual, 16h | Espera | Escala |

Fonte: `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-26,169-178`, `app/config/settings/base.py:95-97`, `app/docs/PENDENTES_RONALD.json:622-629` e `x_1_aval.txt:8` (anexo fornecido).

A primeira oportunidade após um feriado, conforme a frequência atual do cron, é às 08h02 do próximo dia útil, se a disputa continuar elegível. `app/config/crons.py:425`.

As perguntas sobre escala 5x2, repouso individual e início de férias têm regras próprias. Ficam fora deste lote. `app/escala/models.py:1113-1120`, `app/ferias/situacao.py:29-45`.

## 2. Como construir

Proposta de contrato para o novo juiz, baseada no carregamento já existente em `app/core/feriados.py:70-105`:

```python
def dia_util(data, municipio=None, *, feriados=None):
    return data.weekday() < 5 and (
        not eh_feriado(data, municipio)
        if feriados is None else data not in feriados
    )
```

O conjunto opcional contém as datas de feriado já apuradas para o lugar. Um conjunto vazio é válido.

- **Mês:** conservar `dias_uteis_do_mes` e seu carregamento único de feriados. Trocar o predicado do `sum`. `app/colaboradores/models.py:1152-1164`.
- **Uniforme:** conservar a função de intervalo e o parâmetro `carregados`. Trocar o predicado do `sum`. `app/colaboradores/services/uniformes.py:264-267,294-299`.
- **N4:** converter o instante dentro de `_em_janela_comercial`, pela zona padrão das configurações, e calcular a janela uma vez por execução do comando. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-26,34,53,169`; `app/config/settings/base.py:95`.

**Toca `models.py`? Sim**, duas ou três linhas da função comum. É possível preservar sua assinatura e todos os imports existentes. Nenhum campo de modelo precisa mudar. `app/colaboradores/models.py:1152-1164`.

Motor e migration ficam fora. Os cinco níveis continuam usando os mesmos limites e as mesmas portas de escrita. `app/chamados/catalogo/motor.py:78-80`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:97-194`.

## 3. Leitores, registros e selos

### Quem mais lê

| Leitor | Efeito |
|---|---|
| `app/colaboradores/views.py:2490-2499` | Tela de linhas de transporte e total estimado. |
| `app/inteligencia/views.py:176-182,458-480` | Painel e detalhes de VT e VA. |
| `app/colaboradores/views_uniformes.py:25,51,74-78,133` | Lista, filtro de atrasados, PDF e gaveta. |
| `app/colaboradores/services/uniformes.py:310-315` | Pílula vermelha ou azul de Uniformes. |
| `app/core/views_campo_uniformes.py:23` | Uniformes da gestão de campo. |
| `app/api/painel_do_app.py:55,90` | Ícone pessoal conta pedidos separados. A conta do prazo não entra nele. |
| `app/colaboradores/views_uniformes.py:250-255` | Meus pedidos usa `ler_meus`, que conserva estados e passos. |
| `app/api/views.py:2233-2258` | Benefícios no aplicativo lê valores gravados de `Beneficio`. |
| `app/relatorios/views.py:659-692` | Relatório consolidado lê esses valores gravados. |
| `app/colaboradores/views.py:2211-2238` | CSV de benefícios lê esses valores gravados. |
| `app/chamados/services/fila.py:145-181` | Contador de encaminhados ao DP lê `escalonado_em`, carimbo do N1. |
| `app/api/views_mensageria.py:690-705` | Robô recebe os números da fila de gestão. |
| `app/config/crons.py:684,825` | Alertas matinais de justificativas e disputas têm comandos próprios. |

**Arquivo compartilhado com outra obra:** `app/colaboradores/services/uniformes.py`. A obra UNIFORMES tem histórico próprio e saldo registrado. Confirmar a disponibilidade do arquivo antes de construir. `app/docs/BACKLOG.md:3142,3596`. Ocupação atual da vaga e do arquivo [nao verificado].

Há também um saldo separado sobre a entrega de push às contas de gestão. O N4 chama `push_dp`, cujo envio depende de o usuário possuir colaborador e assinatura ativa. O carimbo prova a passagem pelo comando, sem provar a entrega ao aparelho. `app/chamados/push_utils.py:11-27,64-86`, `app/docs/BACKLOG.md:3143`.

### O que se fecha

| Registro | Alteração |
|---|---|
| `app/core/juizes.py:328` | Registrar `_F9` em `JUIZES['feriado/prazo']`, apontando para `core/feriados.py::dia_util`. |
| `app/core/juizes.py:378` | Retirar `_F9`, “o que e dia util?”, de `SEM_JUIZ`. |
| `app/core/juizes.py:520` | Retirar o pendente do escalonamento. |
| `app/core/juizes.py:772` | Retirar o juiz `dias_uteis_decorridos` da família tela. |
| `app/core/juizes.py:1601,1644` | Registrar a camada 1 do novo juiz e retirar a classificação do uniforme. |
| `app/core/juizes.py:1656` | Declarar a composição de `dia_util` com `eh_feriado`, conforme o contrato proposto. |
| `app/docs/BACKLOG.md:3413` | Fechar FERI-11. |
| `app/docs/PENDENTES_RONALD.json:622-629` | Fechar `janela-comercial-pelo-feriado`, de 24/09, marcando `respondido` e a data do fechamento. |

O registro de 24/09 está hoje com `estado: sem-motivo` e `respondido_em: null`. Seu fechamento tem formato previsto em `bin/tests/test_avais_na_mesa.sh:24-35`.

Placar esperado:

- Feriado/prazo: autoridades **6 → 7**, perguntas sem juiz **2 → 1**, pendentes **11 → 10**. `app/core/juizes.py:322-329,375-378,500-520`.
- Tela: autoridades **14 → 13**. `app/core/juizes.py:756-776`.
- Total de autoridades declaradas permanece igual. `app/docs/MAPA-JUIZES.md:203-206`.

### Selos que caem ou precisam acompanhar

| Selo | Acerto |
|---|---|
| `app/ponto/tests/test_contract_juiz_feriado.py:32` | Cai. Trocar o número de perguntas sem juiz de 2 para 1. |
| `app/ponto/tests/test_contract_juiz_feriado.py:37` | Cai se a impressão antiga sumir e o pendente permanecer. |
| `app/ponto/tests/test_contract_juiz_feriado.py:82-86` | Preservar a leitura de `feriados_de` e ampliar a prova para exigir a delegação a `dia_util` nos três lugares. |
| `app/core/tests/test_piramide_dos_juizes.py:54-63` | Exige camada e composição coerentes. |
| `app/core/tests/test_piramide_dos_juizes.py:127-135` | Cai ao retirar o juiz do uniforme. Substituir sua asserção pela camada de `_F9`. |
| `bin/tests/test_juiz_novo_tem_corte.sh:52-68` | Exige o literal `corte Ronald: juiz dia_util nasce` em `CORTES.md`. |
| `app/core/tests/test_contract_fuso_uma_fonte.py:60-64` | Impede escrever outro fuso fixo no comando. |
| `app/core/tests/test_contract_feriado.py:47-70` | Impede consultar `Feriado.objects` fora do dono. |
| `bin/tests/test_mapa_juizes.sh:53` | Exige a nova autoridade no mapa. |
| `app/core/tests/test_selo_diagrama_do_codigo.py:44-57,167-176` | Exige os documentos derivados coerentes com o código. |

O corte literal está autorizado no anexo. Na cópia, encontrei sua referência no ADR, mas o literal do nascimento ainda precisa alcançar a fonte `CORTES.json` e o `CORTES.md` gerado. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-11`, `bin/gerar_cortes.py:23-24`, `app/docs/LEIS.md:69`.

O teto de pendentes da família já aceita sua redução. Não precisa mudar. `app/ponto/tests/test_contract_juiz_feriado.py:96-111`.

Os testes acima foram avaliados por leitura. Execução [nao verificado]. [nao verificado]

## 4. A medida

| Unidade | Mudança esperada pela regra |
|---|---|
| Dias úteis do mês | 0 de diferença |
| Valor estimado de VT e VA | R$ 0 de diferença |
| Prazo de uniforme | 0 dias de diferença |
| Caso de origem | 0 → 1 aviso N4 para uma disputa de um colaborador |

Fontes: `app/colaboradores/models.py:979-985,1152-1164`, `app/inteligencia/views.py:83-88`, `app/colaboradores/services/uniformes.py:264-267`, `x_1_aval.txt:5,19` (anexo fornecido).

Quantidade real de chamados, colaboradores e avisos afetados em produção [nao verificado].

### Sonda de produção proposta

A consulta mede os candidatos elegíveis do N4 em um mesmo instante, incluindo silêncio, idade, disputa aberta e ausência do carimbo N4. Reproduz o universo de `app/ponto/management/commands/escalonar_chamados_supervisao.py:44-59,90-91,169-178` e o limite de `app/chamados/catalogo/motor.py:79`.

```python
from datetime import timedelta
from django.db.models import Exists, OuterRef
from django.utils import timezone
from chamados.catalogo.motor import COBRANCA, ESCALONAMENTO_MIN_N3
from chamados.models import ChamadoColaborador, DisputaSupervisao
from core.feriados import eh_feriado

agora = timezone.now()
local = timezone.localtime(agora, timezone.get_default_timezone())
antes = agora.weekday() < 5 and 8 <= agora.hour < 18
depois = (
    local.weekday() < 5 and 8 <= local.hour < 18
    and not eh_feriado(local.date())
)

qs = ChamadoColaborador.objects.filter(
    area="supervisao",
    modulo_origem="disputa_supervisao",
    status_local__in=COBRANCA,
    criado_em__lte=agora - timedelta(minutes=ESCALONAMENTO_MIN_N3),
).exclude(silenciado_ate__gt=agora).filter(
    Exists(DisputaSupervisao.objects.filter(
        chamado_id=OuterRef("pk"), fechada_em__isnull=True
    ))
)

pessoas = [
    cid for cid, marca in qs.values_list(
        "colaborador_id", "contexto_json__escalado_n4_comercial"
    ) if not marca
]

print({
    "elegiveis": len(pessoas),
    "avisos_antes": len(pessoas) if antes else 0,
    "avisos_depois": len(pessoas) if depois else 0,
    "chamados_diferentes": len(pessoas) if antes != depois else 0,
    "colabs_diferentes": len(set(pessoas)) if antes != depois else 0,
})
```

Depois da construção, a sonda deve chamar a função real nova para obter `depois`. Só publica os agregados. A reconstrução histórica de avisos efetivamente entregues depende de dados indisponíveis nesta leitura. [nao verificado]

## 5. BRIEF para o construtor

**OBRA:** PIRAMIDE-DOS-JUIZES — lote 3. Teto de 35 linhas de produto e 70 de teste. Duas voltas. `x_1_aval.txt:15` (anexo fornecido). [nao verificado]

### leitores:

```text
app/colaboradores/models.py:979 — custo mensal de VT
app/colaboradores/models.py:1152 — calendário mensal
app/colaboradores/views.py:2492 — linhas de transporte
app/inteligencia/views.py:83 — VA mensal por ativos
app/inteligencia/views.py:176 — painel financeiro
app/inteligencia/views.py:458 — detalhe financeiro
app/colaboradores/services/uniformes.py:264 — prazo do uniforme
app/colaboradores/services/uniformes.py:283 — leitura em lote dos pedidos
app/colaboradores/services/uniformes.py:310 — pílula Uniformes
app/colaboradores/views_uniformes.py:51 — lista, histórico e PDF
app/core/views_campo_uniformes.py:23 — gestão de campo
app/ponto/management/commands/escalonar_chamados_supervisao.py:169 — N4
app/chamados/services/fila.py:181 — contador do N1
app/config/crons.py:425 — execução a cada cinco minutos
```

### escritores:

```text
app/core/feriados.py:70 — novo juiz apoiado no alcance existente
app/colaboradores/models.py:1152 — delegar o predicado mensal
app/colaboradores/services/uniformes.py:7 — retirar declaração antiga do juiz
app/colaboradores/services/uniformes.py:264 — delegar o predicado do intervalo
app/ponto/management/commands/escalonar_chamados_supervisao.py:24 — janela N4
app/ponto/management/commands/escalonar_chamados_supervisao.py:178 — manter porta do carimbo
app/core/juizes.py:328 — inscrição da nova autoridade
app/core/juizes.py:378 — baixa de SEM_JUIZ
app/core/juizes.py:520 — baixa de FERI-11
app/core/juizes.py:772 — saída do juiz do uniforme
app/core/juizes.py:1644 — acertar camada e composição
```

### decisoes:

- Segunda a sexta sem feriado aplicável dá verdadeiro. `x_1_aval.txt:8` (anexo fornecido).
- Sem município, apenas feriado nacional impede o dia útil. `app/core/feriados.py:101-105`.
- Um feriado no sábado não reduz a contagem de segunda a sexta. `app/colaboradores/tests/test_dia_util_pelo_feriado.py:31-33`.
- O mês inclui suas duas extremidades. `app/colaboradores/models.py:1162-1164`.
- O prazo de uniforme exclui o dia do pedido e inclui o dia final útil. `app/docs/CORTES.md:3866`.
- Entrega e recusa congelam a contagem no último passo. `app/colaboradores/services/uniformes.py:298-300`.
- Segunda às 16h de Brasília, disputa elegível de cinco horas, dispara N4. `x_1_aval.txt:5` (anexo fornecido).
- Feriado nacional suspende N4 até a próxima janela útil. `app/docs/PENDENTES_RONALD.json:624`.
- A conversão de fuso pertence à janela N4. `x_2_conferencia.md:20-35` (anexo fornecido).
- N1, N2, N3 e N5 conservam prazo, idade e carimbos. `app/ponto/management/commands/escalonar_chamados_supervisao.py:97-194`.

### RED e defeitos a plantar

Os nomes abaixo são propostas de testes, ainda por escrever. [nao verificado]

| Teste | Defeito que deve pegar | [nao verificado]
|---|---|
| Janela Brasília, incluindo 07h59, 08h, 17h59 e 18h. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24` | Restaurar UTC ou incluir 18h. |
| Feriado nacional suspende N4 e segunda útil libera. `app/ponto/management/commands/escalonar_chamados_supervisao.py:169` | Ignorar feriado nacional. |
| Feriado estadual ou municipal permite N4. `app/core/feriados.py:57` | Tratar todo feriado como nacional. |
| Duas disputas na mesma execução, um carregamento do feriado. `app/ponto/management/commands/escalonar_chamados_supervisao.py:53` | Consultar feriado por disputa. |
| N5 sai em feriado e os carimbos restantes conservam o instante original. `app/ponto/management/commands/escalonar_chamados_supervisao.py:185-194` | Aplicar a janela comercial aos outros níveis. |
| Mês com feriados e uma consulta ao período. `app/colaboradores/tests/test_dia_util_pelo_feriado.py:25-40` | Consultar feriado por dia ou descontar sábado. |
| Uniforme em intervalo de vários dias, com conjunto carregado vazio. `app/colaboradores/tests/test_uniformes.py:158` | Reconsultar feriados ou contar o dia do pedido. |
| Os três leitores efetivamente chamam `dia_util`. `app/ponto/tests/test_contract_juiz_feriado.py:82` | Restaurar qualquer uma das três decisões próprias. |
| Nova inscrição e retirada das antigas. `app/core/tests/test_piramide_dos_juizes.py:127` | Omitir camada, recriar juiz duplicado ou conservar a inscrição antiga. |

Preservar ainda os testes do lote 1, de uniformes, de SLA e da eleição da disputa do N3. `app/inteligencia/tests/test_piramide_lote1.py:70-100`, `app/colaboradores/tests/test_uniformes.py:294-317`, `app/chamados/tests/test_sla_pelo_juiz.py:78-96`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:570-590`.

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/core/feriados.py` | 6 | |
| `app/colaboradores/models.py` | 6 | |
| `app/colaboradores/services/uniformes.py` | 2 | |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py` | 7 | |
| `app/core/juizes.py` | 5 | |
| `app/ponto/tests/test_contract_juiz_feriado.py` | | 9 |
| `app/core/tests/test_piramide_dos_juizes.py` | | 1 |
| `app/colaboradores/tests/test_dia_util_pelo_feriado.py` | | 8 |
| `app/colaboradores/tests/test_uniformes.py` | | 7 |
| `app/chamados/tests/test_porta_chamado_ciclo.py` | | 42 |
| **Total estimado** | **26/35** | **67/70** |

Estimativa de construção [nao verificado]. A classe de teste do comando já oferece uma montagem de disputa aberta com idade controlada, aproveitável dentro do teto. `app/chamados/tests/test_porta_chamado_ciclo.py:439,469-484`.

Documentos do marco acompanham pelas fontes e geradores existentes: `CORTES.json`, `CORTES.md`, `PENDENTES_RONALD.json`, `MAPA-JUIZES.md`, `MAPA.md`, `ARQUITETURA.mmd` e `BACKLOG.md`. `app/docs/LEIS.md:134`, `bin/gerar_cortes.py:23-24`, `bin/gerar_mapa_juizes.py:66`, `bin/gerar_backlog.py:145`, `app/core/management/commands/gerar_diagrama.py:1551-1563`.

## 6. Perguntas de lei

**Nenhuma questão de lei pendente para este lote.**

- L-002 manda compartilhar a autoridade. `app/docs/LEIS.md:60`.
- L-011 exige o corte literal do novo juiz, já fornecido no aval. `app/docs/LEIS.md:69`.
- L-060 e L-101 permitem conservar o papel de alerta do comando. `app/docs/LEIS.md:96,129`, `app/config/crons.py:2404`.
- L-110 manda estabelecer os resultados esperados pela regra. `app/docs/LEIS.md:138`.
- O corte de Uniformes resolve início, término e alcance municipal do prazo. `app/docs/CORTES.md:3866`.
- O aval novo abre expressamente esta exceção à P4 fechada. `x_1_aval.txt:11` (anexo fornecido).

O lote é mão única. Segue com RED, defeitos plantados, verificador Codex, suíte do comboio e opus final com APROVA-DIFF. `CLAUDE.md:164-177`, `.claude/skills/codex-e-agentes/SKILL.md:27-35`.

**Aviso ao Ronald previsto para o pouso:** a janela do aviso comercial ao DP passa a funcionar das 8h às 18h de Brasília, em dias úteis nacionais. As contas de VT, VA e prazo de Uniformes conservam seus valores. Número real de pessoas atingidas e entrega dos pushes [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado nesta leitura. O hash informado não pôde ser conferido por Git, pois a cópia não contém o repositório. [nao verificado]

## 02/01 01:51 · sessao f53f3fc19e70 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: RED das oito delegações e medida na sombra | onde: app/folha/export.py:91

A unificação cabe no teto. Das nove consultas, oito já concordam na resposta de datas. A Folha pode passar a selecionar um registro antigo com data final anterior à inicial. Esse registro continua produzindo zero dias e zero minutos. `app/ponto/turnos.py:3027-3032`, `app/folha/export.py:91-123`.

Quantidade atual desses registros e impacto efetivo em produção [nao verificado].

## 1. Os nove lugares

A autoridade escolhida pelo aval é `_q_cobertura`, de `app/ponto/turnos.py:3027`.

### Tabela de hoje → depois

Cada célula mostra se a consulta seleciona a ausência, considerando satisfeitas suas condições de tipo, situação e colaborador.

- **Sim/Sim** significa que seleciona antes e depois.
- **Não/Sim** significa que passa a selecionar.
- Para as consultas de um dia, considere a janela `[dia, dia]`.
- No caso invertido, considere o início dentro da janela e o fim anterior ao começo dela.

| Lugar | Dia único dentro | Range fechado intersecta | Em aberto permitido | Invertido | Início = fim da janela | Fim = início da janela |
|---|---|---|---|---|---|---|
| `_q_cobertura`, `turnos.py:3027` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_do_periodo`, `turnos.py:2745` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencia_cobre`, `turnos.py:2760` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `afastamentos_no_dia`, `turnos.py:2973` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_sobrepostas`, `turnos.py:3075` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_vigentes`, `turnos.py:3629` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_na_janela`, `folha/export.py:75` | Sim/Sim | Sim/Sim | Sim/Sim | **Não/Sim** | Sim/Sim | Sim/Sim |
| `_ausencias_da_janela`, `precedencia.py:291` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `absenteismo`, `relatorios/views.py:190` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |

Referência comum para as nove respostas após a cura. `app/ponto/turnos.py:3027-3032`.

Uma ausência sem data final, de tipo que não admite duração indeterminada, cobre somente a data inicial. Se começou antes da janela, todas as nove a excluem. `app/ponto/turnos.py:3027-3032`.

### O que cada lugar guarda

| Lugar | Responsabilidade própria |
|---|---|
| `_q_cobertura` | Fornece o predicado de datas. Já é o juiz escolhido. `app/ponto/turnos.py:3027` |
| `ausencias_do_periodo` | Todas as ausências pelo efeito pedido. `app/ponto/turnos.py:2745` |
| `ausencia_cobre` | Uma vencedora, maior data inicial e maior PK. `app/ponto/turnos.py:2760-2781` |
| `afastamentos_no_dia` | Tipo INSS, efeito e universo de colaboradores. `app/ponto/turnos.py:2971-2998` |
| `ausencias_sobrepostas` | Não rejeitadas, exclusão dos PKs pedidos, ordem crescente por data e PK. `app/ponto/turnos.py:3094-3106` |
| `ausencias_vigentes` | Todos os estados, com filtro opcional por colaborador. `app/ponto/turnos.py:3644-3653` |
| `ausencias_na_janela` | Tipos solicitados, aprovadas, ordem por data. `app/folha/export.py:90-97` |
| `_ausencias_da_janela` | Colaboradores solicitados, não rejeitadas, ordem por data. `app/ponto/precedencia.py:291-299` |
| `absenteismo` | Aprovadas, mês civil, empresa, praça, agregação por pessoa e tipo, dias limitados até hoje. `app/relatorios/views.py:203-224` |

### O caso do dado antigo

Exemplo pela regra escolhida, com janela de 21/12 a 20/01.

| Ausência | Consulta antiga da Folha | Juiz | Dias efetivos |
|---|---|---|---|
| 25/12 a 20/12 | Exclui | Inclui | 0 |
| 25/12 a 22/12 | Inclui | Inclui | 0 |
| 25/12 a 25/12 | Inclui | Inclui | 1 |

`app/folha/export.py:91-97`, `app/ponto/turnos.py:3027-3032,3056-3072`.

**A distinção é importante.** O teste do robô exige expressamente que a seleção preserve o início de uma ausência invertida. O teste da Folha exige que sua expansão devolva zero dias. Os dois contratos estão escritos e devem permanecer. `app/chamados/tests/test_e3_c8b_sem_banco.py:363-380`, `app/folha/tests/test_r8_datas_invariantes.py:45-48`.

### Lugares já curados

- Cobertura individual e carga coletiva. `app/ponto/turnos.py:3022,3564`.
- Calculador de pontualidade. `app/ponto/calculador/pontualidade.py:27`.
- Carga de perguntas vivas do robô. `app/chamados/services/carga_pergunta_viva.py:100,105`.

Há ainda perguntas de datas fora das nove autorizadas, relativas a trilha de decisão, alteração de insumos e pré-seleção de candidatos. `app/ponto/services/dia_decidido.py:618`, `app/ponto/services/cartorio.py:414`, `app/ponto/services/vigia_ausencia_veredito.py:48`.

## 2. Arquivos de produto

A construção pode ficar em quatro arquivos.

| Arquivo | Mudança proposta |
|---|---|
| `app/ponto/turnos.py:2753` | Cinco funções passam a usar `_q_cobertura`. |
| `app/folha/export.py:87` | Importação local e delegação da consulta. |
| `app/ponto/precedencia.py:291` | Importação local e delegação da consulta. |
| `app/relatorios/views.py:202` | Importação local e delegação da consulta. |

**Dispensa mudança em `models.py`, motor e migration.** A validação de intervalo invertido já existe no `save` da ausência. O juiz de datas existente devolve um `Q` componível com o mesmo `QuerySet`. `app/ponto/models.py:935-942`, `app/ponto/turnos.py:3027-3032`.

Cada chamada mantém a avaliação atual de sua consulta. O catálogo de tipos em aberto permanece dinâmico, com o cache existente. `app/ponto/catalogo/ausencias.py:269-286,398-415,435-440`.

## 3. Leitores, selos e outras obras

O censo de leitores está no brief abaixo.

### Testes existentes [nao verificado]

| Teste | Contrato que protege | [nao verificado]
|---|---|
| `app/ponto/tests/test_ausencias_vigentes.py:54-74` | Vigência e filtro por colaborador. |
| `app/ponto/tests/test_ausencia_cobre_para.py:35-68` | Aprovação para Folha e suspensão da cobrança. |
| `app/ponto/tests/test_selo_b5s_desempate_ausencia.py:53-112` | Desempate por data e PK. |
| `app/ponto/tests/test_afastado_hoje.py:46-69` | Range aberto e afastamento. |
| `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:272-307` | Sobreposição nas duas pontas e veto por registro. |
| `app/ponto/tests/test_ausencia_coerencia.py:38-42` | Veto ao cadastro de intervalo invertido. |
| `app/folha/tests/test_r8_datas_invariantes.py:45-48` | Expansão vazia do intervalo invertido. |
| `app/ponto/tests/test_aus_espelho_2.py:47-50` | Absenteísmo pela expansão em dias. |
| `app/folha/tests/test_falta_coberta_por_abono.py:216,253` | Reuso de cobertura, consultas e absenteísmo. |
| `app/chamados/tests/test_e3_c8b_sem_banco.py:300-312,363-380` | Carga coletiva, custo e intervalo invertido. |
| `app/relatorios/tests/test_pdf_nao_calcula.py:35,116-119` | PDF como leitor. |

Nenhum teste existente identificado exige alteração de sua resposta esperada para a delegação proposta. A execução da suíte permanece [nao verificado]. [nao verificado]

A lista já declara `ausencia_cobre` e `cobertura_ausencia_periodo`. `_q_cobertura` continua como auxiliar comum, sem juiz novo na lista. `app/core/juizes.py:199-200,266`.

### Arquivo em possível conflito

- **`app/ponto/turnos.py`**, destinado também à obra DIA-DA-BATIDA-JUIZ-UNICO. O último estado localizado dessa obra diz congelada. `app/docs/CORTES.md:3525`, `app/docs/BACKLOG.md:1951`.
- **`app/folha/export.py`**, também relacionado à PILHA-DA-BATIDA-RECALCULO-INLINE. `app/docs/RELATO.md:2967`, `app/docs/BACKLOG.md:827`.

A posse atual desses arquivos por construtores está [nao verificado]. Vale a reserva pelo arquivo em comum. `.claude/skills/raias-e-pouso/SKILL.md:36-38`.

## 4. Medida

| Número | Resultado esperado pela leitura | Produção |
|---|---|---|
| Registros adicionais na consulta da Folha | Somente invertidas iniciadas na janela e terminadas antes dela. `app/folha/export.py:91-97` | [nao verificado] |
| Pessoas com diferença de dias de ausência | Zero. `app/ponto/turnos.py:3056-3072` | [nao verificado] |
| Minutos de falta diferentes | Zero. `app/folha/export.py:117-128,161-172` | [nao verificado] |
| Dias descontados ou abonados diferentes | Zero. `app/folha/export.py:230-269` | [nao verificado] |
| TXT e retidos diferentes | Meta zero. `app/folha/management/commands/simular_folha.py:163-230` | [nao verificado] |
| Total de ausências invertidas | Contar. `app/ponto/models.py:936` | [nao verificado] |

### Consulta de leitura para produção

Proposta em ORM Django, dentro do tenant. Usa os limites reais das competências de cada empresa e retorna somente contadores. `app/ponto/janelas.py:66-84`, `app/ponto/services/fechamento.py:1910-1943`.

```python
from collections import Counter
from django.db.models import F, Q
from django.utils import timezone
from colaboradores.models import Empresa
from ponto.models import Ausencia, FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.turnos import _q_cobertura, dias_da_ausencia
from ponto.services.fechamento import (
    GUARDA_COMPETENCIA, marcos_da_competencia,
)
from ponto.services.he_pendente_lavrado import competencias_a_lavrar

invertidas = Ausencia.objects.filter(data_fim__lt=F('data'))
print("invertidas", invertidas.count())
print("pessoas", invertidas.order_by()
      .values('colaborador_id').distinct().count())

def dias(qs, ini, fim):
    return Counter(
        (cid, dia, tipo)
        for cid, tipo, inicio, final in qs.order_by().values_list(
            'colaborador_id', 'tipo', 'data', 'data_fim')
        for dia in dias_da_ausencia(tipo, inicio, final, ini, fim)
    )

registros_novos, pessoas_novas = set(), set()

for emp in Empresa.objects.filter(ativa=True):
    comps = set(competencias_a_lavrar(emp, timezone.localdate()))
    comps.update(FechamentoMensal.objects.filter(
        colaborador__empresa_id=emp.pk
    ).order_by().values_list('mes', 'ano').distinct())

    for mes, ano in sorted(comps):
        m = marcos_da_competencia(emp.pk, mes, ano)
        if ((mes, ano) in GUARDA_COMPETENCIA or m['exportada']
                or m['trancada'] or m['holerite_publicado']):
            continue

        ini, fim = janela_fechamento(mes, ano, emp)
        base = Ausencia.objects.filter(
            colaborador__empresa_id=emp.pk, status='aprovada')

        velho = Q(data__lte=fim) & (
            Q(data_fim__gte=ini)
            | Q(data_fim__isnull=True, data__gte=ini)
            | Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)
        )
        novo = _q_cobertura(ini, fim)
        extras = base.filter(novo).exclude(velho).order_by()

        pares = list(extras.values_list('pk', 'colaborador_id'))
        registros_novos.update(pk for pk, cid in pares)
        pessoas_novas.update(cid for pk, cid in pares)

        a = dias(base.filter(velho), ini, fim)
        b = dias(base.filter(novo), ini, fim)
        delta = (a - b) + (b - a)

        print(emp.pk, mes, ano,
              "registros adicionais", len(pares),
              "pessoas adicionais", len({cid for pk, cid in pares}),
              "dias antes/depois", sum(a.values()), sum(b.values()),
              "dias diferentes", sum(delta.values()),
              "pessoas com dias diferentes",
              len({k[0] for k in delta}))

print("total registros adicionais", len(registros_novos))
print("total pessoas adicionais", len(pessoas_novas))
```

A consulta reproduz a seleção anterior e a compara com o juiz existente. O universo usa as competências mantidas vivas e as existentes no fechamento. Competências abertas sem registro fora desse universo [nao verificado]. `app/folha/export.py:91-97`, `app/ponto/services/he_pendente_lavrado.py:330-345`.

### Prova na sombra

Na mesma fotografia do banco e no mesmo instante, rodar as duas revisões.

1. Comparar os dias por pessoa, tipo e multiplicidade usando as funções reais da Folha. `app/folha/export.py:230-269`.
2. Comparar cobertura vencedora por dia, inclusive para cobrança e Folha, e a lista de ausências inteiras. `app/ponto/turnos.py:2733-2742,2961-2964,3001-3024`.
3. Derivar a Folha com `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, agora=instante)`, para cada competência aberta. `app/ponto/services/fechamento.py:654-680`.
4. Comparar todas as linhas do TXT, incluindo multiplicidade, e os retidos com motivo, horas e prontidão. Publicar contadores e hashes. `app/folha/management/commands/simular_folha.py:65-92,124-155,163-230`.

O modo `instantaneo` existente mede a competência corrente. A sonda precisa repetir essa mesma leitura nas demais competências abertas. `app/folha/management/commands/simular_folha.py:95-100`.

## 5. Brief para o construtor

```text
leitores:
app/ponto/turnos.py:3022 — cobertura individual
app/ponto/turnos.py:3119 — sobreposição singular
app/ponto/turnos.py:3564 — cobertura coletiva
app/ponto/turnos.py:3625 — mesa de ausências do DP
app/ponto/views.py:1698,2243 — telas de ausência
app/colaboradores/views.py:3278 — tela de afastados
app/colaboradores/services/calendario.py:767,815 — calendário
app/colaboradores/services/situacao_exibida.py:49,66 — situação exibida
app/inteligencia/views.py:126,528 — painéis
app/relatorios/views.py:214,468 — absenteísmo e afastados
app/relatorios/cartao_pela_celula.py:146,335 — cartão
app/ponto/services/espelho.py:616,622 — espelho
app/folha/services/rescisao.py:142,163 — rescisão
app/folha/services/rescisao_txt.py:145 — TXT da rescisão
app/folha/export.py:156,230,239 — parcelas e dias da Folha
app/ponto/services/fechamento.py:891,933,1181 — fechamento
app/ponto/calculador/pontualidade.py:27,60 — cálculo
app/ponto/services/credito_parcial.py:28 — crédito parcial
app/ponto/services/efeito_ausencia.py:47 — efeito financeiro
app/api/views.py:1577 — aplicativo
app/api/views_mensageria.py:754,1049,1262 — robô
app/chamados/services/carga_pergunta_viva.py:100,105 — lote do robô
app/chamados/juizes.py:566,2074 — cobrança
app/chamados/services/materializacao.py:83,1375,1401 — materialização
app/chamados/services/silencio_ausencia.py:67 — silêncio
app/chamados/services/vigia_fio.py:270 — vigia
app/ponto/services/ausencia.py:578,625,818,1326 — portas
app/ponto/services/checar_ausencia.py:41 — conflito
app/ponto/services/veredito_celula.py:667 — veredito
app/ponto/portas/celula.py:1076 — ato humano
app/ponto/services/cartorio.py:1612 — cartório
app/ponto/precedencia.py:323,350,561 — fatos e veto
app/escala/servico_jornada.py:347 — jornada
app/escala/services/previsto_cego.py:146 — previsto
app/ponto/management/commands/detectar_ausencias.py:843 — cron
app/ponto/management/commands/processar_alertas_turno.py:97 — cron
app/ponto/management/commands/processar_alertas_avancados.py:123 — cron
app/ponto/management/commands/reconciliar_grade.py:400 — cron da manhã
app/ponto/management/commands/vigia_b5_ausencia.py:68 — vigia da manhã
app/chamados/management/commands/auditar_invariantes_chamados.py:165,654,671,1499 — auditoria
app/config/crons.py:418,529,697,743,608 — agenda dos comandos
app/core/juizes.py:199,200,266 — declaração dos juízes
app/core/tests/test_piramide_dos_juizes.py:45 — guarda
app/docs/MAPA-JUIZES.md:63 — documentação
app/docs/RELATORIOS-PLANO.md:51,71 — relatório de afastados

escritores:
app/ponto/turnos.py:2745,2760,2973,3075,3629 — delegar ao Q
app/folha/export.py:75 — delegar ao Q
app/ponto/precedencia.py:291 — delegar ao Q
app/relatorios/views.py:190 — delegar ao Q
app/ponto/tests/test_ausencias_vigentes.py:74 — matriz e delegação
app/folha/tests/test_r8_datas_invariantes.py:45 — proteção do legado
app/folha/tests/test_falta_coberta_por_abono.py:253 — delegação da tela
```

### decisoes:

- Dia único sem fim, de tipo sem duração indeterminada, ocupa sua data inicial. `app/ponto/turnos.py:3027-3032`.
- Range fechado toca o período nas duas bordas, inclusive. `app/ponto/turnos.py:3031`.
- Range aberto toca os dias posteriores ao início quando o tipo autoriza. `app/ponto/catalogo/ausencias.py:435-440`.
- Intervalo invertido iniciado na janela entra na seleção e expande para zero dias. `app/ponto/turnos.py:3027-3032,3056-3072`.
- Ausência aguardando decisão suspende a cobrança e só cobre a Folha quando aprovada. `app/ponto/turnos.py:2733-2742`.
- Havendo empate de cobertura, vence o maior par `(data, pk)`. `app/ponto/turnos.py:2770-2781`.
- Sobreposição devolve todas as linhas válidas, respeitando as exclusões pedidas. `app/ponto/turnos.py:3094-3106`.
- Absenteísmo conserva as ocorrências e os dias por tipo, inclusive atraso e saída antecipada. `app/relatorios/views.py:214-224`, `app/docs/CORTES.md:4215`.

### Testes vermelhos a construir primeiro [nao verificado]

- **RED 1:** substituir `_q_cobertura` em teste por `Q(pk__in=[])` e exigir que todos os sete leitores de consultas devolvam vazio, provando a delegação. `app/ponto/turnos.py:3027`, `app/folha/export.py:75`, `app/ponto/precedencia.py:291`.
- **RED 2:** fazer o mesmo pela rota de absenteísmo com uma ausência aprovada na janela e exigir relatório vazio. `app/relatorios/views.py:190-224`.
- **RED 3:** cadastrar intervalo válido em banco de teste e simular legado invertido por `QuerySet.update`; exigir que a Folha selecione o registro e devolva zero dias e zero minutos. `app/folha/export.py:91-128`.

Acrescentar à matriz os seis casos de datas, dois controles externos à janela, aberto de tipo proibido, estados, tipo INSS e desempate. `app/ponto/turnos.py:2733-2781,2971-2998,3027-3032`.

### Defeitos a plantar

| Defeito | Teste que pega | [nao verificado]
|---|---|
| Restaurar a consulta própria de qualquer dos oito leitores | RED 1 ou RED 2 |
| Restaurar a seleção antiga da Folha | RED 3 |
| Trocar uma borda inclusiva por exclusiva | Matriz de datas |
| Tratar qualquer ausência sem fim como aberta | `test_ausencias_vigentes.py:67` |
| Excluir o início de uma ausência invertida | `test_e3_c8b_sem_banco.py:363` |
| Dar um dia de Folha à ausência invertida | `test_r8_datas_invariantes.py:45` |
| Permitir pendente na Folha | `test_ausencia_cobre_para.py:35` |
| Inverter o desempate | `test_selo_b5s_desempate_ausencia.py:90` |
| Perder uma ponta de sobreposição | `test_bo_atestado_range_absolve_tudo.py:283` |
| Aumentar consultas por dia ou pessoa | `test_falta_coberta_por_abono.py:216`, `test_e3_c8b_sem_banco.py:300` |

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/turnos.py` | 10 | |
| `app/folha/export.py` | 5 | |
| `app/ponto/precedencia.py` | 3 | |
| `app/relatorios/views.py` | 3 | |
| `app/ponto/tests/test_ausencias_vigentes.py` | | 60 |
| `app/folha/tests/test_r8_datas_invariantes.py` | | 10 |
| `app/folha/tests/test_falta_coberta_por_abono.py` | | 15 |
| **Estimativa** | **21/40** | **85/90** |

Estimativa de construção [nao verificado].

Duas voltas. RED antes, defeitos plantados, guarda da pirâmide, verificador, suíte do comboio e leitura final no opus. `CLAUDE.md:22-23,39-45`, `.claude/skills/cura-e-selos/SKILL.md:13-19,50-54`, `bin/mao_unica.py:25-28`.

## 6. Perguntas de lei

**Nenhuma pergunta de lei impede este lote.** O aval escolheu o predicado, e os testes existentes respondem ao caso do intervalo invertido. `app/chamados/tests/test_e3_c8b_sem_banco.py:363-380`, `app/folha/tests/test_r8_datas_invariantes.py:45-48`.

Li L-089, L-092, L-110, L-114 e L-117, os cortes FALTA-COM-ABONO e PARCIAL-NAO-E-DIA, e a decisão de composição da pirâmide. `app/docs/LEIS.md:123,127,138,140,159`, `app/docs/CORTES.md:3383-3387,4214-4217`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:43-48`.

Se a sombra mostrar mudança em direito, cobrança, folha ou valor, o aval fornecido exige segurar o lote. `CLAUDE.md:29-32`.

**Limites desta leitura:** o arquivo físico `x_1_aval.txt` não foi localizado, usei o anexo fornecido. O hash Git e os números de produção permanecem [nao verificado]. Um auxiliar relatou duas janelas de leitura acima da dieta, de 173 e 146 linhas, cujos arquivos exatos estão [nao v

[truncado em 20000 de 20054 caracteres]

## 02/01 01:49 · sessao 985ea41c896e · - · - · origem=Ronald (tmux)

As cinco funções podem sair do registro mantendo seus leitores e resultados. A guarda exige limpar cinco camadas, dez composições e o limite de `tarefa_do_dia` para `abono_oferecido_no_dia`. `app/core/juizes.py:1556-1557,1575,1643,1645,1701-1704,2089-2112,2690-2702`.

- A lista histórica perde apenas `resumo_atestados`. `bin/tests/juizes_antes_da_trava.txt:43`.
- Os dois prazos preservam seus cadastros e o selo que verifica delegação dos crons. `app/config/crons.py:2182-2183,2308-2311`; `bin/tests/test_papel_prazo_nao_deriva.sh:260-266,335-341`.
- O teste de composição e os espelhos fixos precisam acompanhar a retirada. `app/core/tests/test_piramide_dos_juizes.py:52-61,127-135`; `app/escala/tests/test_contract_juiz_escala.py:164-169`.
- A declaração de `dia_do_fato` também exige adaptar o teste de três limites de `cobranca_orfa` e o teste de divisão intermediária. `app/core/tests/test_piramide_dos_juizes.py:65-91`.
- Os selos de mapa e arquitetura exigem regeneração documental. `app/core/tests/test_selo_diagrama_do_codigo.py:44-47`; `bin/tests/test_mapa_juizes.sh:53`.
- Medida estrutural atual feita em memória: 108 perguntas, 95 autoridades, 106 classificações, 220 composições, 33 limites e 237 pendentes. A retirada de cinco funções e declaração de duas produz 105 perguntas e 92 autoridades. `app/core/juizes.py:191,1538,1658,2139`.

Nenhum arquivo foi alterado. Os testes de execução não foram rodados, pois Django não está disponível na cópia. [nao verificado]

## 02/01 01:48 · sessao f2726aeca714 · - · - · origem=Ronald (tmux)

**Datas do chamado**

- A data declarada é lida por `data_do_chamado`, em `app/chamados/catalogo/modulos.py:241-246`. Retorna o valor bruto da chave declarada no catálogo.
- O dia do fato é decidido por `dia_do_fato`, em `app/chamados/juizes.py:92-144`. A prioridade é célula, chave declarada, `data_turno`, batida, disputa e carimbo fraco.
- As duas perguntas são legítimas. Uma célula pode identificar o dia mesmo sem data declarada. Se ambas respondem datas diferentes, prevalece a célula para a pergunta sobre o fato. `app/chamados/juizes.py:104-144`.
- O registro contém apenas a primeira, com pergunta ambígua. `app/core/juizes.py:111,301`.
- A inclusão de `dia_do_fato` requer corte registrado. A frase exigida não foi encontrada na cópia. `app/docs/LEIS.md:69`, `bin/tests/test_juiz_novo_tem_corte.sh:40-76`.

**Residência das funções**

Preservar a definição do catálogo mantém os leitores atuais. Se for indispensável disponibilizar também o nome em `chamados/juizes.py`, pode-se exportá-lo dali por import do catálogo. O registro deve identificar a definição efetiva, pois a guarda não considera import uma definição. `app/core/management/commands/gerar_diagrama.py:1238-1250`.

Mover a definição e importá-la de volta pelo catálogo cria dependência antecipada de Django e risco de circularidade entre `juizes.py` e `models.py`. `app/chamados/juizes.py:13-16`, `app/chamados/models.py:5618-5620`. Também quebra o dublê que extrai a definição por AST do catálogo. `app/chamados/tests/e3_v8_apoio.py:124-126`, `app/chamados/tests/e4_apoio.py:14-20`.

**Medida**

Consultar `ChamadoColaborador.objects.filter(status_local__in=VIVOS)` e chamar as duas funções reais. Normalizar a data declarada com `date.fromisoformat(str(raw)[:10])`. Contar iguais, diferentes, somente declarada, somente fato e ambas ausentes. Abrir a causa por célula, data de contexto, batida, disputa, carimbo fraco ou declaração inválida. Reportar apenas contagens e quantidade distinta de colaboradores, sem identificadores. `app/chamados/catalogo/motor.py:24`, `app/chamados/models.py:50-67`, `app/chamados/juizes.py:104-144`, `app/docs/LEIS.md:61`.

Números de produção [nao verificado].

**Obra concorrente**

O documento registra uma cópia da CENTRAL-DE-ACAO-LISTA com `juizes.py` e `resolver_caso.py` alterados em `app/docs/RELATO.md:27357`. Ocupação atual [nao verificado].

**Limitação da leitura**

Uma janela inicial de 180 linhas de `app/chamados/juizes.py` excedeu a dieta solicitada. Não reli essa janela. Nenhum arquivo foi alterado.

## 02/01 01:48 · sessao 612ac9a2ff52 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED, mutantes e suíte | onde: app/templates/colaboradores/calendario_partial.html:42

Cura entregue na cópia, sem commit. [nao verificado]

**Decisões**

- **V-1 e V-2:** seis botões `type="button"`, sem `href`, com os atributos HTMX, classes e textos preservados. `app/templates/colaboradores/calendario_partial.html:42`
- **V-3:** Mês com 30 dias, Competência com 31, uma batida em 08/09 e resumo completo com valores esperados explícitos. `app/colaboradores/tests/test_cal_competencia_nucleo.py:110`
- **V-4:** textos das duas setas conferidos em Quinzena, Semana, Mês e Competência. `app/colaboradores/tests/test_smoke_calendario_periodo.py:67`
- **V-5:** seletores adaptados. `app/colaboradores/tests/test_calendario_na_gaveta.py:98`, `app/colaboradores/tests/test_ui_cal_competencia.py:79`, `app/folha/tests/test_smoke_gestao_folha.py:761`
- **V-6:** espera pela borda direita da gaveta incorporada. `app/colaboradores/tests/test_smoke_calendario_periodo.py:38`

Nenhuma alteração fora da lista foi necessária. A ordem dos atributos de Competência preserva inclusive o trecho literal do mutante existente. `app/chamados/tests/e3_r3_c14_mutantes.py:31`, `app/templates/colaboradores/calendario_partial.html:63`

**Tetos** — `git diff --numstat 19fbde40368a19c085a501707eda646cf5a7c11f`

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 71 | 120 |
| Testes | 180 | 180 | [nao verificado]

**Cinco defeitos a plantar**

| Trecho literal e troca | Teste que deve matar | [nao verificado]
|---|---|
| Restaurar `<a href="…">Quinzena</a>` no controle da Quinzena. `calendario_partial.html:56` | `test_botao_do_meio_nao_abre_fragmento` |
| Trocar `<button type="button" class="hx-btn"` por `<button class="hx-btn"` na seta anterior. `calendario_partial.html:42` | `test_caso_de_origem_por_mouse_e_teclado_nas_duas_cascas` |
| Trocar `data_ini, data_fim = _comp_ini, _comp_fim` pela janela do mês civil. `calendario.py:437` | `test_mes_e_competencia_conservam_dias_e_numeros_da_janela` |
| Trocar `'abertos': sum(1 for d in dias if d['status'] == 'aberto'),` por `'abertos': 0,`. `calendario.py:1121` | Mesmo teste de núcleo | [nao verificado]
| Trocar `rotulo=f'{destino:%d/%m/%Y}'` por `rotulo=f'{destino:%m/%d/%Y}'`. `calendario.py:1064` | Teste de navegador, conferência dos textos das setas | [nao verificado]

Inspeção estática e sintaxe Python conferidas. Execução da suíte, RED, mutantes e valores na base anterior pela sessão **[nao verificado]**. [nao verificado]

## 02/01 01:48 · sessao a52ea0d8782b · - · - · origem=Ronald (tmux)

**Tranca:** a duplicação está em `app/ponto/services/fechamento.py:1862-1869`. K4 pode conservar o retorno antecipado sem empresa e usar `return tranca_viva(empresa_id, mes, ano).exists()`. K7 já usa `.first()`, devolvendo objeto ou `None` (`app/ponto/services/fechamento.py:1849-1860`). Zero consultas sem empresa, uma com empresa, mesmo filtro e nenhum import novo. O campo determinante é `reaberto_em` (`app/ponto/models.py:982-1008`).

**Ato humano:** a autoridade já funciona e tem leitores. Declarar em camada 2, com cinco composições efetivas: K4, K9, K10, F6 e `janela_atual`. O censo em memória confirmou ausência de ciclo e incertezas novas. A declaração faz o censo parar nesta autoridade, exigindo redistribuição das composições antigas e ajuste do limite tarefa→F6 (`app/core/management/commands/gerar_diagrama.py:957-971`; `app/core/juizes.py:2210-2235`).

A tranca sem TXT no ato não barra, holerite próprio publicado sempre barra, TXT em qualquer competência tocada exige consultar todas as trancas, e F6 só é dispensada na competência com TXT. O memo conserva fontes por competência, sem agregar a resposta final (`app/ponto/services/fechamento.py:2048-2115`). Testes existentes provam virada, guarda, holerite e memo (`app/ponto/tests/test_dia_causa_e_guarda.py:82-118`; `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1460-1497`).

RED proposto em `app/ponto/tests/test_marco_da_competencia.py`, junto dos casos de `:37-49,120-134`. Mock da consulta comum exige `.exists()` em K4 e `.first()` em K7. Teste real exige 1 consulta com empresa, 0 sem empresa e distingue tranca viva e reaberta pelo carimbo. Mutações correspondentes são reintroduzir filtro duplicado, consultar pela linha inteira e trocar `reaberto_em` por `ativo`.

O selo O44 continua protegendo seus próprios leitores por AST (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360-408,435-480`). O mapa e o diagrama deverão ser regenerados (`app/core/tests/test_selo_diagrama_do_codigo.py:43-47`). A L-011 exige o corte literal de nascimento em `CORTES.md` (`app/docs/LEIS.md:69`), cujo registro novo não foi encontrado na cópia.

Arquivo concorrente a conferir antes de abrir o construtor é `app/ponto/services/fechamento.py`, com três lugares destinados à O280 (`app/docs/CORTES.md:3750`; `app/docs/BACKLOG.md:1785`). Nenhum arquivo foi alterado.

## 02/01 01:47 · sessao 885a9f0919b0 · - · - · origem=Ronald (tmux)

- A unificação já está autorizada pelo aval. O ADR confirma composição direta sem recalcular e sem ciclos. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:43–48`.
- Mão única, pelo caminho dos arquivos. `bin/mao_unica.py:25–28`. Exige RED, mutantes, suíte, verificador e opus final. `CLAUDE.md:22–23`, `.claude/skills/cura-e-selos/SKILL.md:13–19,50–54`.
- Possível conflito em `app/ponto/turnos.py`, explicitamente destinado à DIA-DA-BATIDA-JUIZ-UNICO em `app/docs/CORTES.md:3525`. A última situação documentada é congelada. `app/docs/BACKLOG.md:1951`. Reserva atual [nao verificado].
- A obra PILHA-DA-BATIDA-RECALCULO-INLINE também estudou `app/folha/export.py::travar_entrega`, com fila guardada e medida em curso. `app/docs/RELATO.md:2967`, `app/docs/BACKLOG.md:827`. Reserva atual [nao verificado].
- O absenteísmo conserva o mês civil, cuja divergência da L-090 já está registrada. `app/docs/LEIS.md:186`. Conserva também atrasos e saídas antecipadas no relatório por tipo. `app/docs/CORTES.md:4214–4217`.
- Manter o conjunto dinâmico de tipos em aberto e o desempate por data e PK. `app/ponto/catalogo/ausencias.py:435–440,469`, `app/docs/CORTES.md:3383–3387`.
- Nenhuma pergunta de lei para a unificação das nove consultas. O modelo veta intervalo invertido e a expansão atual produz zero dias para ele. `app/ponto/models.py:935–942`, `app/ponto/turnos.py:3061–3072`. Eventual alteração de folha, direito ou cobrança encontrada na sombra impede o pouso pelo aval fornecido. `CLAUDE.md:29–32,39–45,197–207`.

## 02/01 01:47 · sessao f7742df0d074 · - · - · origem=Ronald (tmux)

O juiz deve conservar o início de uma ausência com range invertido na seleção, inclusive para cobranças. O teste de C6 exige isso expressamente. A expansão para a Folha continua vazia, conforme outro teste existente. Nenhum desses testes deve mudar. `app/chamados/tests/test_e3_c8b_sem_banco.py:363-380`, `app/folha/tests/test_r8_datas_invariantes.py:45-48`.

A única diferença de seleção identificada está em `ausencias_na_janela`, da Folha. Um registro invertido iniciado dentro da janela poderá entrar na consulta, mas não produzirá dias nem parcelas de minutos. `app/folha/export.py:91-95,117-123,161,230-232`.

O censo dos leitores, comandos, testes e possível conflito com a obra DIA-DA-BATIDA-JUIZ-UNICO foi encaminhado ao agente principal. `app/docs/CORTES.md:3525`.

Resultados de testes e quantidade atual de registros invertidos em produção [nao verificado]. [nao verificado]

## 02/01 01:46 · sessao b3311a0194d4 · - · - · origem=Ronald (tmux)

A mudança possível é de conjunto de registros na Folha, nas ausências com `data_fim < ini <= data <= fim`. A regra compartilhada inclui o registro, mas `dias_da_ausencia` devolve zero dias e `_rateio_por_dia` devolve zero parcelas. Os efeitos previstos para dias e minutos permanecem iguais. `app/folha/export.py:91-128`, `app/ponto/turnos.py:3027-3032,3056-3072`.

A medida real deve contar registros invertidos, pessoas distintas, diferença de consultas, dias por pessoa, multiplicidade por tipo, TXT e retidos. Em produção, todos esses números são [nao verificado].

- Usar as janelas por empresa de `app/ponto/janelas.py:66-84`.
- Delimitar competências abertas conforme `.claude/skills/dinheiro-e-exportacao/SKILL.md:29-35` e `app/ponto/services/fechamento.py:1910-1943`.
- Repetir na mesma sombra, antes e depois, o método somente leitura de `app/folha/management/commands/simular_folha.py:120-155`, incluindo a comparação de retidos de `app/folha/management/commands/simular_folha.py:163-230`.

A consulta ORM e os casos adicionais fora do lote foram enviados ao agente principal. Nenhum arquivo foi alterado.

## 02/01 01:45 · sessao bfe86245da3d · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/colaboradores/tests/test_editar_no_modelo.py:77

Diff entregue na cópia, sem commit. [nao verificado]

### Decisões implementadas

| Decisão | Entrega | Onde |
|---|---|---|
| E-1 | Nome em `h1`, situação ao lado e Voltar | `editar.html:5-14` |
| E-2 | Campos com `hx-campo-filtro` e largura integral | `editar.html:43-174` |
| E-3 | Quadros brancos com a moldura da casa | `hasner-ponto.css:502` |
| E-4 | Quatro cores dos botões e confirmações preservadas | `editar.html:259,266,291`, `hasner-ponto.css:504` |
| E-5 | `badge-info` em azul claro | `hasner-ponto.css:599` |
| E-6 | T1 a T5 implementados | Trechos abaixo |
| E-7 | Separação dos trechos para os commits da sessão | Trechos abaixo | [nao verificado]
| E-8 | Escopo de gravação e direitos preservado | `views.py:1585-1626` |
| E-9 | Grade, campos, atributos e ações conferidos contra a BASE | `editar.html:21-295`. Resultado visual no celular [nao verificado] |

### Tetos

Linhas entrantes, incluindo o arquivo de teste novo medido por `git diff --no-index`. [nao verificado]

| Recorte | Produto | Testes | [nao verificado]
|---|---:|---:|
| Aparência | 74/110 | 110/110 |
| T1–T5 | 20/20 | 30/30 |
| **Total** | **94/130** | **140/140** |

### Trechos dos defeitos T1–T5

| Defeito | Produto | RED e mutante a plantar |
|---|---|---|
| T1 | `editar.html:41,80,97` | `test_bug109_form_nao_descarta.py:84`, `test_editar_no_modelo.py:59`. Retirar a recuperação das datas ou o aviso da foto. |
| T2 | `editar.html:27`, `views.py:6,1641-1647` | `test_bug109_form_nao_descarta.py:90`. Retirar o campo oculto ou o envelope do redirecionamento. |
| T3 | `editar.html:219,226` | `test_editar_no_modelo.py:35-37`. Recolocar a confirmação no `onclick`. |
| T4 | `editar.html:255` | `test_editar_no_modelo.py:38-39`. Restaurar o `span` com `title`. |
| T5 | `editar.html:25,221,225,244,300-302` | `test_editar_no_modelo.py:40-42`. Retirar a associação dos rótulos ou os nomes acessíveis. |

A seleção dos casos T3–T5 está em `test_editar_no_modelo.py:96`. Nas linhas compartilhadas com a aparência, separar apenas as alterações identificadas acima.

### Dez defeitos a plantar

| Mutante | Teste que deve acusar | [nao verificado]
|---|---|
| 1. Restaurar o `span` do título | `test_editar_no_modelo.py:44` |
| 2. Tirar `hx-campo-filtro` de um campo | `test_editar_no_modelo.py:51` |
| 3. Aplicar essa classe à foto | `test_editar_no_modelo.py:50` |
| 4. Retirar Voltar | `test_editar_no_modelo.py:45` |
| 5. Colorir novamente um quadro | `test_editar_no_modelo.py:47` |
| 6. Deixar Desligar azul | `test_editar_no_modelo.py:53` |
| 7. Alterar um nome de envio | `test_editar_no_modelo.py:61,110` |
| 8. Perder uma data ou a volta | `test_bug109_form_nao_descarta.py:84,90` |
| 9. Permitir edição do CPF protegido | `test_editar_no_modelo.py:120` |
| 10. Retirar a regra de `badge-info` | `test_editar_no_modelo.py:28-34` |

### Conferência e saldo

- Sintaxe Python e JavaScript conferida. Campos, atributos, ações, confirmações e grades comparados com a BASE.
- O selo prevê as duas cascas, 1920×950 e 1366×650, mouse e teclado. Execução do navegador, RED, mutantes e suíte [nao verificado]. `test_editar_no_modelo.py:77-111`. [nao verificado]
- T1–T5 couberam no teto. O saldo do T2 na Conta bancária e ações laterais continua para a fila, conforme E-7. `editar.html:209-291`.
- B1–B8, registros do BACKLOG e fotografias ficam com a sessão, conforme o recorte autorizado.

**Perguntas de lei: 0.**

## 02/01 01:45 · sessao d1b35de151cb · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir o teste da trilha e esclarecer o lembrete no aval | onde: app/holerite/tests/test_selo_api_ciencia.py:143

### Bloqueios

1. **Teste que funcionava agora quebra.** `depois__via='api'` consulta um campo inexistente. O campo correto é `valor_depois`. O teste falhará mesmo com a ciência correta. `app/holerite/tests/test_selo_api_ciencia.py:143`, `app/core/models.py:365`.

2. **Divergência do aval.** O item (3) manda avisar que o lembrete deixa de sair para quem baixou. O lembrete automático continua elegível, exatamente como H-9 exige. Somente o reenvio de não lidos deixa de sair. É preciso resolver essa divergência antes do pouso. `app/holerite/management/commands/lembrar_holerites.py:77`, `app/holerite/servicos.py:103`.

### Decisões H-1 a H-9

- **H-1 cumprida.** Primeiro sem ciência, primeiro quando todos assinaram, `None` para lista vazia. Barra e gaveta chamam a função. `app/holerite/matriz.py:258,496`, `app/holerite/views.py:299`.
- **H-2 cumprida.** Web Push associado à instância escolhida, com carregamento em lote e sem consulta adicional por pessoa. `app/holerite/matriz.py:255-259`, `app/holerite/views.py:277-305`.
- **H-3 cumprida na seleção da célula.** Envio, reenvio, maço e relatório recebem o recibo escolhido na origem. `app/holerite/views.py:583,614,740,931,996`.
- **H-4 cumprida.** Escritor comum, sessão opcional, aplicativo desliga a sessão. `app/holerite/views.py:1253-1272`, `app/api/views.py:1283`.
- **H-5 cumprida quanto à abertura.** Ambos chamam o escritor depois de `_entregar_pdf`. Arquivo ausente na abertura conserva o 404. `app/holerite/views.py:1366-1382,1452`, `app/api/views.py:1280`.
- **H-6 cumprida.** Titularidade conferida e atualização condicionada a `visto_em` nulo. Gestor somente carimba a sessão. `app/holerite/views.py:1262-1272`.
- **H-7 cumprida.** Recusas, ordem, IP, aparelho, frases da trilha e respostas preservados. `app/holerite/views.py:1490-1522`, `app/api/views.py:1310-1314`.
- **H-8 cumprida pela leitura estática.** Unicidade por holerite, `get_or_create` e trilha somente quando criada. `app/holerite/models.py:193`, `app/holerite/views.py:1508-1522`.
- **H-9 cumprida.** Nenhuma alteração nos arquivos proibidos pelo diff entre BASE e HEAD. Emenda presente em `app/docs/LEIS-UI.md:35-39`.

### Números e pessoas

Considerando uma pessoa e dois recibos, na ordem de `seq`:

| Ciências | Matriz sem ciência | Barra/gaveta sem ciência | Recibo antes → depois |
|---|---:|---:|---|
| Sim, não | 1 → 1 | 0 → 1 | 1 → 2 |
| Não, sim | 1 → 1 | 1 → 1 | 1 → 1 |
| Não, não | 1 → 1 | 1 → 1 | 1 → 1 |
| Sim, sim | 0 → 0 | 0 → 0 | 1 → 1 |

Fonte da tabela e do caso de origem: `app/holerite/matriz.py:154-160,258-266,471-498`, `app/holerite/views.py:299-310,583`.

- No primeiro caso, assinados cai de 1 para 0. Não enviados sobe de 0 para 1 quando o segundo está novo e tem canal. Sem canal, entra no estado correspondente. `app/holerite/matriz.py:369-382,471-493`.
- Transferido continua transferido na empresa sem documento próprio. `app/holerite/matriz.py:192-199,468`.
- Dois sem ciência, primeiro avisado e segundo visto, continuam aparecendo como enviados. Na ordem inversa, aparecem como lidos. `app/holerite/matriz.py:475-498`.
- O filtro por data também passa a usar aviso/publicação do segundo recibo quando ele é escolhido. `app/holerite/views.py:408`.
- Essas mudanças correspondem ao aval, item (3), que manda escolher o primeiro sem ciência e preservar a escolha quando nenhum assinou. `app/docs/LEIS-UI.md:35-39`.

### Envio e demais leitores

- Uma pessoa por seleção da empresa. O aviso anterior do primeiro recibo não trava o segundo. Pode haver novo push à mesma pessoa quando o segundo passa a ser escolhido. Também pode deixar de haver push quando o segundo já foi avisado. `app/holerite/views.py:295-311,583`, `app/holerite/servicos.py:92-111`.
- O job recebe os IDs escolhidos e mantém sua ordem. `app/holerite/views.py:635-641`, `app/holerite/management/commands/enviar_holerites_em_lote.py:54-70`.
- Quem baixa pelo site passa a escapar do reenvio de não lidos. Seu estado pode passar de novo, enviado ou falhou para lido. Continua sem ciência até assinar. `app/holerite/servicos.py:103`, `app/holerite/matriz.py:375-382,473-493`.
- O aplicativo lista recibos individualmente e informa a assinatura de cada um. Seu painel mantém o atalho para Holerites. `app/api/views.py:1222-1242`, `app/api/painel_do_app.py:56`. Efeito no robô [nao verificado].

### Entrega e ciência

- Visualizador mantém o carimbo antecipado. Prévia do lote, link temporário e comprovante conservam seus comportamentos. `app/holerite/views.py:1314,1571-1597,1403-1407,849-869`.
- Site conserva JSON 403 e 409 com ou sem XMLHttpRequest. Sucesso conserva JSON com AJAX e redirecionamento sem AJAX. API conserva 404 para recibo inexistente e aceita prova por sessão ou banco. `app/holerite/views.py:1474,1489-1504`, `app/api/views.py:1310-1314`.
- Duas ciências concorrentes, em funcionamento normal, produzem uma assinatura, uma trilha e a mesma hora nas respostas. Execução [nao verificado]. `app/holerite/models.py:193-196`, `app/holerite/views.py:1508-1522`.

### Fila

1. Barra e gaveta ordenam por `seq`, mas versões podem compartilhar o mesmo `seq`. O desempate não está definido. A matriz agrega pessoas sem escolher recibo. Divergência concreta [nao verificado]. `app/holerite/matriz.py:154,252`, `app/holerite/views.py:267`, `app/holerite/models.py:181`.
2. `FileResponse` abre o arquivo antes do carimbo, mas transmite posteriormente. Uma falha durante a transmissão pode deixar o visto gravado. H-5 exige abertura, que está cumprida. `app/holerite/views.py:1375-1382,1452`.
3. O relatório antigo de confirmação conta documentos. Avisar lote carimba todos os recibos da pessoa naquela competência. O lembrete também trabalha por recibo. São caminhos anteriores ao lote. `app/holerite/views.py:1535-1545,1743-1745`, `app/holerite/management/commands/lembrar_holerites.py:77-97`.
4. A conversão para `TransactionTestCase` limpa dados entre testes, inclusive cadastros postos por migration. A classe cria seus próprios usuários e colaboradores. Não encontrei dependência direta de cadastro semeado nela. Impacto nos testes seguintes [nao verificado]. `app/holerite/tests/test_selo_api_ciencia.py:43-60`, `app/chamados/tests/test_resolver_validacao_lote.py:137`.
5. O teste concorrente sincroniza a entrada no `get_or_create`, mas não garante colisão na inserção. `app/holerite/tests/test_selo_api_ciencia.py:104-120`.

### Testes e mensagem [nao verificado]

- Os RED da escolha, canal, envio, ciência após novo login, reenvio, arquivo ausente e escritor único atingem os defeitos pretendidos pela leitura. `app/holerite/tests/test_selo_badge_viaja.py:263-290`, `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:77-101,151-157`, `app/holerite/tests/test_selo_verbos.py:125-142`, `app/holerite/tests/test_selo_api_ciencia.py:94-99`.
- As conferências antigas foram preservadas, com a exceção quebrada do bloqueio 1. `app/holerite/tests/test_selo_api_ciencia.py:69-146`.
- Teto confirmado pelo numstat da BASE até o commit: **45/45 produto, 90/90 testes**, mais seis linhas da emenda autorizada. `app/holerite/matriz.py:496`, `app/docs/LEIS-UI.md:35`.
- A mensagem x_4 descreve corretamente a seleção, o envio, os escritores e a emenda. Seu alcance deve considerar os dois bloqueios acima.
- Quantidade e identidade das pessoas afetadas em produção [nao verificado]. RED executados, mutantes e suíte [nao verificado]. [nao verificado]

## 02/01 01:43 · sessao 721a03ff3a10 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: APROVA-DIFF do lote 7 | onde: app/config/crons.py:2099

**1. Bloqueio anterior fechado.**

Casos executados em memória.

- Duas raízes: `x@388, y@389`, uma vez cada. A segunda volta resolveu a duplicação. `app/config/crons.py:2102-2110`
- Dois `x` na mesma corrente: sai um só. `app/config/crons.py:2106-2108`
- Ciclo alcançável `r → x → y → x`: termina com `x,y`, sem repetição. `app/config/crons.py:2106-2108`
- A produção pula o comando cujo carimbo diário existe. `bin/encadeado.sh:83-86`

**2. Nenhum passo perdido na grade de hoje.**

- 16 encadeados, 16 nomes distintos, zero nomes também declarados em `CRONS`. Uma única raiz, `processar_cartorio`. `app/config/crons.py:697,1669-1957`

**3. Bloco conservado.**

- Comparei em memória as declarações do x_5 com a cópia atual. **82/82 linhas idênticas**, incluindo minuto, comando, argumentos e estágio. `app/config/crons.py:2071-2112`

**4. Testes conferidos isoladamente.** [nao verificado]

- Ordem da corrente: vermelho antes por inversão de `b` e `a1`, verde agora. `app/chamados/tests/test_contract_crons.py:604-613`
- Duas raízes: vermelho na primeira volta por duplicação, verde agora. `app/chamados/tests/test_contract_crons.py:615-619`
- Conservação da corrente atual: verde antes e depois. `app/chamados/tests/test_contract_crons.py:621-627`

**5. Mensagem e aval.**

- Conta própria anterior, função compartilhada agora, caso de origem e conservação das 82 linhas confirmados. CF02 cumprido, nenhum juiz novo. `app/config/crons.py:2099-2112`
- A equivalência da deduplicação pressupõe carimbo de conclusão. `bin/cron_run.sh:22-26`
- Tetos do x_2 cumpridos: produto **12/15**, teste **25/25**. `app/config/crons.py:2099-2110`, `app/chamados/tests/test_contract_crons.py:11,604-627`

**Fila — cinco casos fora da grade atual.**

1. Ciclo que volta à própria raiz ainda a duplica, defeito anterior à peça. `app/config/crons.py:2102-2110`
2. Chave repetida com estágios diferentes conserva o último estágio. `app/config/crons.py:2101`
3. Raiz declarada em dois horários ainda causa recusa na produção. `app/config/orcamento_cron.py:40`
4. Ordem entre correntes e crons independentes continua aproximada. `app/config/crons.py:2111`
5. Sem carimbo após uma falha, a produção pode tentar novamente. O conjunto `feitos` elimina essa segunda tentativa. `bin/cron_run.sh:22-26`, `app/config/crons.py:2106-2108`

HEAD, mensagem gravada, guarda, APROVA-DIFF e execução real em produção [nao verificado]. Nenhuma suíte rodada. [nao verificado]

## 02/01 01:37 · sessao 85a85476da87 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: impedir elo dobrado entre raízes | onde: app/config/crons.py:2102

**1. Produção**

- A produção percorre `corrente()` pela sequência `linhas()` → `encadeado.sh` → `crons corrente` → `corrente_com_prazos()`. Hoje a única raiz com corrente é `processar_cartorio`, com 16 elos. `app/config/crons.py:2065`, `bin/encadeado.sh:45`, `app/core/management/commands/crons.py:45`, `app/config/orcamento_cron.py:36`.

**2. Antes e agora**

- Importei o módulo sem banco. Comparei as 82 linhas, incluindo minuto, comando, argumentos e estágio. Resultado de 82/82 iguais, nenhuma perdida, dobrada ou deslocada. `app/config/crons.py:2071-2108`.
- A cópia veio sem `.git`. Reconstituí o anterior em memória pelas linhas removidas de x_2. O conteúdo efetivo de `HEAD^` permanece [nao verificado].

**3. Casos executados em memória**

- **Ramificação:** produção `a,a1,b`; antes `a,b,a1`; agora `a,a1,b`, nos minutos 443, 444 e 444. Cura correta. `app/config/crons.py:2008-2028,2102-2107`.
- **BLOQUEIO 1 — duas raízes:** com `x` pendurado em `r` e `s`, e `y` pendurado em `x`, antes saía um `y`; agora saem dois, nos minutos 389 e 391. A produção protege `y` pelo carimbo diário. O ensaio executa ambos. `app/config/crons.py:2102-2106`, `bin/encadeado.sh:83-86`, `bin/sombra.sh:507`.
- **Fila 1 — comando repetido e ciclo:** numa mesma corrente, duas declarações de `x` saem duas vezes, antes e agora. A produção pula a segunda após o carimbo. Ciclo isolado fica ausente nos três percursos. Ciclo alcançável termina, mas pode repetir comando. Defeitos anteriores à peça. `app/config/crons.py:2008-2028`, `bin/encadeado.sh:85-86`.
- **Fila 2 — gatilho às 06:27 e 08:27:** ambos os ensaios põem o elo às 08:28. A produção levanta `ValueError` ao exigir uma única entrada da raiz. `app/config/orcamento_cron.py:40`.
- **Gatilho ausente:** nenhum dos três percursos inclui seu elo. `app/config/crons.py:2012-2017,2102-2106`.

**4. Estágios**

- Hoje, 16 chaves distintas, nenhum estágio ausente ou inválido. `corrente()` devolve o gatilho original da declaração. `app/config/crons.py:24-26,59,2026`.
- **Fila 3:** duas declarações com a mesma chave e estágios diferentes recebem ambas o último estágio no ensaio novo. Antes cada uma preservava o seu. Reproduzido em memória. `app/config/crons.py:2101,2106`.

**5. Ordenação**

- O minuto nunca diminui dentro da corrente e o `sort` estável preserva os empates. `app/config/crons.py:2105-2107`.
- **Fila 4:** a ordem entre a corrente e crons independentes continua aproximada. A produção espera carimbos e pode executar em outra ordem. As chamadas concorrentes também usam trava por elo. Ordem efetiva de produção [nao verificado]. `bin/encadeado.sh:83-99`.

**6. Outros leitores**

- `crons sombra` imprime o bloco, e `sombra.sh` executa suas linhas em sequência. A lista atual permanece igual. `app/core/management/commands/crons.py:50-54`, `bin/sombra.sh:478-512`.
- O tabuleiro e o desenho leem as declarações diretamente. A peça não altera essas declarações. `app/core/management/commands/gerar_diagrama.py:166-188,235-244`.

**7. Testes** [nao verificado]

- Executei isoladamente os dois métodos novos. O MORDE falhou no anterior pela inversão de `b` e `a1`, e passou no atual. O segundo passou nos dois. `app/chamados/tests/test_contract_crons.py:604-620`.
- Faltam casos de duas raízes com descendente comum, chave repetida e comparação integral de estágio e minuto no bloco real. `app/chamados/tests/test_contract_crons.py:610-620`.

**8. Mensagem x_3**

- Conta própria anterior, leitura compartilhada agora, caso `a,a1,b` e igualdade das 82 linhas com 16 elos: confirmados. `app/config/crons.py:1984-2028,2099-2108`.
- A afirmação de equivalência geral da ordem precisa da ressalva do bloqueio e da fila 4. Nenhum juiz novo na peça fornecida. `app/config/crons.py:2101-2107`.
- Mensagem efetivamente gravada no commit [nao verificado]. [nao verificado]

**9. Tetos**

- Pelo x_2, produto 8/15 e teste 19/25. Dentro do aval. `app/config/crons.py:2099-2106`, `app/chamados/tests/test_contract_crons.py:11,603-620`.

Nenhuma suíte rodada. Uma janela de leitura excedeu o limite solicitado sem justificativa prévia (`app/config/crons.py:1970-2117`). Guarda, prova plantada em `r_lote7` e produção real [nao verificado].

## 02/01 01:36 · sessao ba7140754e80 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes, suíte e opus final | onde: app/holerite/matriz.py:496

Diff entregue na cópia, sobre a BASE `2c78f38b0f36a17784d940f1885f9a79bc93f87d`.

### Decisões

| Decisão | Implementação |
|---|---|
| H-1 | Escolha comum do primeiro recibo sem ciência. `app/holerite/matriz.py:496` |
| H-2 | Canal associado à instância escolhida. `app/holerite/matriz.py:259`, `app/holerite/views.py:305` |
| H-3 | Envio, reenvio, maço e relatório consomem a escolha da origem. `app/holerite/views.py:299,583,739,931,996` |
| H-4 | Escritor único da entrega, com sessão opcional. `app/holerite/views.py:1253`, `app/api/views.py:1283` |
| H-5 | Carimbo após abertura do arquivo nos dois downloads. `app/holerite/views.py:1452`, `app/api/views.py:1280` |
| H-6 | Titularidade e preservação do primeiro visto. `app/holerite/views.py:1268-1272` |
| H-7 | Ciência centralizada, preservando recusas, trilha e formatos das respostas. `app/holerite/views.py:1496-1522`, `app/api/views.py:1313` |
| H-8 | Concorrência protegida pela unicidade da assinatura, com teste em duas conexões. `app/holerite/models.py:192`, `app/holerite/tests/test_selo_api_ciencia.py:102` |
| H-9 | O diff contém exclusivamente os oito arquivos autorizados. A emenda da L3 cabe à sessão. |

### Teto medido

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `holerite/matriz.py` | 8 | |
| `holerite/views.py` | 29 | |
| `api/views.py` | 8 | |
| `test_selo_badge_viaja.py` | | 31 |
| `test_selo_hb_ciencia_e_ato.py` | | 13 |
| `test_selo_api_ciencia.py` | | 40 |
| `test_selo_matriz_dp.py` | | 1 |
| `test_selo_verbos.py` | | 5 |
| **Total** | **45/45** | **90/90** |

Contagem pelo `git diff --numstat HEAD`.

### Oito defeitos a plantar

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| 1. Gaveta escolhe sempre o primeiro recibo. | `test_selo_badge_viaja.py:282` |
| 2. Barra escolhe sempre o primeiro recibo. | `test_selo_badge_viaja.py:282` |
| 3. Dois sem ciência passam a escolher o último. | `test_selo_badge_viaja.py:130` |
| 4. Web Push é associado ao recibo errado. | `test_selo_badge_viaja.py:289` | [nao verificado]
| 5. Envio volta a selecionar o primeiro recibo. | `test_selo_badge_viaja.py:282` |
| 6. Download web grava somente a sessão. | `test_selo_hb_ciencia_e_ato.py:77`, `test_selo_verbos.py:125` |
| 7. Download da API volta a gravar sessão. | `test_selo_api_ciencia.py:87` |
| 8. API recupera seu próprio `get_or_create` de ciência. | `test_selo_hb_ciencia_e_ato.py:151` |

O RED adicional de H-5 deve reprovar o mutante que antecipa o carimbo da API à abertura do arquivo. `app/holerite/tests/test_selo_api_ciencia.py:95`.

### Conferência

A contagem estática pela AST passou de **2 para 1 escritor** em cada operação, visto, sessão de entrega e ciência. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:151`.

A classe `ApiCienciaTest` passou a usar `TransactionTestCase` para comportar a prova concorrente dentro do teto. `app/holerite/tests/test_selo_api_ciencia.py:43,102`.

RED executados, mutantes, suíte e comportamento em produção permanecem **[nao verificado]**, conforme o rito reservado à sessão. [nao verificado]

**AVISO AO RONALD:** quem baixou pelo site passa a ser dispensado do reenvio de holerites não lidos. `app/holerite/servicos.py:103-105`. O lembrete automático de ciência conserva sua elegibilidade. `app/holerite/management/commands/lembrar_holerites.py:77-84`. Quantidade de pessoas afetadas **[nao verificado]**.

## 02/01 01:36 · sessao ca8521f6f7d8 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: segunda volta, L-3 e L-5 | onde: app/ferias/services.py:889

### 1. Decisões entregues

- **L-1 cumprida.** Agendar consulta `pode_agendar` e o passivo está vazio. `app/templates/ferias/saldo.html:46`, `app/core/juizes.py:2125`.
- **L-2 cumprida.** Cancelar consulta `pode_cancelar_em` com o dia da view. `app/ferias/views.py:121`, `:840`, `app/templates/ferias/saldo.html:70`.
- **L-4 cumprida.** Lista e PDF consultam `vencendo` antes do corte e da contagem, respectivamente. `app/ferias/views.py:76`, `app/relatorios/services.py:323`.
- **L-6 cumprida.** Simulação escolhe a porta pelo juiz e desfaz a transação. `app/ferias/management/commands/listar_ferias_dp.py:98-111`.
- **L-7 cumprida.** Nenhuma alteração em `app/ferias/models.py`, conferida pelo diff contra a BASE.
- **L-8 cumprida.** Cancelamento comum, leitor do robô e acesso ao saldo preservados. `app/ferias/services.py:256`, `:661`, `app/ferias/views.py:119`.
- **L-9 cumprida.** Os quatro controles consultam a autorização entregue pela view. `app/ferias/views.py:122`, `app/templates/ferias/saldo.html:10`, `:46`, `:70`, `:88`.

### 2. Antes e depois, para quem usa

- **Vencido em 29/12:** em 31/12, com estado gravado adquirido, aparecia na lista e no PDF. Agora sai de ambos. O válido de 03/01 entra, respeitado o saldo. `app/ferias/models.py:99-106`, `:257-263`. Aval «perguntam a vencendo» (`x_2_aval.txt:7`).
- **Direito totalmente consumido:** antes poderia entrar pelo estado adquirido atrasado. Agora sai se o saldo for zero ou negativo. Ciclo realmente em curso também sai. `app/ferias/models.py:99-103`.
- **Agendamento em gozo ou cancelado:** o estado do agendamento é irrelevante para esse filtro. Entra o período adquirido com saldo e limite na janela, inclusive saldo devolvido por cancelamento. `app/ferias/models.py:99-106`, `:257-263`, `app/ferias/services.py:670`.
- **Estado gravado atrasado:** antes excluía períodos válidos marcados em curso, vencido ou concedido. Agora entram quando o juiz responde adquirido. `app/ferias/views.py:65-78`.
- **Corte:** antes carregava até 300 candidatos da lista; agora carrega todos os candidatos dentro do limite superior, inclusive vencidos antigos, julga e mostra até 300. Na cena do teste, carrega 302 e mostra 2. O KPI já consultava o juiz. `app/ferias/views.py:37`, `:65-79`, `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76-90`. Aval «antes do corte das 300 linhas» (`x_2_aval.txt:7`).
- **PDF:** conta todos os períodos aprovados pelo juiz, sem corte de 300. `app/relatorios/services.py:322-325`.
- **Novo período e Criar primeiro período:** antes qualquer leitor do saldo via os links quando aplicáveis; agora só quem tem `editar_ferias`. `app/templates/ferias/saldo.html:10`, `:88`.
- **Agendar:** para quem tem direito, o predicado é idêntico ao anterior; para quem não tem, desaparece. `app/ferias/models.py:235-236`, `app/templates/ferias/saldo.html:46`.
- **Cancelar:** antes bastava estado agendado. Agora exige direito e início posterior ao dia da view. No caso de origem, aparece na véspera e desaparece em 31/12. `app/ferias/models.py:336-343`, `app/templates/ferias/saldo.html:70`. Aval «com o dia da view» (`x_2_aval.txt:7`) e «só aparecem para quem tem editar_ferias» (`x_3_aval_saldo.txt:2`).
- **Impacto:** o aval informa 719 contas de saldo próprio e nenhuma abertura em sete dias. Quantas pessoas ou linhas mudariam na lista e no PDF em produção [nao verificado]. `x_3_aval_saldo.txt:4`.

### 3. Contexto, direito e simulação

- O contexto entrega colaborador, períodos, hoje e os novos atributos usados pelo saldo. Sobram `aviso_a_partir`, `vencendo_no_dia`, `iniciado_no_dia` e `editavel_no_dia`, usados pela seção compartilhada. `app/ferias/views.py:827-842`, `app/templates/ferias/saldo.html:14-88`.
- Antes, `hoje` vinha diretamente de `date.today()`; agora vem de `_hoje_ferias`, que conserva a data da request. A ordem dos ciclos continua decrescente por início e a dos agendamentos crescente por início. `app/ferias/views.py:16-20`, `:832`, `app/ferias/models.py:461`.
- Mesmo prefetch e mesma sincronização por período. Os três predicados do agendamento leem atributos em memória. Nenhuma consulta por agendamento nem escrita adicional introduzida pelo contexto. `app/ferias/views.py:832-840`, `app/ferias/models.py:336-343`, `app/ferias/services.py:382-402`. Contagem executada [nao verificado].
- O direito é exatamente o mesmo das quatro portas. Cancelar exige também POST, que o formulário envia. Nenhuma autorização divergente encontrada. `app/ferias/views.py:122`, `:128`, `:284`, `:344`, `app/templates/ferias/saldo.html:71`.
- DP: antes passava `True` para todos; agora passa `False` para agendado e em gozo, `True` para concluído, inclusive antigo. As três situações continuam aceitas pelo escritor nas condições anteriores. A transação externa continua voltando integralmente. `app/ferias/models.py:353-357`, `app/ferias/services.py:695-708`, `app/ferias/management/commands/listar_ferias_dp.py:98-116`.

### 4. Guarda e testes [nao verificado]

- O passivo está vazio para os dois padrões reconhecidos pela guarda. A busca na casa não encontrou outra ocorrência produtiva desses padrões. A guarda inteira executada [nao verificado]. `app/core/management/commands/gerar_diagrama.py:1119-1173`.
- M3 continua conferindo detecção, multiplicidade e exceção morta sobre textos de ensaio. A guarda viva continua lendo os arquivos reais. `app/core/tests/test_piramide_dos_juizes.py:44`, `:166-173`, `:409-423`, `:452-467`.
- L-1 fica vermelha na BASE pelo passivo e pega a volta do predicado próprio. Pode escapar uma condição incompleta, como somente `p.status == 'adquirido'`. `app/core/tests/test_piramide_dos_juizes.py:166-173`, `app/ferias/test_hj090_volta7.py:346-351`.
- L-2 pega a condição antiga e o uso do relógio da parede. Compara consultas com um e dois agendamentos. `app/ferias/test_hj090_volta7.py:311-327`.
- L-4: o teste da lista pega corte prematuro e estado atrasado; o do PDF pega filtro antigo pelo total e pelos nomes. Faltam casos de saldo zero e ciclo realmente em curso. `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76-98`.
- L-6 pega `True` fixo e confere saldo, estado, observação e ausências após rollback. A trilha de auditoria não é conferida. `app/ferias/test_hj090_um_juiz.py:81-92`.
- L-9 pega a retirada do direito de qualquer dos quatro controles. `app/ferias/test_hj090_volta7.py:329-351`. RED e mutantes executados [nao verificado].

### 5. Fila — seis itens

1. **L-3.** Em `app/ferias/services.py:889-891`, testar `not vivo.pode_excluir` e contar os não cancelados somente para a mensagem. Prova curta em duas conexões: criação vence a trava, agendamento fica com estado vazio, exclusão espera e recusa com contagem 1. Preservar o teste de somente cancelados em `app/ferias/test_hj090_um_juiz.py:409`.
2. **L-5.** Após `app/ferias/services.py:696`, recusar com `AgendamentoNaoCancelavel` se `permitir_concluido` e o objeto travado não puder corrigir concluída. Trocar a mensagem de `app/ferias/views.py:450-451` pela frase do aval. Provar com remarcação vencedora para o futuro, POST concorrente HTMX e comum, conferindo mensagem, saldo, datas, ausências e trilha.
3. A lista pode mostrar **Vencido** dentro de Vencendo se o estado gravado estiver atrasado. O PDF também continua imprimindo o estado gravado. `app/templates/ferias/_tabela_ferias.html:29`, `app/relatorios/services.py:342-355`.
4. O saldo calcula `vencendo_no_dia`, mas o aviso ainda consulta a data da parede por `vencendo_em_breve`. Possível divergência na virada do dia. `app/templates/ferias/saldo.html:28`, `app/ferias/models.py:230-232`.
5. Lacunas de testes identificadas acima. Para liberar teto, unir lista e PDF na mesma cena congelada (`app/ferias/test_ferias_em_gozo_pelo_juiz.py:84-98`), compartilhar cenário de saldo dos testes de direito e data e condensar as verificações repetidas (`app/ferias/test_hj090_volta7.py:311-351`). Reaproveitar a espera concorrente de `app/ponto/tests/test_abono_a4_portas.py:485-519`, `:615-620` para ambas as provas. Cabimento exato [nao verificado].
6. **Mensagem do commit:** a frase «Agendar e Cancelar aparecem quando a porta aceita» é imprecisa. O cancelamento comum ainda aceita férias iniciadas, e agendamento tem validações adicionais. Corrigir a frase para os juízes dos botões. `app/ferias/services.py:661-674`, `app/ferias/views.py:240-270`. As demais afirmações funcionais e o caso de origem conferem nos termos acima.

**Tetos conferidos contra a BASE:** produto **18/40**, testes **90/90** (`git diff --numstat`). Correspondem à entrega `x_6_entrega.md`. Sem execução de suíte ou banco. [nao verificado]

## 02/01 01:34 · sessao a79b08769fbf · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir foco e rolagem dos avisos | onde: app/templates/core/_drawer_generico.html:109

**Bloqueios**

1. **Postos e Gestão de campo perdem o foco.** A gaveta guarda o botão original, mas Postos substitui o conteúdo da célula e Gestão de campo recria as linhas. Quando o botão desaparece, a devolução do foco falha. `_drawer_generico.html:109-113`, `_gaveta_posto_script.html:262-267`, `_supervisores_script.html:278-289`.
2. **Avisos compridos podem esconder a gaveta.** O POST coloca os avisos de todas as pessoas antes do painel. Esse bloco fica fora da área que rola. Com avisos suficientes, o painel pode ficar sem altura disponível. `app/colaboradores/views.py:737-741,853`, `app/static/css/hasner-ponto.css:444-456`.

**Decisões**

- G-1 — Parcial. Moldura, título e foco inicial corretos. Falta devolver o foco após redesenho. `_drawer_generico.html:16-45,109-113`.
- G-2 — Cumprida. Editar no alto, Desativar/Reativar em Dados. `painel_posto.html:14-35,135-144`.
- G-3 — Parcial. Equipe, Semana e Dados seguem o modelo. A rolagem dos avisos tem o bloqueio 2. `painel_posto.html:57,108-126`, `_posto_semana.html:20`.
- G-4 — Cumprida com o acréscimo de contexto autorizado por T4. `painel_posto.html:5-12,32`, `posto_form.html:17`.
- G-5 — T1 a T5 entregues. T6 ficou na fila. `_gaveta_posto_script.html:43-53,184-192`.
- G-6 — Cumprida na separação dos commits. Identificação dos trechos abaixo. A resposta original do construtor [nao verificado]. [nao verificado]

**Portas, foco e rolagem**

- Postos e Gestão de campo chamam a mesma rota. `_gaveta_posto_script.html:31`, `_postos_tabela.html:14`, `_supervisores_script.html:469`.
- A Gestão de campo do aplicativo possui outra rota, de página inteira, com equipe e escala. Está fora da moldura da gaveta. `app/core/urls.py:26`, `app/templates/core/gestao_campo.html:14-27`.
- Na ficha, o nome do posto é texto. Não encontrei gesto para abrir essa gaveta de dentro dela. `painel_colaborador.html:79-87`, `_cabecalho_drawer.html:39`.
- Abrir a ficha pela Equipe usa o drawer comum. Ao fechar, devolve ao gatilho externo original, enquanto conectado. `painel_posto.html:70`, `_drawer_generico.html:18,44,109,149`.
- Ficha e ausência conservam a regra anterior de devolução pelo `painel.origemFoco`. `_drawer_generico.html:108-113`.
- Em computador, há uma área de rolagem vertical e rolagem horizontal nas tabelas quando necessário. O mapa mantém 300px. No celular, a rolagem externa é liberada. `hasner-ponto.css:440-456,487-490`, `painel_posto.html:56,125-126`, `_posto_semana.html:19`. Dimensões efetivas nas resoluções pedidas [nao verificado].

**Permissões e defeitos**

- Editar, Tirar e Desativar continuam sob `editar_postos`. Trocar supervisor exige posto ativo e `editar_gestao_de_campo`. `app/colaboradores/views.py:730-733`, `painel_posto.html:19,31,71,135`.
- T1 — Correto. Com vínculo aplicável, a mudança começa amanhã ou na vigência futura. Sem vínculo ou retornando ao posto já registrado na escala, pode não haver troca de vínculo. A empresa permanece. `app/colaboradores/views.py:827-843`, `app/colaboradores/services/vinculo.py:1243-1252,1274-1284`.
- T2 — Correto. O limite é ±365 dias. A seta desaparece quando segunda alcança o limite inferior ou domingo alcança o superior. A semana que contém o dia exato continua acessível. `gaveta_posto.py:63,72-79`, `app/escala/services/semana_do_posto.py:51-56`.
- T3 — Corrige a divergência entre lista e gaveta. `_postos_tabela.html:24-25`, `painel_posto.html:119`.
- T4 — Destinos externos passam pela validação de origem da casa. Salvar, Cancelar, Voltar e os links do formulário recusado usam o mesmo destino. `app/core/respostas.py:51-120`, `app/colaboradores/views.py:927,1034,1061,1071,1083-1095`, `posto_form.html:8,17,134`.
- Novo posto, pelo botão existente, continua voltando à lista. O contexto explícito agora também é aceito na criação. `postos.html:28`, `app/colaboradores/views.py:924-927,1068-1071`.
- A recusa de CEP ou tamanho passa a mostrar empresas e praças, com as mesmas consultas do formulário inicial. `app/colaboradores/views.py:925-927,1034,1061`, `posto_form.html:26-39`.
- T5 — Correto. Mostra o motivo antes do GET e repõe o texto no painel substituído caso o GET funcione. Uma mensagem visível por vez. `_gaveta_posto_script.html:141-145,184-192`.

**Diff e testes** [nao verificado]

- Os escritores de pessoas e supervisor, URLs e métodos permanecem iguais no diff. `colaboradores/urls.py:47-54`, `app/colaboradores/views.py:798-884`, `_gaveta_posto_script.html:113-115,161-162,197,229-230,295,319`.
- T1: `painel_posto.html:99`. T2: `gaveta_posto.py:63`, `_posto_semana.html:13,15`. T3: `_postos_tabela.html:24-25`. T4: `painel_posto.html:2,32`, `views.py:927,935,940,1034,1061,1071-1072,1083`, `posto_form.html:8,17,134`. T5: `_gaveta_posto_script.html:186`.
- Nenhum teste existente foi afrouxado fora das adaptações autorizadas. A verificação dos extremos da semana ficou mais forte. `test_gaveta_da_ficha.py:82-84`, `test_gaveta_do_posto.py:183-199,527-529`. [nao verificado]
- O teste da moldura espera a borda chegar a menos de 1px da posição final e usa eventos reais de mouse e teclado. Não exercita a devolução após redesenho. `app/core/tests/test_smoke_gaveta_do_posto.py:38-54`.
- As primeiras quatro afirmações visuais da mensagem da peça estão ressalvadas pelos bloqueios acima. Permissões, tabelas e contratos conferem pelo diff. A mensagem dos cinco defeitos confere, com a condição de aplicabilidade de T1. Casos de origem executados [nao verificado].
- Tetos conferidos por `git diff --numstat`. Peça `a7b5a586`: **60/90 produto, 110/110 teste**. Defeitos `039462d6`: **20/20 produto, 30/30 teste**. `test_smoke_gaveta_do_posto.py:36,383`.

**Fila**

1. T6 — Resposta velha da semana. `_gaveta_posto_script.html:39-49`.
2. B1 — Postos oferece abertura a quem não possui ambas as permissões. `_postos_tabela.html:14`, `views.py:720-723`.
3. B2 — Pôr aceita destino inativo. `views.py:809-845`.
4. GPS com coordenada zero continua tratado como ausente nas duas telas. `_postos_tabela.html:24-25`, `painel_posto.html:119`.
5. Reforçar testes de fronteira exata das setas, volta externa, criação, foco após redesenho e avisos longos. `test_gaveta_do_posto.py:201-214,527-529`, `test_smoke_gaveta_do_posto.py:50-54,383-390`. [nao verificado]

Execução dos testes, navegador e produção [nao verificado]. [nao verificado]

## 02/01 01:27 · sessao c7d53611b653 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 6 com os cinco lugares | onde: app/ponto/management/commands/gerar_celulas.py:128

## 1. Os cinco lugares

Os cinco continuam refazendo a conta. Nenhum deles está curado nesta cópia. Os anexos foram conferidos pelo texto fornecido. A identidade Git da cópia está [nao verificado], pois ela não contém `.git`.

| Lugar | Conta de hoje | Juiz que deve responder |
|---|---|---|
| AP28 — Faltas de hoje | `app/ponto/services/faltas_de_hoje.py:55` | `app/ponto/services/adesao.py:32` |
| AP28 — Deslogados | `app/ponto/services/deslogados.py:161` | `app/ponto/services/adesao.py:32` |
| H15 — Extra antes | `app/ponto/management/commands/gerar_celulas.py:128` | `app/escala/models.py:378` |
| H15 — Extra depois | `app/ponto/management/commands/gerar_celulas.py:129` | `app/escala/models.py:378` |
| NK25 — Descrição da rubrica | `app/folha/pdf_export.py:86` | `app/folha/rubricas.py:11` |

### AP28 — Faltas de hoje

Hoje, para cada pessoa que chega ao filtro de adesão, acontece uma consulta:

```python
_B.objects.filter(
    colaborador=c, retratada_em__isnull=True
).exists()
```

Depois, materializar o universo de `colaboradores_em_operacao()` uma vez, consultar `ids_com_adesao(ids=[c.pk for c in colabs])` antes do laço e perguntar `c.pk in adesao`. `app/ponto/services/faltas_de_hoje.py:33-56`

### AP28 — Deslogados

Hoje ocorre a mesma consulta individual. O universo da segunda fase já está carregado no dicionário `em_op`. Depois, basta `ids_com_adesao(ids=em_op)` antes do laço. `app/ponto/services/deslogados.py:153-162`

Em ambos:

- Adesão é ter alguma batida viva na vida inteira, inclusive anterior à competência. `app/ponto/services/adesao.py:32-49`
- Para N pessoas que chegam à pergunta, as consultas de adesão passam de N para uma consulta em conjunto, podendo ser zero no recorte vazio. `app/ponto/services/adesao.py:47-49`
- A consulta da última batida dos deslogados continua necessária para informar sua data. `app/ponto/services/deslogados.py:174-185`
- As demais perguntas sobre cobertura, trabalho, batidas apuráveis e chamados conservam seus predicados. `app/ponto/services/faltas_de_hoje.py:57-69`, `app/ponto/services/deslogados.py:163-186`

### H15 — As duas pontas da extra

A troca inteira cabe em uma linha de produto:

```python
_ex_a, _ex_d = te.extra_declarada_do_dia(data)
```

O `te` é o `TipoEscala` do vínculo. O juiz retorna exatamente a conversão dos dois campos que hoje o produtor lê diretamente. `app/ponto/management/commands/gerar_celulas.py:85,128-131`, `app/escala/models.py:392`

**A diferença entre os dois juízes é decisiva.**

Exemplo pela L-020. A célula existente declara zero, e o cadastro da escala passa a declarar 30 minutos antes e 120 depois.

- O papel do dia existente responde `(0, 0)`, pelo DNA congelado. `app/escala/models.py:1504-1509`
- O produtor de uma célula nova responde `(30, 120)`, pelo template. `app/escala/models.py:378-392`

Usar o juiz do vínculo no produtor faria a célula antiga alimentar a criação do novo desenho, podendo congelar novamente a declaração anterior. `app/escala/models.py:1480-1509`

**Prova pelo código, escala por escala:**

| Ciclo | Equivalência antes/depois |
|---|---|
| 12x36 | Mesmos dois campos, mesma conversão |
| 24x48 | Mesmos dois campos, mesma conversão |
| 5x2 | Mesmos dois campos, mesma conversão |
| 6x1 | Mesmos dois campos, mesma conversão |
| Semanal | Mesmos dois campos, mesma conversão |
| Personalizado | Mesmos dois campos, mesma conversão |
| Intermitente | Mesmos dois campos, mesma conversão |

Os sete ciclos usam a mesma implementação, sem ramificação por ciclo ou data. `app/escala/models.py:82-100,378-392`

A igualdade do DNA decorre ainda destas condições:

- Trabalho com extra declarada grava as duas pontas.
- Trabalho sem extra e dia de folga ficam sem a chave `extra_declarada`.
- Dia sem vínculo conserva sua resposta própria.
- A versão do DNA continua 2.

`app/ponto/management/commands/gerar_celulas.py:16,80-84,128-134`

A prova sobre cada escala efetivamente cadastrada em produção permanece [nao verificado]. Deve entrar na conferência da sombra.

### NK25 — Descrição ambígua

Hoje o catálogo é colocado num dicionário de código normalizado para descrição. Cada entrada posterior sobrescreve a anterior. O catálogo está ordenado por código e descrição, e essa ordem acaba escolhendo o texto. `app/folha/pdf_export.py:86-93`, `app/folha/models.py:381-383`

O juiz `_catalogo_inequivoco` só aceita uma descrição distinta. O código 270 com descrições DIARIAS e BONIFICACAO já possui teste dessa regra no cadastro. `app/folha/rubricas.py:11-14`, `app/folha/tests/test_r2a_helper_vinculo.py:22-43`

Conserto proposto:

- Alimentar o juiz existente com as entradas do catálogo já carregadas em conjunto.
- Se houver mais de uma descrição distinta para o código, mostrar **`(codigo com mais de uma descricao no catalogo)`**.
- Duas entradas com a mesma descrição continuam inequívocas.
- Preservar a normalização dos zeros, a prioridade da empresa sobre o cadastro global, o tipo e a unidade.
- Se uma FK antiga apontar para uma descrição de código que agora ficou ambíguo, mostrar a ambiguidade. A regra escrita permite a FK quando o código é inequívoco.

`app/folha/rubricas.py:11-30`, `app/folha/models.py:59-65,366-383`, `app/folha/pdf_export.py:82-101`

Uma cura em `traduzir_texto` alcança o PDF histórico, o PDF de validação, a prévia da rescisão e seu acervo. O valor vem da linha do TXT e permanece igual. `app/folha/pdf_export.py:63-73,112-126,191`, `app/folha/validacao_pdf.py:76`, `app/folha/views_rescisao.py:170,180`

## 2. Limites da alteração

**Zero linhas em models.py, motor e migrations.** Os dois juízes de escala, o de adesão e o de catálogo já existem. `app/escala/models.py:378,1480`, `app/ponto/services/adesao.py:32`, `app/folha/rubricas.py:11`

NK25 pode usar um argumento opcional no juiz de catálogo para receber os candidatos carregados. A chamada existente do escritor conserva a consulta e a seleção atuais, inclusive a derivação de tipo. `app/folha/rubricas.py:11-30`

A cura de H15 fica no produtor do desenho. Nenhuma regeneração extraordinária, recalculadora ou escrita no gravado faz parte do lote. `CLAUDE.md:122-145`, `x_1_aval.txt:22` (anexo).

**Achado de sequência:** a cópia ainda contém FE05 em `PASSIVO_RECALCULO_PIRAMIDE`. Esvaziar essa lista pertence ao lote 2. Conferir sua conclusão antes do pouso final do lote 6. `app/core/juizes.py:2127-2131`, `x_1_aval.txt:7` (anexo).

Há outros trabalhos registrados para AP28 e H15 no BACKLOG. Construtor concorrente efetivamente aberto [nao verificado]. `app/docs/BACKLOG.md:1979,2902`

## 3. Testes que cairiam hoje [nao verificado]

Pela leitura, há dois suportes de teste que precisarão ensinar o objeto falso a responder à nova chamada de H15. [nao verificado]

| Arquivo | Motivo |
|---|---|
| `app/escala/tests/test_t2_lampadas.py:19-24` | O `SimpleNamespace` representa o template e ainda não implementa `extra_declarada_do_dia`. |
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:254-264` | A classe falsa `Tipo` também carece do método. É compartilhada pelos testes de cadastro futuro. |

Os testes T2 das chaves, duas pausas e folga passam por esse falso. `app/escala/tests/test_t2_lampadas.py:31,36,59`

A família de cadastro futuro carrega o produtor real em memória. A correção cabe no falso compartilhado. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:395-398`

Os testes atuais de comportamento de AP28 e de conservação do PDF devem conservar suas expectativas. `app/ponto/tests/test_faltas_de_hoje_adesao.py:35-39`, `app/ponto/tests/test_lista_viva_dos_deslogados.py:128-165`, `app/folha/tests/test_pdf_export_conservacao.py:238-261`

Execução efetiva dos testes [nao verificado]. [nao verificado]

## 4. Medida de produção

| Lugar | Diferença esperada | Pessoas efetivamente medidas |
|---|---|---|
| AP28 faltas | Zero no resultado. Redução de N consultas de adesão para uma | Universo [nao verificado] |
| AP28 deslogados | Zero na lista e na pauta. Mesma redução de consultas | Universo [nao verificado] |
| H15 antes/depois | Zero minutos e zero diferença no DNA para o mesmo cadastro | Universo [nao verificado] |
| NK25 | Muda o texto nas rubricas ambíguas. Zero alteração de quantidade | [nao verificado] |

O anexo classifica AP28 e H15 como equivalentes. NK25 ficou sem medida por falta de TXT utilizável e pela ausência das prévias na sonda. `x_2_lista_3112.md:29,47-50` (anexo).

### Consultas de leitura para a conferência

**AP28.** Medir a diferença de conjuntos pela consulta antiga e pelo juiz real, no mesmo recorte. `app/ponto/services/adesao.py:32-49`, `app/colaboradores/queries.py:55-71`

```python
from colaboradores.queries import colaboradores_em_operacao
from ponto.models import Batida
from ponto.services.adesao import ids_com_adesao

ids = set(colaboradores_em_operacao().values_list('pk', flat=True))

antes = {
    i for i in ids
    if Batida.objects.filter(
        colaborador_id=i, retratada_em__isnull=True
    ).exists()
}
depois = ids_com_adesao(ids=ids)

print(len(ids), len(antes), len(depois), len(antes ^ depois))
```

Para medir os dois consumidores completos, chamar `faltas_de_hoje_sem_cobranca(agora=agora)` e `deslogados.apurar(hoje=agora.date())` nas duas versões, com relógio e fotografia iguais. Contar as consultas de adesão, comparar os itens e publicar apenas os totais e a quantidade de diferenças. `app/ponto/services/faltas_de_hoje.py:13`, `app/ponto/services/deslogados.py:125`

**H15.** Examinar todos os tipos com vínculo ativo, apresentando a quantidade de escalas por ciclo e a quantidade de respostas divergentes. `app/escala/models.py:1133-1136,392`

```python
from escala.models import TipoEscala

for te in TipoEscala.objects.filter(escalas__ativa=True).distinct():
    antes = (
        int(te.he_extra_antes_min or 0),
        int(te.he_extra_depois_min or 0),
    )
    depois = te.extra_declarada_do_dia()
    print(te.pk, te.tipo_ciclo, int(antes != depois))
```

Na sombra, comparar também o dicionário inteiro produzido por `montar_dna` nas duas versões, nos dias de cada vínculo ativo. O selo existente `medir_stale` já trabalha com essa igualdade integral. `app/ponto/management/commands/tripwire_celulas.py:12-35`

**NK25.** Consultar os TXT disponíveis de dezembro e janeiro da mesma fotografia.

```python
from django.db.models import Q
from folha.models import ExportacaoDominio
from folha.pdf_export import traduzir_conteudo

registros = ExportacaoDominio.objects.filter(
    Q(ano=2026, mes=12) | Q(ano=2027, mes=1)
).exclude(conteudo='')

for reg in registros.iterator():
    t = traduzir_conteudo(reg)
    # Comparar as descrições e os valores nas duas versões.
    # Publicar somente totais por competência e empresa.
```

Contar linhas com descrição alterada, códigos de pessoa atingidos e diferenças de `valor_bruto`, `valor_exibido`, `tipo`, datas e `soma_por_rubrica`. Para contar pessoas reais, usar os participantes gravados do arquivo. Onde a identificação for ausente ou ambígua, registrar a quantidade indeterminada. `app/folha/pdf_export.py:112-126`, `app/folha/models.py:248-258`

Para as prévias, consultar os colaboradores com data de demissão e chamar `veredito_rescisao` com a data de início da empresa. Traduzir as linhas devolvidas pela montagem, incluindo o caminho de correção utilizado pela gaveta. Contar pessoas distintas com mudança de descrição. `app/folha/views_rescisao.py:121-122,145-180`, `app/folha/services/rescisao_veredito.py:112-118,213-224`

**Folha aberta.** Comparar as leituras antes/depois com `simular_folha.instantaneo(hoje=dia_da_competencia, lido=True)` e `comparar`. Repetir para cada competência aberta e empresa pertinente. Publicar somente contagens e diferenças agregadas. `app/folha/management/commands/simular_folha.py:95-157,163-169`

Todas essas sondas estão propostas. Resultados de execução [nao verificado].

## 5. Perguntas de lei

Nenhuma pergunta nova identificada.

- A origem do desenho e sua irretroatividade estão respondidas pela L-020. `app/docs/LEIS.md:71`
- A autoridade comum dos leitores está na LEI-AKITA 2 e nas L1/L2 de UI. `CLAUDE.md:13-15`, `app/docs/LEIS-UI.md:12-29`
- A ambiguidade do catálogo está respondida pela regra do cadastro. `app/folha/rubricas.py:1-14`
- A conservação do TXT e da prévia está respondida pelo corte da rescisão. `app/docs/CORTES.md:2844`
- Os casos pela regra certificam a cura. A comparação anterior/posterior mede impacto, conforme L-110. `app/docs/LEIS.md:138`

---

## 6. BRIEF PARA O CONSTRUTOR

**OBRA: PIRAMIDE-DOS-JUIZES — lote 6.** Cinco lugares, duas voltas, 25 linhas de produto e 60 de teste. RED antes, mutantes, verificador, guarda, suíte do comboio e opus final com APROVA-DIFF. `x_1_aval.txt:11,20-23` (anexo). [nao verificado]

```text
leitores:
app/ponto/services/faltas_de_hoje.py:55 — AP28, filtro de faltas
app/ponto/services/deslogados.py:161 — AP28, filtro de deslogados
app/ponto/management/commands/faltas_de_hoje_sem_cobranca.py:15 — contador do placar
app/ponto/management/commands/lavrar_deslogados.py:38 — lista e métrica
app/ponto/services/pautas_dos_deslogados.py:62 — pauta da supervisão
app/colaboradores/services/situacional.py:169 — adesão no painel, já pelo juiz
app/escala/services/furos_diarios.py:233 — adesão no período
app/api/views_mensageria.py:1254 — adesão na API do robô
app/ponto/management/commands/gerar_celulas.py:128 — H15, as duas pontas
app/ponto/motor_calculo_v2.py:1916 — extra na apuração
app/ponto/calculador/pausa_janela.py:75 — extra no calculador
app/ponto/services/espelho.py:760 — extra no espelho
app/colaboradores/services/calendario.py:649 — extra no calendário
app/api/views.py:1355 — espelho servido ao aplicativo
app/relatorios/pdf_espelho.py:180 — papel do espelho
app/ponto/management/commands/tripwire_celulas.py:29 — comparação do DNA
app/ponto/services/vigia_cadastro_futuro.py:88 — vigia do desenho
app/folha/pdf_export.py:86 — NK25, tradução
app/folha/pdf_export.py:247 — descrição no resumo do PDF
app/folha/pdf_export.py:268 — descrição por pessoa
app/folha/validacao_pdf.py:126 — PDF de validação
app/folha/views_rescisao.py:170 — acervo da rescisão
app/folha/views_rescisao.py:180 — prévia da rescisão
app/core/tests/test_piramide_dos_juizes.py:166 — guarda de recálculo

escritores:
app/ponto/registro_batida.py:171 — registro da batida
app/ponto/registro_batida.py:399 — retratação
app/ponto/registro_batida.py:409 — restauração
app/ponto/management/commands/lavrar_deslogados.py:68 — gravação da métrica
app/ponto/services/pautas_dos_deslogados.py:77 — abertura e fecho das pautas
app/escala/services/cadastro_tipo.py:263 — cadastro das extras
app/ponto/portas/celula.py:786 — DNA da edição
app/ponto/portas/celula.py:1697 — DNA da geração
app/folha/catalogo_rubricas.py:39 — importação do catálogo
app/folha/rubricas.py:27 — vínculo de evento com rubrica
app/folha/views.py:365 — registro do TXT mensal
app/folha/services/rescisao_emissao.py:97 — registro do TXT da rescisão
```

O placar de faltas também é lido por `bin/placar_code.sh:414-416`. A descrição de NK25 aparece no template `app/templates/folha/_rescisao_txt_linhas.html:3`. Consumidores externos ao código da cópia [nao verificado].

### decisoes:

- Uma pessoa com apenas batida retratada tem dívida de adesão e fica fora das faltas e dos deslogados. `app/ponto/services/adesao.py:42`
- Uma batida viva antiga comprova adesão, inclusive fora da competência atual. `app/ponto/services/adesao.py:37-49`
- Cada consumidor consulta o conjunto de adesão uma vez por chamada. `app/ponto/services/adesao.py:34-40`
- A célula nova congela as duas extras do template, inclusive quando existe célula antiga com outra declaração. `app/escala/models.py:378-392`
- Folga e escala sem extra ficam sem a chave adicional do DNA. `app/ponto/management/commands/gerar_celulas.py:130-131`
- Código com duas descrições distintas mostra a ambiguidade, conservando tipo, quantidade e datas do TXT. `app/folha/rubricas.py:11-14`, `app/folha/pdf_export.py:112-126`
- Duas entradas de catálogo com descrição igual continuam inequívocas. `app/folha/rubricas.py:13-14`

### REDs a escrever

Um por frase, aproveitando as fixtures existentes.

1. Faltas de hoje consulta o juiz exatamente uma vez para duas ou mais pessoas e exclui a batida somente retratada. `app/ponto/tests/test_faltas_de_hoje_adesao.py:35`
2. Deslogados consulta o juiz exatamente uma vez, inclui quem parou de bater e exclui quem só tem batida retratada. `app/ponto/tests/test_lista_viva_dos_deslogados.py:128`
3. Com DNA antigo sem extra e template declarando 30 antes e 120 depois, `montar_dna` consulta `TipoEscala` exatamente uma vez e produz `{'antes': 30, 'depois': 120}`. `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402`
4. O mesmo código normalizado com duas descrições distintas produz o aviso, conserva a quantidade e continua ambíguo mesmo com FK anterior. `app/folha/tests/test_pdf_export_conservacao.py:238`
5. A prévia real da rescisão mostra a ambiguidade e conserva a linha e quantidade esperadas. `app/folha/tests/test_rescisao_gaveta_txt.py:62`

Evidência RED ainda [nao verificado].

### Defeitos a plantar

| Defeito | Teste que pega | [nao verificado]
|---|---|
| Voltar ao `exists()` individual | RED 1 e RED 2 |
| Chamar o juiz dentro do laço | RED 1 e RED 2 |
| Aceitar batida retratada | RED 1 e RED 2 |
| Ler a extra pelo vínculo ou diretamente pelos campos | RED 3 |
| Trocar antes por depois | RED 3 |
| Introduzir chave extra zerada | Teste existente em `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402` |
| Escolher a primeira ou última descrição | RED 4 e RED 5 |
| Considerar duplicata de descrição igual como ambiguidade | Controle no RED 4 |
| Alterar tipo ou quantidade | RED 4, RED 5 e conservação em `app/folha/tests/test_pdf_export_conservacao.py:85-107` |

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/services/faltas_de_hoje.py:33` | 5 | |
| `app/ponto/services/deslogados.py:153` | 3 | |
| `app/ponto/management/commands/gerar_celulas.py:128` | 1 | |
| `app/folha/rubricas.py:11` | 7 | |
| `app/folha/pdf_export.py:86` | 8 | |
| `app/ponto/tests/test_faltas_de_hoje_adesao.py:35` | | 10 |
| `app/ponto/tests/test_lista_viva_dos_deslogados.py:128` | | 10 |
| `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402` | | 10 |
| `app/escala/tests/test_t2_lampadas.py:19` | | 1 |
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:264` | | 1 |
| `app/folha/tests/test_pdf_export_conservacao.py:238` | | 18 |
| `app/folha/tests/test_rescisao_gaveta_txt.py:62` | | 8 |
| **Total estimado** | **24/25** | **58/60** |

Estimativa sem diff construído [nao verificado].

### Pronto para pousar

- Cinco destinos registrados no mapa.
- REDs pelo motivo certo e defeitos plantados detectados.
- Guarda verde e suíte do comboio verde. [nao verificado]
- DNA inteiro equivalente em todas as escalas ativas na sombra.
- Zero diferença de folha nas competências abertas.
- Aviso ao Ronald com número de pessoas, minutos e descrições afetadas.
- Leitura final no opus com APROVA-DIFF.

`x_1_aval.txt:20-23` (anexo), `CLAUDE.md:22-65,161-179`.

**LEI-AKITA:** origem=cinco lugares da tabela inicial, testemunha=juízes existentes, RED=cinco casos acima, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico. `CLAUDE.md:67-75`, `app/docs/GLOSSARIO.md:12`

Leitura concluída. Nenhum arquivo alterado.

_3345 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
