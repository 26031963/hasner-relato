# CODEX-ESTADO

> Ultima resposta processada: **28/11/2026 18:05** · publicado em **28/11/2026 18:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/11 18:05 · sessao f061f6ef8b29 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

**REPROVADO.** Na cópia entregue, o juiz sem flags imprime `RAIAS AUSENTE` e sai com rc `1` antes das três listas. Mesmo com `RAIAS` instalada, o frescor aceita um commit separado e certifica em `HEAD` uma linha que o juiz consome da árvore de trabalho. Também reproduzi um `PAREI` de censo na segunda linha útil que cala a cabeça no vigia sem ser consultado pelo Stop, e uma variante com crase que derruba a chamada. `app/docs/BACKLOG.md:8`, `bin/rc_sem_colher.py:251`, `bin/rc_sem_colher.py:262`, `bin/rc_sem_colher.py:319`, `bin/rc_sem_colher.py:362`, `bin/hook_stop_fila1.py:847`

Os blobs dos dois arquivos conferem com o diff fornecido. Conferi a sintaxe Bash e executei sondas em memória, só em leitura. O selo integral cria fixtures e mutantes em disco, portanto sua execução integral fica [nao verificado]. Histórico do hash, instalação de `RAIAS` na árvore viva, `vercodex` instalado e ocorrências em produção ficam [nao verificado]. `bin/tests/test_rc_sem_colher.sh:62`, `bin/tests/test_rc_sem_colher.sh:69`, `bin/tests/test_rc_sem_colher.sh:570`

### 1. Procedentes da triagem

| Item | Veredito |
|---|---|
| 1. Censo sem prova | **Curado no literal, parcial na integração.** `_parei_nomeia` exige `prova == ''` e ID exato. Depois, extrai o ID da linha anterior à normalização feita pela prova. Essa segunda leitura quebra no caso de crase e espaço descrito abaixo. `bin/rc_sem_colher.py:258`, `bin/hook_stop_fila1.py:822` |
| 2. Topo inteiro | **Curado para o histórico da cópia.** `_pareis_do_topo` chama `H._topo` sobre o texto em memória. As linhas históricas 45, 89 e 113 ficam fora. `ociosas` consulta a faixa e as duas linhas da janela, enquanto o Stop usa a primeira para decidir a parada. `bin/rc_sem_colher.py:251`, `bin/rc_sem_colher.py:304`, `bin/hook_stop_fila1.py:847`, `app/docs/RELATO.md:45`, `app/docs/RELATO.md:89`, `app/docs/RELATO.md:113` |
| 3. JSON antes da meta | **Curado para a troca reproduzida.** `_lease_viva` toma meta, chama `_jsons_da_obra`, sonda o flock e fecha a meta no `finally`. Ainda há uma janela de atribuição errada se o novo titular abortar antes de publicar, descrita no item 3. `bin/rc_sem_colher.py:269`, `bin/rc_sem_colher.py:281`, `bin/codex_pergunta.sh:418`, `bin/codex_pergunta.sh:555` |
| 4. Bytecode vacuamente verde | **Curado.** A flag vem antes dos imports locais. O caso exige rc `3`, a linha de ociosidade e ausência de `__pycache__`. O mutante que sai antes dos imports perde rc e linha. `bin/rc_sem_colher.py:79`, `bin/tests/test_rc_sem_colher.sh:506`, `bin/tests/test_rc_sem_colher.sh:653` |
| 5. Relógio sem mordida | **Curado para a regressão em `ociosas`.** `main` lê `time.time()` uma vez e passa o mesmo instante às três listas. O novo caso combina idade exata de 601 s com exclusão aos 600 s. O mutante antigo ligado ao resumo ainda pode passar com um relógio errado. `bin/rc_sem_colher.py:371`, `bin/tests/test_rc_sem_colher.sh:425`, `bin/tests/test_rc_sem_colher.sh:473`, `bin/tests/test_rc_sem_colher.sh:644`, `bin/tests/test_rc_sem_colher.sh:664` |
| 6. Textos | **Parcial.** A chamada sem flags está corrigida no docstring e no `OK` do selo. O topo do docstring limita as ocorrências à grade, mas a descrição da função e o `OK` ainda usam a formulação ampla sobre ocorrências reais. O comentário do teste ainda diz que censo cala sem mencionar a prova. `bin/rc_sem_colher.py:4`, `bin/rc_sem_colher.py:20`, `bin/rc_sem_colher.py:159`, `bin/rc_sem_colher.py:173`, `bin/tests/test_rc_sem_colher.sh:51`, `bin/tests/test_rc_sem_colher.sh:668` |

### 2. Mesmo recorte, decisões diferentes

- **Strip e crases.** Os dois passam por `_util_do_topo`, que faz `strip()` seguido de `lstrip('`')`. A prova de censo volta a fazer `strip().strip('`')`. Um literal entre crases, sem espaço depois da crase inicial, cai na janela por causa da crase final e pode ser provado pelos dois na primeira posição. Com um espaço entre a crase inicial e `PAREI:`, o Stop deixa de chamar a prova. O vigia chama a prova, ela pode devolver `''`, e o `.group(1)` sobre a linha com espaço inicial levanta `AttributeError`. Reproduzi com a prova de produtor controlada em memória. `bin/hook_stop_fila1.py:478`, `bin/hook_stop_fila1.py:544`, `bin/hook_stop_fila1.py:826`, `bin/hook_stop_fila1.py:858`, `bin/rc_sem_colher.py:262`
- **Faixa e janela.** `lei: anterior` na primeira linha útil, seguida de `PAREI: censo-OB-A | espera Codex` com produtor provado, cala `OB-A` no vigia. O Stop consulta a faixa e a primeira linha útil, então ignora esse censo na segunda. No sentido inverso, um censo provado de `OB-B` na faixa pode liberar o Stop sem calar a cabeça `OB-A`, como exige a restrição à própria obra. Há ainda uma borda compartilhada no recorte. Se antes de `# RELATO` só houver faixa, `_topo` pula o título e pode entregar um `PAREI` histórico logo abaixo como primeira linha útil. Reproduzi os dois recortes em memória. `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:847`, `bin/rc_sem_colher.py:251`, `bin/rc_sem_colher.py:264`, `bin/rc_sem_colher.py:310`
- **PAREI comum.** O Stop examina a primeira linha, exige `!`, exclui CLEAR, COTA e SONDA, e procura o ID do item em curso na linha toda. O vigia aceita uma parada sem `!`, veta `RESPONDIDA por` e corta no separador exato ` | `. A distinção entre parada da obra e devolução do turno explica parte da diferença. Há falso silêncio demonstrável: `PAREI: OUTRA |espera Ronald sobre OB-A` cala `OB-A`, pois o separador sem espaço deixa a menção no trecho julgado como trava. No outro sentido, `PAREI: ! OUTRA | espera Ronald sobre OB-A` satisfaz `_parei_do_em_curso` com `OB-A` em curso, enquanto o vigia lista `OB-A`. `CLAUDE.md:276`, `bin/hook_stop_fila1.py:1550`, `bin/hook_stop_fila1.py:1577`, `bin/hook_stop_fila1.py:1613`, `bin/rc_sem_colher.py:265`

### 3. Ordem de trava e admissão

- **Entrada normal: meta → vaga.** O wrapper segura a meta antes de lançar o titular, que tenta as vagas. Na autorização e no fecho, o wrapper pode pedir meta enquanto o titular já segura vaga. O vigia usa `LOCK_NB` na vaga e fecha a sondagem antes de soltar meta, então esse cruzamento não cria um ciclo de espera nem um `SEM_VAGA` falso pela entrada protegida. Uma invocação direta do titular ignora essa serialização. `bin/codex_pergunta.sh:407`, `bin/codex_pergunta.sh:499`, `bin/codex_pergunta.sh:757`, `bin/codex_admissao.py:95`, `bin/codex_admissao.py:188`, `bin/codex_admissao.py:244`, `bin/codex_admissao.py:312`, `bin/rc_sem_colher.py:290`
- **Atraso real é possível.** A meta fica com o vigia durante as aberturas e a leitura dos JSONs. I/O demorado ou suspensão do processo pode fazer a admissão ou a autorização esgotar o prazo e devolver `75 META_OCUPADA`. Se a meta já estiver presa, o vigia lista sem sondar. Se estiver ausente, o vigia retorna `False` antes de olhar as vagas e o wrapper recusa nova admissão com `2 PRE_CHECK`. Se a meta sumir depois do `isfile`, a abertura pode levantar. Remover a meta também não solta uma vaga já detida. `bin/rc_sem_colher.py:274`, `bin/rc_sem_colher.py:286`, `bin/codex_pergunta.sh:491`, `bin/codex_pergunta.sh:501`, `bin/codex_pergunta.sh:757`, `bin/codex_vagas.conf:2`, `bin/codex_admissao.py:297`
- **A meta não garante a identidade do titular em todo caminho.** A deixa um JSON residual. B toma o mesmo `k`, mas é recusada pelo portão antes de publicar seu JSON. O wrapper fecha o pipe e sai, liberando a meta. Até o titular processar o EOF, o flock pode continuar preso com o JSON de A. O vigia aceita essa combinação, inclusive com `fechou` preenchido. A aceitação da combinação foi reproduzida em memória. A ocorrência dessa sequência no ambiente vivo fica [nao verificado]. `bin/codex_pergunta.sh:384`, `bin/codex_pergunta.sh:418`, `bin/codex_pergunta.sh:526`, `bin/codex_pergunta.sh:543`, `bin/codex_pergunta.sh:555`, `bin/codex_admissao.py:273`, `bin/rc_sem_colher.py:276`, `bin/rc_sem_colher.py:294`

### 4. Escritores, leitores e ESMERIL-SEMÂNTICA

| Campo | Escritor, leitor e significado |
|---|---|
| `RAIAS` e ponteiro | O escritor previsto é o mesmo commit que move o ponteiro manual. `gerar_backlog.py` republica a janela do ponteiro até `OBRAS:FIM`, preservando `RAIAS` quando ela está dentro da janela. O Stop lê o alvo do ponteiro. O vigia lê nomes, IDs e ordem de `RAIAS` e usa o ponteiro como referência do frescor. A fixture escreve os dois e também os edita em commits separados. Escritor efetivo de `RAIAS` na árvore viva [nao verificado]. `bin/rc_sem_colher.py:37`, `bin/rc_sem_colher.py:211`, `bin/rc_sem_colher.py:319`, `bin/gerar_backlog.py:103`, `bin/gerar_backlog.py:119`, `bin/hook_stop_fila1.py:265`, `bin/tests/test_rc_sem_colher.sh:69`, `bin/tests/test_rc_sem_colher.sh:405` |
| Células `OBRAS` | A sessão registra as linhas à mão. `backlog_estado.py` localiza `[1]` e grava `[3]`. O Stop lê `[1]` como ID, usa o tachado de `[2]` ou `[3]` e o estado de `[3]`. O vigia reutiliza `_item_fechado` e publica `[3]` como `passo=`. A outra tabela chama `[3]` de `portao`. Em L097, `[3]` descreve a regra e `[4]` traz a sequência de ações. **Há dupla semântica.** `CLAUDE.md:494`, `bin/backlog_estado.py:32`, `bin/backlog_estado.py:58`, `bin/hook_stop_fila1.py:175`, `bin/hook_stop_fila1.py:275`, `bin/rc_sem_colher.py:239`, `bin/rc_sem_colher.py:314`, `app/docs/BACKLOG.md:727`, `app/docs/BACKLOG.md:1328`, `app/docs/BACKLOG.md:2199` |
| Topo do `RELATO` | A sessão escreve a trava e quem espera. `disjuntor` produz a linha literal de censo e `esteira_vigia.no_topo` a publica sob trava. `disco_estado` grava sua linha de máquina abaixo da janela pela mesma porta. Leem Stop, B3, handoff, alarme da sessão e vigia. A linha pode declarar espera da obra, servir de evidência para devolver o turno ou ter virado histórico. A posição e a prova mudam o efeito. `CLAUDE.md:276`, `bin/disjuntor.py:322`, `bin/disjuntor.py:334`, `bin/disjuntor.py:770`, `app/core/esteira_vigia.py:865`, `bin/disco_estado.py:413`, `bin/hook_stop_fila1.py:847`, `bin/handoff_sessao.sh:139`, `bin/alarme_sessao_ociosa.py:119`, `bin/rc_sem_colher.py:251` |
| `vaga.k.json` | O wrapper escreve `abre`, `inicia` e `fecha` por troca atômica. `obra` vem de `CODEX_OBRA`. O wrapper relê o registro anterior para arquivar, conferir `id_chamada` e revalidar insumos. O vigia lê só `obra` e infere `k` pelo nome. `codex_vagas_estado.py` lê `vagas.log`. **A projeção diagnóstica passa a atribuir o flock a uma obra.** `bin/codex_pergunta.sh:118`, `bin/codex_pergunta.sh:241`, `bin/codex_pergunta.sh:250`, `bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:295`, `bin/codex_vagas_estado.py:4`, `bin/rc_sem_colher.py:269` |
| `vaga.k` | O Code provisiona o inode. Titular e executor seguram o flock por descritor. A admissão sonda `1..3` e considera a gêmea legada para `k=1`. O vigia sonda os inodes selecionados pelo JSON. O bit significa posse, inclusive antes de `GO` e depois de `RC`. A sonda também o toma brevemente. `bin/codex_admissao.py:33`, `bin/codex_admissao.py:37`, `bin/codex_admissao.py:188`, `bin/codex_admissao.py:235`, `bin/codex_admissao.py:273`, `bin/codex_admissao.py:297`, `bin/rc_sem_colher.py:294` |
| `meta.lock` | O Code provisiona o inode. Wrapper, `pausar.sh` e vigia tomam o flock. O conteúdo do arquivo não entra no veredito. Meta presa sinaliza exclusão mútua, que pode ser admissão, autorização, fecho, pausa ou outra sondagem. `bin/codex_pergunta.sh:407`, `bin/codex_pergunta.sh:491`, `bin/codex_pergunta.sh:499`, `bin/codex_pergunta.sh:757`, `bin/pausar.sh:23`, `bin/rc_sem_colher.py:287` |
| `mtime` de `logs/<OBRA>` e dos arquivos | O filesystem atualiza o `mtime` do diretório quando mudam suas entradas diretas. O wrapper é produtor demonstrável quando publica um `.rc` por temporário e rename no caminho da obra. O vigia usa o `mtime` dos diretórios para o corte de 24 h e o maior `mtime` dos arquivos elegíveis para `idade=`. O Stop usa avanço de `mtime` de arquivo como prova de produtor, e a espera lê `ctime` para detectar publicação. **Atividade inferida, idade do diretório e publicação são fatos distintos.** Outros produtores reais [nao verificado]. `bin/codex_pergunta.sh:577`, `bin/rc_sem_colher.py:128`, `bin/rc_sem_colher.py:303`, `bin/hook_stop_fila1.py:693`, `bin/disjuntor.py:2018` |

No restante do diff, o wrapper escreve `chamada=`, `rc=` e `fim=` no recibo. O vigia extrai `rc` e ignora a identidade `chamada=`. A sessão escreve `colhido` ou `superado`. O `HH:MM` do `mtime` serve para exibição e para identificar o recibo, então uma reescrita no mesmo caminho e minuto pode herdar a marca. O `HH:MM` da própria linha de colheita serve para inferir o prazo de `SEM PROXIMA`. `bin/codex_pergunta.sh:577`, `CLAUDE.md:340`, `bin/rc_sem_colher.py:89`, `bin/rc_sem_colher.py:114`, `bin/rc_sem_colher.py:165`, `bin/rc_sem_colher.py:195`

### 5. Mordida dos casos e mutantes

| Caso | Resultado da conferência |
|---|---|
| `parei_censo` e `parei_censo_vivo` | **Mordem.** Com prova controlada em memória, sem produtor o original lista e `censo-sem-prova` cala. Com produtor provado, ocorre o inverso com `censo-ignorado`. A fixture positiva lança um Bash com caminho e ambiente esperados e aguarda 0,3 s. A execução real dessa fixture fica [nao verificado]. Ela usa o literal na faixa, deixando as divergências da janela e das crases descobertas. `bin/tests/test_rc_sem_colher.sh:410`, `bin/tests/test_rc_sem_colher.sh:434`, `bin/tests/test_rc_sem_colher.sh:480`, `bin/tests/test_rc_sem_colher.sh:637` |
| `parei_fundo` | **Morde.** Duas linhas úteis ocupam a janela e a terceira calaria a cabeça com o mutante do topo inteiro. Reproduzi a mudança de rc `3` para `0`. A borda com somente faixa antes do título fica descoberta. `bin/tests/test_rc_sem_colher.sh:436`, `bin/tests/test_rc_sem_colher.sh:482`, `bin/tests/test_rc_sem_colher.sh:633`, `bin/hook_stop_fila1.py:526` |
| `lease_troca` | **Morde a ordem da leitura.** O teste mantém o flock preso e troca A por B dentro de `_tenta`. Na sonda equivalente em memória, o original lista A e o mutante cala A. O caso cobre a publicação bem-sucedida simulada, deixando o aborto antes de publicar descoberto. `bin/tests/test_rc_sem_colher.sh:441`, `bin/tests/test_rc_sem_colher.sh:452`, `bin/tests/test_rc_sem_colher.sh:483`, `bin/tests/test_rc_sem_colher.sh:643` |
| `bytecode` | **Morde.** O mutante de saída precoce executou zero imports e devolveu rc `0`. O mutante de gravação chegou aos imports com a proteção desligada na sonda. A materialização do cache na fixture fica [nao verificado]. `bin/rc_sem_colher.py:79`, `bin/tests/test_rc_sem_colher.sh:506`, `bin/tests/test_rc_sem_colher.sh:653` |
| `relogio-proprio` | **Morde, com dependência do relógio de parede.** Em memória, `+0,01 s` já acrescentou `OB-I`; com o mesmo instante da fixture o mutante passou. O mutante antigo `relogio-de-parede`, preso a `caso_resumo`, ainda aceitou `+20 min` nas contagens conferidas. `bin/tests/test_rc_sem_colher.sh:315`, `bin/tests/test_rc_sem_colher.sh:421`, `bin/tests/test_rc_sem_colher.sh:425`, `bin/tests/test_rc_sem_colher.sh:473`, `bin/tests/test_rc_sem_colher.sh:644`, `bin/tests/test_rc_sem_colher.sh:664` |

### 6. Descartes e linhas `lei:`

- **RAIAS ausente e edição separada.** A origem alegada da cópia anterior a `8206ad429` e a instalação na árvore viva ficam [nao verificado]. A fixture própria testa o ramo de erro, mas o executável entregue fica sem as três listas. Aceitar edição posterior caracteriza fielmente o código e mantém a violação do mesmo commit. Com a linha idêntica, o `blame` pode continuar atribuindo a origem ao commit antigo. Tocar o arquivo sem mudar o conteúdo da linha no commit não resolve a comparação. `app/docs/BACKLOG.md:8`, `bin/rc_sem_colher.py:323`, `bin/rc_sem_colher.py:333`, `bin/rc_sem_colher.py:364`, `bin/tests/test_rc_sem_colher.sh:69`, `bin/tests/test_rc_sem_colher.sh:405`, `bin/tests/test_rc_sem_colher.sh:494`
- **Árvore de trabalho, parser e prazo.** Os descartes escondem cabeças. Um `RAIAS` local vazio pode passar sob o frescor do `HEAD`. `<!-- RAIAS: qualquer -->` vira uma raia sem IDs e pode devolver rc `0` se as demais listas estiverem vazias. Quanto ao prazo, com 599 s na entrada e nenhum `.rc` novo, o laço termina no teto de 300 s sem listar a cabeça. Os 600 + 300 s pressupõem que alguém chame o juiz de novo. Além disso, o relógio mede escrita de arquivo. Uma escrita recente adia o aviso mesmo sem job ou `PAREI`. O RED começa aos 20 min e cobre só o aviso na entrada. `bin/rc_sem_colher.py:211`, `bin/rc_sem_colher.py:303`, `bin/rc_sem_colher.py:362`, `bin/disjuntor.py:2020`, `bin/tests/test_rc_sem_colher.sh:495`, `app/docs/BACKLOG.md:2264`
- **JSON ilegível e meta presa.** O traceback é alto e ainda impede a entrega das três listas. Um JSON inválido de outra obra basta, pois o juiz precisa desserializá-lo para descobrir `obra`. Meta presa escolhe o lado de listar cedo e não cala a cabeça, mas pode listar com lease legítima viva. A autorização alegada no RELATO das 17:02 fica [nao verificado]. `bin/rc_sem_colher.py:274`, `bin/rc_sem_colher.py:292`, `bin/rc_sem_colher.py:375`, `bin/tests/test_rc_sem_colher.sh:488`
- **Passo, job da pista e caracterização antiga.** O limite do `passo=` deixa o requisito aberto quando `[3]` é estado ou regra. Job da pista sem escrita local produz aviso cedo, embora o runner tenha ID e estado próprios. O teste antigo do `.rc` com lease confirma o flock antes de iniciar a espera, e seu mutante filtra pelo texto do JSON. Ele pode cair mesmo com o flock já solto na hora em que o juiz lê. `app/docs/BACKLOG.md:2199`, `app/docs/BACKLOG.md:2264`, `bin/rc_sem_colher.py:52`, `bin/rc_sem_colher.py:314`, `bin/suite.sh:383`, `bin/suite.sh:453`, `bin/tests/test_rc_sem_colher.sh:366`, `bin/tests/test_rc_sem_colher.sh:665`

### 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| 2º juiz que duplica juiz registrado | **Parcial.** Reusa o recorte, a prova e o fechamento. Reimplementa a seleção da evidência de parada e extrai de novo o ID do censo. A pergunta sobre devolver o turno continua distinta da ociosidade da cabeça. `bin/rc_sem_colher.py:239`, `bin/rc_sem_colher.py:251`, `bin/rc_sem_colher.py:262`, `bin/hook_stop_fila1.py:847`, `bin/hook_stop_fila1.py:1550` |
| 2º escritor fora da porta | **Permitido pelo selo.** O diff não introduz escritor de conteúdo de produção. A alteração independente de `RAIAS` passa, e a árvore de trabalho pode fornecer outra linha sob o mesmo carimbo. `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:362`, `bin/tests/test_rc_sem_colher.sh:407`, `bin/tests/test_rc_sem_colher.sh:494` |
| Relógio lido fora da borda | **Ausente no juiz.** As listas recebem o mesmo `agora`. A prova de processo e o flock são observações posteriores. `bin/rc_sem_colher.py:310`, `bin/rc_sem_colher.py:371`, `bin/hook_stop_fila1.py:796` |
| Derivação paralela de fonte única | **Presente.** O vigia refaz a localização e divisão de `OBRAS`, reconhece o ponteiro por um prefixo que o Stop pode rejeitar e separa o texto consumido da revisão certificada. `bin/rc_sem_colher.py:94`, `bin/rc_sem_colher.py:223`, `bin/rc_sem_colher.py:323`, `bin/rc_sem_colher.py:362`, `bin/hook_stop_fila1.py:265` |
| Selo ou RED sem mordida | **Presente em pontos específicos.** A travessia dos 600 s, a instalação da linha e as divergências de censo ficam descobertas. O arnés aceita qualquer falha do caso mutado, e o mutante de `RAIAS AUSENTE` pode morrer pela troca de diagnóstico enquanto ainda sai com rc `1`. `bin/disjuntor.py:2020`, `bin/tests/test_rc_sem_colher.sh:480`, `bin/tests/test_rc_sem_colher.sh:492`, `bin/tests/test_rc_sem_colher.sh:500`, `bin/tests/test_rc_sem_colher.sh:581`, `bin/tests/test_rc_sem_colher.sh:650` |
| Ordem de trava | **Sem deadlock na ordem analisada.** Há nova contenção da meta e persiste a janela de identidade em aborto pré-publicação. `bin/codex_admissao.py:95`, `bin/codex_admissao.py:273`, `bin/codex_pergunta.sh:418`, `bin/codex_pergunta.sh:555`, `bin/rc_sem_colher.py:290` |
| Pouso antes do pré-requisito | **Pouso deste hash [nao verificado].** O item ainda diz depois d

[truncado em 20000 de 21118 caracteres]

## 28/11 18:03 · sessao 8317d747da3d · E4D-CONTRATO-ROTA-B · construtor · origem=Code

**Resumo — E4D-CONTRATO-ROTA-B c1**  
O cartão do admin lê os carimbos vigentes da composta no GET e no HTMX. `templates/chamados/partials/_pergunta_card.html:20–44` · `chamados/views.py:394–413`  
O POST devolve o `ato_em` da `RESPOSTA` que gravou, capturado sob a trava. `chamados/services/disputa_emissao.py:1489–1496,1564–1572` · `api/views.py:2652–2665`  
O achado da catraca do fio deixou de morder na leitura estática do HEAD. `chamados/services/fio.py:213–225` · `chamados/tests/test_e4c_f5_selo_catraca.py:332–349`

### O que já estava no HEAD e o que mudou

- **Cartão.** O HEAD já tinha `PerguntaDisputa.respondida` delegando ao C21 com a composta. O GET já carregava `decisoes` e filtrava pelo C6. O cartão ainda exibia os carimbos da pergunta. O filtro `resposta_composta` agora delega a `DecisaoPergunta.composta`, e o cartão usa o resultado para opacidade, selo, hora da resposta e abertura das ações. `chamados/models.py:3974–3981,4660–4669` · `chamados/services/acoes_chamado.py:345–358` · `chamados/templatetags/chamados_tags.py:144–147` · `templates/chamados/partials/_pergunta_card.html:20–44`
- **HTMX.** O HEAD já renderizava o mesmo parcial após buscar a pergunta pelo PK. Acrescentei o carregamento de `decisoes` e o valor preguiçoso de `folha_julga_pontualidade`, seguindo o GET. O bloco de ações pode voltar a renderizar depois da devolução e usa esse valor ao montar a frase. `chamados/views.py:394–413,507,524` · `chamados/services/acoes_chamado.py:409–422` · `chamados/templatetags/chamados_tags.py:174–182` · `templates/chamados/partials/_pergunta_card.html:43–44`
- **Recibo.** A E4C já gravava a projeção e o ato juntos via `registrar(..., projecao=...)`. O POST do HEAD serializava `p.respondida_em`. A porta agora captura `ato_em` do último objeto devolvido por `registrar`, a `RESPOSTA` acrescentada por este pedido, ainda no `atomic` externo. A API pede esse retorno e o serializa diretamente. `chamados/models.py:4815–4828,4841–4844` · `chamados/services/disputa_emissao.py:1489–1496,1564–1572,1619–1629` · `api/views.py:2652–2665`
- **Catraca.** `espera_o_texto_do_colaborador(p)` já compõe localmente, e o montador chama a função com a pergunta. O visitante AST retornou zero alertas na fonte atual. O RED condicional do achado 2 fica dispensado nesta base. `chamados/services/fio.py:213–225,441–445` · `chamados/tests/test_e4c_f5_selo_catraca.py:76–85,332–349`
- **Divergência do anexo.** O modal do HEAD ainda referencia `perg.respondida_em` e `perg.validada_em`. Mantive a edição de apresentação no cartão do admin e na sua rota HTMX, o recorte pedido. `templates/chamados/partials/modal_fio.html:217–229,345–346` · `templates/chamados/partials/_pergunta_card.html:20–44` · `chamados/views.py:394–413`

### Quem escreve e quem lê

| Campo ou valor | Escritor e leitores |
|---|---|
| `decisoes`, `ato`, `ato_em`, `ato_texto`, `resposta_mantem_validacao` | A porta humana fornece a `RESPOSTA` e o instante. A validação e a devolução vêm de `validacao.py`. `DecisaoPergunta.registrar` persiste o lote. O redutor lê a sequência, a tarefa do dia recorta por `ato_em`, o modal lê o instante e o texto no histórico e o recibo lê o `ato_em` da linha devolvida. `chamados/services/disputa_emissao.py:1531–1534,1567–1572` · `chamados/services/validacao.py:164–179,388–398` · `chamados/models.py:4577–4596,4827–4844` · `chamados/services/tarefa_do_dia.py:388–403` · `templates/chamados/partials/modal_fio.html:204–214` |
| `validada_em` e `respondida_em` vigentes, `respondida` e texto exibido | `DecisaoPergunta.composta` entrega os instantes reduzidos e o texto da projeção. O cartão lê os instantes, o C21 decide `respondida`, e `resposta_display` continua lendo o texto da sequência para aplicar os rótulos. O C6 e a materialização também leem a composta. O GET da API serializa o instante vigente. `chamados/models.py:3974–3981,4001–4028,4660–4669` · `chamados/juizes.py:1499–1521,1644–1653` · `chamados/services/materializacao.py:2316` · `templates/chamados/partials/_pergunta_card.html:20–44` · `api/views.py:2579–2581` |
| Contexto do cartão e `com_recibo` | GET e HTMX fornecem `perg`, `pode_agir` e `folha_julga_pontualidade`. O parcial e `leitura_da_resposta` os consomem. Só a API solicita `com_recibo=True`. Web, declarações de hora e correção administrativa continuam com `(True, None)` no sucesso padrão e `(False, erro)` na recusa. `chamados/services/acoes_chamado.py:409–422` · `chamados/views.py:406–410,1282–1284` · `templates/chamados/partials/_pergunta_card.html:20,43–44` · `api/views.py:2652–2665` · `chamados/services/disputa_emissao.py:1471–1480,1572,1619–1629` · `chamados/services/declaracao_texto.py:447,729` · `chamados/services/acoes_disputa.py:442–447` |

### REDs para o Opus

1. **Cartão no GET e no HTMX.** Monte uma pergunta viva e acionável em disputa aberta, com resposta em T1, `VALIDACAO` em T2 e `DEVOLUCAO` em T3, mantendo na fixture `validada_em=T2` na coluna. Confirme como pré-condição que a composta tem resposta e validação vazia. No GET e no POST real de `validar_pergunta` com `HX-Request: true`, inspecione o HTML de `#pergunta-<pk>`. No POST, interponha a devolução antes de `_resp_card`, preservando o fragmento sem outra validação na fixture. Exija “aguardando validacao”, a resposta e os formulários de ação, com ausência de `opacity:.55` e do selo de validada. **Mutantes** — voltar os três usos de `validada_em` à coluna do ORM ou retirar o contexto `folha_julga_pontualidade` do HTMX. Para cobrir também a hora, use um carimbo residual de resposta anterior a T1 e exija a hora de T1. `chamados/models.py:4514–4532,4585–4594` · `chamados/views.py:394–413,488–507,555–557` · `templates/chamados/partials/_pergunta_card.html:20–44,101–125`
2. **Recibo após mudança posterior.** Faça o POST como o colaborador e identifique a linha `RESPOSTA` que ele grava em T1. Entre a saída da porta e a montagem do JSON, grave pela porta uma segunda resposta em T2 ou, em outro subcaso, uma `REABERTURA` em T2. Confirme em instância fresca que a composta passou a T2 ou a `None`, e exija HTTP 200 com `respondida_em == ato_do_primeiro_post.ato_em.isoformat()` nos dois casos. **Mutantes** — compor de novo após a porta ou voltar a serializar `p.respondida_em`. Para o segundo mutante, atualize também a instância entregue ao primeiro pedido com `refresh_from_db()` nessa janela, pois a escrita feita por outra instância sozinha não altera o objeto já carregado. `api/urls.py:93` · `api/views.py:2652–2665` · `chamados/services/disputa_emissao.py:1564–1572,1665–1683,1699–1706`

### Schema

A c1 usa o retorno existente de `registrar` e dispensa schema. Para **C11**, a especificação ao Opus é um `DecisaoPergunta.pedido_id` persistido no ato, anulável para o histórico sem chave comprovada, com unicidade por pergunta e chave nos atos sujeitos a retry. A porta da operação fornece a chave e consulta o ato correspondente sob a trava do dono antes de gravar outra linha. A migração deve suceder a folha atual `0058`. O formato da chave no pedido está [nao verificado]. `docs/PROMPTS.md:2950` · `docs/BACKLOG.md:1929` · `chamados/models.py:4377–4385,4815–4828` · `chamados/migrations/0058_decisao_entrada_do_ato_historico.py:23–31`

Para **C44**, o modo `--aplicar-respostas-da-projecao` do backfill deve ler as respostas sem linha correspondente pelo critério existente e persistir os atos de estoque via `registrar`, sem acordar a célula e respeitando o veto de competência entregue. A leitura da sequência passa a consumir as linhas gravadas. `docs/RELATO.md:763,15275` · `chamados/management/commands/backfill_decisoes_pergunta.py:1–24,44–68` · `chamados/models.py:4548–4558,4841–4844`

Checagem local restrita à sintaxe Python, ao visitante AST e a `git diff --check`. Suíte Django, execução dos REDs, concorrência real e produção [nao verificado]. [nao verificado]

## 28/11 17:53 · sessao ce32546d9b53 · C7-TELA-ADMIN-ENCERRA · censo · origem=Code

**Resumo**  
O AST da cópia encontrou 4 chamadas de `fechar_por_admin`, 15 de `fechar` da disputa, 16 de `pode_fechar`, 13 de `fio_vivo` e 56 de `pergunta_viva` em produção. Seis já passam `agora`. Os sítios estão no §1.  
A seleção integral do POST só existe em memória. A trilha grava a parte viva da seleção e pode faltar. Para o reenvio exato, o conjunto precisa ser persistido junto com o fechamento. `app/chamados/models.py:2137`, `app/chamados/models.py:2186`, `app/chamados/models.py:2280`, `app/core/observ.py:124`  
O instante da borda deve chegar às duas guardas de seleção, ao C7 final e ao carimbo da pergunta. `fechada_em` tem um leitor que ordena fechamentos pelo instante gravado. `app/chamados/models.py:2186`, `app/chamados/models.py:2250`, `app/chamados/models.py:2273`, `app/chamados/juizes.py:1492`, `app/chamados/services/fio.py:171`  
Para os cinco vizinhos, a forma compatível é aceitar `agora` opcional e omitir a palavra-chave no caminho legado. No perímetro informado, a sobreposição é `chamados/models.py` com E4C. `app/chamados/juizes.py:1619`, `app/chamados/tests/test_disputa_s127.py:40`, `app/chamados/tests/test_e4b_classe_e_memoria.py:324`, `app/chamados/tests/test_o261e_f2_fila.py:248`, `app/chamados/models.py:2072`

## 1. Censo por AST

Contei sítios de chamada nos `.py` da cópia, incluindo comandos, apelidos de import, reexportação de `pergunta_viva` por `models` e delegações de teste identificáveis. Uma linha com dois nós de chamada conta duas vezes. A tabela `Produção` designa código fora de `tests/`. Chamadas montadas em tempo de execução por resolução dinâmica geral ficam [nao verificado]. Exemplos de inclusão e exclusão são a reexportação, o espião que chama a função real e o `fechar` de `ChamadoColaborador`, que tem definição própria. `app/chamados/models.py:4830`, `app/chamados/tests/test_c7_tela_admin_encerra.py:66`, `app/chamados/models.py:471`

| Alvo | Produção | Teste e apoio | Passa `agora=` explicitamente | [nao verificado]
|---|---:|---:|---:|
| `PerguntaDisputa.fechar_por_admin` | 4 | 22 | 0 / 0 |
| `DisputaSupervisao.fechar` | 15 | 50 | 0 / 0 |
| `DisputaSupervisao.pode_fechar` | 16 | 17 | 0 / 0 |
| `fio_vivo` | 13 | 9 | 0 / 0 |
| `pergunta_viva` | 56 | 274 | 6 / 16 |
| **Total dos sítios abaixo** | **104** | **372** | **6 / 16** |

### Produção

Os caminhos nas listas partem de `app/`. `A` passa `agora=`. `H` passa só `hoje=`. `I` identifica um instante disponível no próprio caminho, cuja origem está indicada após a lista. `B` identifica onde chegaria o instante do POST c3. Cada sítio sem marca omite `agora` e precisaria recebê-lo de uma borda ou de um chamador para adotar esse horizonte. Hoje, das cinco assinaturas, só a do C6 aceita `agora`. `app/chamados/models.py:2064`, `app/chamados/models.py:2072`, `app/chamados/models.py:3452`, `app/chamados/juizes.py:911`, `app/chamados/juizes.py:1609`

| Alvo | Sítios |
|---|---|
| `fechar_por_admin` | `chamados/models.py:2250 B`, `chamados/services/validacao.py:556,596`, `ponto/services/veredito_celula.py:195` |
| `fechar` | `api/foto_recebida.py:126`, `chamados/management/commands/encerrar_perguntas_com_fato.py:89`, `chamados/models.py:2297 B,2422 I`, `chamados/reconciliador.py:415,719,1314 I`, `chamados/services/becos.py:61`, `chamados/services/competencia_trancada.py:232`, `chamados/services/disputa_emissao.py:1298,2224`, `chamados/services/materializacao.py:1159 I,2160`, `colaboradores/services/desligamento.py:167 I`, `ponto/services/entrada_sincronizada.py:60` |
| `pode_fechar` | `api/foto_recebida.py:125`, `chamados/models.py:2273 B`, `chamados/reconciliador.py:414,718,1313 I`, `chamados/relatorios_disputa.py:26 I`, `chamados/services/becos.py:35,60`, `chamados/services/competencia_trancada.py:178,227`, `chamados/services/disputa_emissao.py:1292,2223`, `chamados/services/explicador.py:185`, `chamados/services/materializacao.py:1158 I,2143`, `ponto/services/entrada_sincronizada.py:59` |
| `fio_vivo` | `api/foto_recebida.py:123`, `chamados/juizes.py:2584`, `chamados/management/commands/encerrar_perguntas_com_fato.py:84`, `chamados/models.py:2070 B`, `chamados/services/disputa_emissao.py:1436`, `chamados/services/fio.py:210`, `chamados/services/limbo_folgas.py:203`, `folha/previa.py:145`, `ponto/management/commands/emitir_furo_retroativo.py:98 I`, `ponto/management/commands/reconciliar_grade.py:461 I`, `ponto/management/commands/supra_juiz.py:215`, `ponto/services/cartorio.py:1423 I,1701 I` (`_fio_vivo`) |

**`pergunta_viva` em produção**

```text
api/views.py:2640 (_viva_porta)
chamados/juizes.py:1600,1606,1619 B,1762 A,1868,2531
chamados/management/commands/auditar_invariantes_chamados.py:204 (_pv),544 (_viva_i6),864 (_viva_i8),900 (_viva8b),1682,1740,1799,1812 (_viva)
chamados/management/commands/disparar_perguntas_competencia.py:111 H+I (_viva)
chamados/management/commands/migrar_data_evento_dia_do_turno.py:467
chamados/models.py:387,1599,2186 B (_pv),3446,3564 I,3882
chamados/reconciliador.py:401,783,880,1210 I,1749
chamados/services/acoes_chamado.py:358 (_viva)
chamados/services/cobranca.py:242 A
chamados/services/competencia_trancada.py:144,167
chamados/services/disputa_emissao.py:1519 (_viva_sob_a_trava),1941 H,2098,2180 I
chamados/services/fio.py:316,742,758,941,1120,2484,2489
chamados/services/pergunta_no_app.py:65 A,187
chamados/services/relavra_via.py:242 H
chamados/services/tarefa_do_dia.py:633 A,637 A
chamados/services/validacao.py:434 H
chamados/services/vigia_fio.py:764,824
chamados/views.py:1243 (_viva_porta),1414 (_viva_pend)
colaboradores/services/calendario.py:507 A (_pv)
ponto/services/dia_do_colab.py:71
ponto/services/veredito_celula.py:193 (_viva_sob_a_trava)
```

- **Caminho do POST.** A única chamada de produção a `admin_encerra` está na view. O mesmo valor pode seguir para `fechar`, `_guardas`, `fechar_por_admin(quando=agora)` e a releitura final via `pode_fechar` → `fio_vivo` → `pergunta_viva`. Hoje a seleção é refeita sob a trava e o C7 final recebe o universo inteiro da disputa. `app/chamados/views_disputa_admin.py:72`, `app/chamados/models.py:2297`, `app/chamados/models.py:2186`, `app/chamados/models.py:2231`, `app/chamados/models.py:2250`, `app/chamados/models.py:2273`, `app/chamados/models.py:2070`, `app/chamados/juizes.py:1619`
- **Instantes de outros atos.** A retratação já tem `_agora_ret`; o reconciliador de órfãs recebe `agora` opcional; a materialização por ausência e o desligamento já leem um instante próprio. A emissão S128 tem `_agora` para a chamada da linha 2180, mas esse valor nasce dentro de um laço anterior, que pode pular a atribuição. Para o C7 das linhas 2223–2224 seria preciso receber um instante apropriado ao laço final. `app/chamados/models.py:2376`, `app/chamados/models.py:2411`, `app/chamados/reconciliador.py:1279`, `app/chamados/services/materializacao.py:1047`, `app/colaboradores/services/desligamento.py:155`, `app/chamados/services/disputa_emissao.py:2173`, `app/chamados/services/disputa_emissao.py:2206`
- **Instantes de leitores.** `coletar` pode entregar seu instante a `classificar`. `reconciliar_grade` pode encaminhar `_agora_do_ato` a `_relavrar_orfa`. `emitir_furo_retroativo` e o cartório já têm `agora` no corpo. O contador de fio mudo já tem `hoje` e `agora`. `veredito_orfa` tem `agora` e `carimbar` tem `quando`, mas passar este último ao C6 projetaria a pergunta no instante do carimbo, enquanto hoje o juiz lê o estado corrente. `app/chamados/relatorios_disputa.py:35`, `app/chamados/relatorios_disputa.py:54`, `app/ponto/management/commands/reconciliar_grade.py:75`, `app/ponto/management/commands/reconciliar_grade.py:228`, `app/ponto/management/commands/emitir_furo_retroativo.py:47`, `app/ponto/services/cartorio.py:1158`, `app/chamados/management/commands/disparar_perguntas_competencia.py:111`, `app/chamados/management/commands/disparar_perguntas_competencia.py:117`, `app/chamados/reconciliador.py:1202`, `app/chamados/models.py:3549`, `app/chamados/models.py:3564`, `app/chamados/juizes.py:1481`
- **Outros três chamadores do P13.** Os dois ramos da folga validam antes de chamar `fechar_por_admin`. A validação tem carimbo próprio. A porta do fio do dia recebe `data`, o dia do turno. Os três poderiam receber `quando` de seus atos se o contrato desses atos pedisse um instante compartilhado. `app/chamados/services/validacao.py:171`, `app/chamados/services/validacao.py:555`, `app/chamados/services/validacao.py:587`, `app/chamados/services/validacao.py:596`, `app/ponto/services/veredito_celula.py:160`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:195`

### Teste e apoio [nao verificado]

Nos blocos abaixo, os nomes sem diretório partem de `app/chamados/tests/`. `A` indica `agora=` explícito, `H` indica `hoje=`, `C` indica `carga=` sem `agora=` explícito, e `K` indica encaminhamento por `**kwargs`. Em `C`, o C6 extrai o instante de `carga.agora`; em `K`, o sítio pode encaminhar um instante quando o chamador o entrega. Os demais sítios omitem `agora` e poderiam usar um instante da fixture com a assinatura correspondente. `app/chamados/juizes.py:911`, `app/chamados/juizes.py:932`, `app/chamados/tests/test_porta_confere_trava_c2.py:110`, `app/chamados/tests/test_c7_tela_admin_encerra.py:589`

```text
fechar_por_admin
test_e1_v13d_exportada_fora.py:52,106,136,316
test_e1_v5_portas_backfill.py:125,169,242
test_e1_v6_horizonte.py:174,185,201,301,311,325,333,379
test_o261e_f2_porta_carimbo.py:702,756
test_porta_pergunta_identidade.py:197,201,212,246,273

fechar
test_c7_red_minimos.py:137,151,164,179,191,431,434,444,445,447
test_c7_tela_admin_encerra.py:247
test_disputa_ciclo_cumprido.py:19
test_disputa_transicoes.py:64,75,85,93,100
test_e1_v5_ordem_trava.py:185
test_e4b_c12_orm.py:122
test_e4c_f5_guarda_plantio_s144.py:216,298
test_e4c_f5_opus_models.py:164
test_e4c_f5_voltaC_lotes.py:147
test_fio_disputa_resolvido.py:138
test_matriz_guarda_clt.py:66
test_orfas_nao_morre_na_guarda_da_porta.py:173
test_pep_reentrada.py:151 (orig),343
test_porta_confere_trava_c2.py:110 K (real),130,140
test_porta_confere_trava_c2d.py:56 K (real),62,66,137,139,142
test_porta_confere_trava_entrega.py:85
test_porta_disputa_ciclo.py:327
test_q2ja_v2_corte_por_janela.py:121
test_reg_externa_disputa_beco.py:157
test_selo_porta_humana_disputa.py:63,76,88,97,103,104,106,109
test_signals.py:333

pode_fechar
test_bug_par_projetado.py:1262
test_c7_red_minimos.py:367,382
test_c7_tela_admin_encerra.py:179,183
test_e3_10_cura_no_escritor.py:142
test_e3_item1b.py:101
test_e4c_b2_cerca_retratar.py:473
test_e4c_f5_guarda_plantio_s144.py:211,276
test_explicador_disputa.py:175,197
test_fio_disputa_resolvido.py:178
test_porta_confere_trava_c2.py:153
test_porta_confere_trava_c2d.py:80,115
test_pvmuda_carimbo_em_voo.py:78

fio_vivo
cef_c3_sonda.py:27
test_e3_leitores_fio_disputa.py:98
test_e4c_f5_voltaA_lotes.py:173
test_explicador_disputa.py:174
test_o261_fabrica_le_a_lampada.py:57
app/ponto/tests/test_fechar3_troca_escala_gate.py:203,204,253,254

pergunta_viva
test_adesao_por_colab.py:61
test_b2d_resposta_visivel.py:99
test_bug117_marco_no_espelho.py:128,135,143,153
test_c7_red_minimos.py:124
test_c7_tela_admin_encerra.py:66 A (real)
test_cef_c1_episodios.py:101,103
test_cef_c3_integracao.py:40,41,55,58,72
test_competencia_trancada.py:127,134,156,201
test_contract_pergunta_viva.py:135
test_cortes_f2_f9_m4.py:48
test_e1_entradas.py:152
test_e1_v15c2_descarimbo_efeito.py:44,65 K,79 K (_REAL)
test_e1_v6_horizonte.py:553,565
test_e1_v9.py:171,202
test_e2_pergunta_so_ao_c6.py:122,130,155,165
test_e2_tarefa_do_dia.py:1135
test_e3_bloqueantes.py:138 A,140 A
test_e3_c8b_sem_banco.py:290 C,295 H,307 C,308 H,309 C,312 C,321 H,325 C,327 H,346 C,347 H,365 C,366 H,394 C,399 H,428 C,430 H,447 C,448 H,458 C,459 H
test_e3_c8c_sem_banco.py:137 A,138 H
test_e3_item1b.py:84 A
test_e3_leitores_fio_disputa.py:130
test_e3_porta_A_reabrir_nao_planta_segunda.py:168,172
test_e3_portas_tarefa.py:141 K (_real)
test_e3_pos_suite_sem_banco.py:86 A,87 A,88 A,100 A,101 A,110 A,111 A (pv ou env.js)
test_e3_tarefa_admin_sem_banco.py:208 H
test_e4a2_nunca_bateu.py:159 H
test_e4a_relogio_injetado.py:34 H,35 H
test_e4b_c11_orm.py:145,169
test_e4b_c12_orm.py:71,103
test_e4b_c4_orm.py:539
test_e4b_c6_orm.py:83,84,85,86
test_e4c_b2_cerca_retratar.py:157,179,191
test_e4c_f2_leitura_do_ato.py:454,455
test_e4c_f5_a1c_passagem_da_ausencia.py:150
test_e4c_f5_guarda_par_s143.py:49,83
test_e4c_f5_guarda_plantio_s144.py:226
test_e4c_f5_guarda_reconciliador.py:190,393
test_e4c_f5_h4_resposta_apos_absorcao.py:221,230,478,488
test_e4c_f5_voltaC_sitios.py:141 A
test_e4c_f5_voltaFINAL.py:16 A,20 A,22 A
test_estampa_nao_decide.py:216
test_f1nova_b2_leitores.py:246
test_f5_v3_guarda_sob_trava.py:178,185,195,204,298,299,307,318,331,336
test_f5_v5_guarda_sob_trava.py:348
test_f6_u7b_aguardando_so_vivas.py:38
test_hx_tipo_pelo_marco.py:164,166
test_invariantes_disputa.py:145
test_jv3_reconciliar_vira_vigia.py:151
test_limbo_nao_fecha_com_filho_no_defeito.py:85,127
test_migrar_data_evento_dia_do_turno.py:104,119
test_n1_perguntas_do_app.py:518 K (real)
test_o261_c_viva_sem_chamado_do_dia.py:151,239,266
test_o261_e1_ausencia_rejeitada_devolve.py:98 (dois sítios)
test_o261_julgamento_desfaz_carimbo.py:98,104,111
test_o261_lavra_le_a_lampada.py:138,163
test_o261_pergunta_viva_teto.py:55,60,65,89
test_o261_recusa_fala.py:105,127,132,177,183
test_o261_resposta_vazia.py:120
test_o261_vigia_fio.py:159,160,343,346
test_o261e_f1_porta_encerramento.py:75,484 (_pv),494
test_o261e_f2_fila.py:249 (_real)
test_o261e_f2_porta_carimbo.py:668,731
test_o261e_f2_ramo_e_i20.py:187,203,238,261
test_o261e_f5b_juiz_porta.py:129
test_o44_tranca_nao_barra_o_toque.py:177,183
test_orfa_sem_candidato.py:70
test_orfas_pelo_evento.py:102,110,354,378
test_pergunta_no_app.py:163
test_pergunta_viva.py:17,21,26,35,41,46,50,59,66,71,76
test_porta_confere_trava_c2.py:93
test_porta_confere_trava_c2d.py:42
test_porta_veredito_pergunta.py:427
test_pvmuda_carimbo_em_voo.py:76,90,116,125,127,275,281,282
test_reabrir_pendente_pelo_juiz.py:67,68
test_reconciliador_c1_escopo.py:48
test_resposta_nao_e_fantasma.py:86
test_selo_celula_absolveu.py:72,85,117
test_selo_emissor_fio_mudo.py:269
test_selo_i6_ouve_a_lei.py:114,130
test_selo_i8_fio_solto.py:95,119,167,179
test_selo_i8b_resolvedora_cruzada.py:83
test_selo_juizes_orfaos.py:76,82
test_selo_memo_pergunta_viva.py:86,87,88,108,109,110,112,124,126,129,132,137,140,148,150,153,156,164,166,174,176,177
test_snc2_toque_em_lote.py:90,100,103,149,151,153,166,168,184,186,200,202,225,239,243
test_t34_furo_sob_limbo.py:55
test_tranca_de_verdade.py:52,59,82,87
test_viva_delega_ao_juiz.py:42
app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:56
app/escala/tests/test_f3_beco1_folga_na_lista.py:138,217,274
app/ponto/tests/test_bug114_fechador_de_dois_dias.py:239
app/ponto/tests/test_cobparc_marco_no_periodo.py:386
app/ponto/tests/test_cods_do_ato.py:124
app/ponto/tests/test_cxr_tela_le_o_motor.py:376
app/ponto/tests/test_hx_cartorio_ressuscita.py:56,65
app/ponto/tests/test_o261_cobrado_le_o_fio.py:134,147,161,195,309,325,349,419
app/ponto/tests/test_o261e_f1c4_ressuscita_pergunta_ao_c6.py:84,91,150,175,184
```

## 2. Fonte da seleção do ato que fechou

| Fonte | Quem grava e quem lê | O que permite recuperar |
|---|---|---|
| POST e `alvo` | A view lê `getlist('perguntas')`. `fechar` valida a pertença à disputa e converte os IDs para um conjunto. As guardas leem `alvo` para limitar as respostas sem veredito e as vivas da seleção. `app/chamados/views_disputa_admin.py:72`, `app/chamados/models.py:2127`, `app/chamados/models.py:2173`, `app/chamados/models.py:2186` | O conjunto integral **durante a chamada**. |
| Estado de `DisputaSupervisao` | `fechar` salva `fechada_em`, `fechada_por`, `resolucao` e `motivo_fechamento`. `_ja_fechada` compara autor, resolução e, quando fornecida, a porta. As duas reaberturas limpam esses campos. `app/chamados/models.py:2141`, `app/chamados/models.py:2276`, `app/chamados/models.py:2499`, `app/chamados/models.py:2523` | A chave atual de reenvio e o estado do fechamento. A escolha do POST fica fora do `save`. |
| `LogAuditoria` de `disputa_fechada` | A porta emite a ação ao fechar a disputa. `core.observ.evento` grava `antes` e `depois` nos JSONs da auditoria. A tela genérica consulta por ação e modelo, a foto E4b inclui linhas por modelo e objeto, e o teste de tranca lê especificamente `valor_antes['perguntas_vivas']`. A porta de reenvio lê os campos da disputa. `app/chamados/models.py:2281`, `app/core/observ.py:133`, `app/core/views.py:705`, `app/chamados/services/foto_e4b.py:310`, `app/chamados/tests/test_porta_confere_trava_c2.py:101`, `app/chamados/tests/test_porta_confere_trava_c2.py:149`, `app/chamados/models.py:2141` | `perguntas_vivas` é a saída das guardas sob a trava, **antes** da tentativa de carimbar. Pode omitir IDs postados já mortos e incluir vivas cujo carimbo foi recusado. O savepoint da auditoria permite que o fechamento persista mesmo se a linha de log falhar. `app/chamados/models.py:2186`, `app/chamados/models.py:2231`, `app/chamados/models.py:2250`, `app/core/observ.py:124` |
| Carimbo da pergunta, decisões e trilhas por pergunta | Após sucesso do P13, `fechar` grava `DecisaoPergunta.SILENCIO` e emite `pergunta_encerrada_pelo_admin` ou `pergunta_encerrada_com_a_disputa`. O C6 lê o carimbo pela leitura composta, a tarefa lê `SILENCIO`, a auditoria genérica lê os eventos, e o c3 consulta a trilha individual. `app/chamados/models.py:2250`, `app/chamados/models.py:4593`, `app/chamados/juizes.py:1501`, `app/chamados/services/tarefa_do_dia.py:182`, `app/core/views.py:705`, `app/chamados/tests/test_c7_tela_admin_encerra.py:131` | As perguntas efetivamente carimbadas. A linha de decisão é persistente, mas carrega uma pergunta por linha, sem identidade do POST nem IDs sem ação. O caminho da célula também grava `SILENCIO`. `app/chamados/models.py:4424`, `app/chamados/models.py:4688`, `app/ponto/services/veredito_celula.py:200` |

A chave `perguntas_vivas` também aparece em `fechamento_recusado` de **chamado**, onde integra o payload usado para deduplicar recusas. O booleano `disputa_fechada` da materialização, lido por `fio` e `acoes_disputa`, informa o desfecho dessa execução. Esses dois usos tampouco registram a seleção do admin. `app/chamados/models.py:422`, `app/chamados/models.py:445`, `app/chamados/services/materializacao.py:2307`, `app/chamados/services/fio.py:828`, `app/chamados/services/acoes_disputa.py:182`

**Conclusão.** O código atual carece de uma fonte durável para a seleção integral. No caso `[A já morta, B viva]`, a trilha do fechamento levaria `[B]`, apesar de o POST ser `[A, B]`. A solução direta é gravar o conjunto normalizado em um campo dedicado, no mesmo `save` e sob a mesma trava do fechamento. Um registro transacional dedicado também resolve. O JSON `contexto` comportaria uma chave, mas hoje tem outros escritores que salvam o dict inteiro a partir da instância. Usá-lo como fonte confiável exigiria coordenar essas escritas. Para fechamentos legados, a seleção integral é [nao verificado]. O tratamento precisa distinguir seleção desconhecida de modo inteiro e preservar a recusa por fechamento concorrente já prevista sob a trava. `app/chamados/tests/test_c7_tela_admin_encerra.py:513`, `app/chamados/models.py:2186`, `app/chamados/models.py:2218`, `app/chamados/models.py:2223`, `app/chamados/models.py:2280`, `app/chamados/models.py:2283`, `app/chamados/models.py:2450`, `app/chamados/models.py:2468`

Para a devolutiva da tela, a porta já tem os dois insumos: `alvo` e `carimbadas`. O resultado por chamada pode expor `sorted(carimbadas)` e `sorted(alvo - set(carimbadas))`. Quando nenhuma selecionada segue viva, o resultado é `[]` e `sorted(alvo)`. A tela pode usar essas listas nas mensagens de disputa aberta e fechada, conforme os três REDs de seleção mista. `app/chamados/models.py:2137`, `app/chamados/models.py:2235`, `app/chamados/models.py:2246`, `app/chamados/models.py:2264`,

[truncado em 20000 de 29597 caracteres]

## 28/11 17:48 · sessao 6eb203f1d823 · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · construtor · origem=Code

**Feito.** Diff aplicado só em [ponto/calculador/regras.py](/home/ronald/wt-codex-feriado-sem-limite-do-suprimido-174151/app/ponto/calculador/regras.py:388), com zero `except` e zero `==` adicionados.   [nao verificado]
**Veredito da sonda.** A/B agora dá 720 min de HE100 feriado, dos quais 300 noturnos, nas competências 10 e 11. `ponto/calculador/regras.py:425–429,469–476` · `ponto/services/dia_pago.py:149–157`  
**Próximo.** RED e mutantes com o opus, suíte com o Code e certificação final com o opus. ORM, frota, hash da comp. 09 e impacto da comp. 10 [nao verificado]. [nao verificado]

## Quem escreve e quem lê

- **`FolgaEmFeriado.minutos_noturnos`.** `particionar_ft` escreve a HE100 noturna cheia em **minutos de relógio**, antes do suprimido. No histórico, recupera o split da dobra por par com `he_noturna`, as pontas cruas, os intervalos julgados e a régua do motor da fatia. Conserva o split histórico onde ele já era o insumo original. Na vigência nova, mantém o tratamento do par longo e o adicional noturno legal de cada ramo. `ponto/calculador/regras.py:380–429,458–476` · `folha/export.py:383–394`
- **Leitura da promoção.** `dobra_da_folga_feriado` lê `f[1]` como cheia, agrupa pelo dia da jornada de `_dia_de` e é o único ponto da promoção que aplica o desconto. Mensal, `DiaPago` e a projeção do oráculo recebem a HE100 noturna **final** e convertem para horas. O oráculo recebe essa partição a partir da comp. 11. O TXT usa o total de HE100 feriado e o adicional noturno em eventos próprios. `ponto/services/dia_pago.py:126–132,139–157,261–269` · `ponto/services/fechamento.py:1004–1015,1295–1300` · `ponto/calculador/alimentacao.py:353–384` · `folha/export.py:434–462`
- **`PeriodoCalculo.minutos_extra_100_noturna`.** Nasce em zero. `_aplicar_he_noturna` escreve o split em minutos. No escritor da dobra, o campo contém a cheia durante a montagem dos pares e recebe a **final** ao sair. O bloqueio L-097 e as passadas mensais também zeram o campo. Nas FT, a passada mensal trabalha sobre os períodos regulares, deixando o valor apurado por par. `ResultadoMes`, a lavra, a projeção e os comandos de diagnóstico leem a rubrica final. `ponto/motor_calculo_v2.py:225,342–344,1101–1116,1637–1640,1936–1946,2678–2680,3121–3128,3508–3520` · `ponto/services/dia_pago.py:197–208` · `ponto/calculador/alimentacao.py:385–394` · `ponto/management/commands/diff_calculador.py:237–248` · `ponto/management/commands/desvio_o68b.py:114–131`
- **Divergência no vigia.** `porta_export.medir` agrupa pela data civil da entrada e passa a noturna final na posição da cheia. O vigia consome somente a soma da HE100 devolvida. A promoção usa o dia da jornada e consome também a noturna devolvida. `folha/porta_export.py:541–577` · `ponto/services/dia_pago.py:149–157`

## Contraexemplo A/B

Na **comp. 10**, o escritor por par grava `A=(240,240)` e `B=(480,0)`. A partição recupera `N=300` para A a partir das pontas cruas. Na **comp. 11**, a partição mede o mesmo `N=300` com o motor de origem. As duas entregam `[(300,60,300), (480,0,0)]` no formato `(T,S,N cheia)`. A dobra tira os 60 min do diurno de B e devolve `A=(300,300)` e `B=(420,0)` no formato `(HE100, noturna)`. Em outubro, o subconjunto noturno passa de 240 para 300 min. O evento de feriado do TXT para o 6x1 segue em **12,00 h** nesse caso. `ponto/motor_calculo_v2.py:778–791,1936–1946` · `ponto/calculador/regras.py:400–404,425–429,469–476` · `ponto/services/dia_pago.py:149–157` · `folha/export.py:434–457`

## RED e mutantes para o opus

- **Dois pares, `S=60`.** Usar a fixture 6x1 comercial do PR3 nas duas competências. Afirmar dois `periodos_ft` no mesmo dia do juiz, `T/S=(90,0)+(420,60)`, insumo noturno `(0,420)` e saída `(30,0)+(420,420)`. Mensal e `DiaPago` devem dar **7,50 h de HE100 feriado, 7,00 h de HE100 noturna e 1,00 h de intra**. O mutante que reutiliza o valor gravado em outubro entrega `(90,0)+(360,360)`. `ponto/tests/test_feriado_sem_limite_do_suprimido.py:226–269,289–314` · `ponto/calculador/regras.py:425–429` · `ponto/services/dia_pago.py:149–157`
- **Um par, `S=60`.** `22:00–05:00` deve entrar com **420** e sair com `(360,360)` nas duas competências. A asserção do insumo mata o mutante que copia os 360 gravados, mesmo com a saída correta. Para a borda `S=T`, usar um par sintético todo noturno de 60 min em D+1 civil, com 480 min diurnos no mesmo dia do juiz. A saída é `(60,60)+(420,0)`. Mata o mutante que reconhece a dobra só pela HE gravada positiva ou julga pela data civil. `ponto/calculador/regras.py:388–404,425–429` · `ponto/motor_calculo_v2.py:1013–1028,778–791`
- **Guardas de identidade.** Com `S=0`, `22:00–02:00` sai `(240,240)`. Com `15:00–19:00` no mesmo dia, sai `(240,0)+(240,240)`. Manter o plantão de 26 h com prorrogação para distinguir o split cru, o teto da promoção e o adicional legal. A guarda com `S>0` e `N>T` deve matar o mutante que retira o teto da noturna. `ponto/tests/test_feriado_sem_limite_do_suprimido.py:67–87,380–401` · `ponto/tests/test_feriado_um_juiz_porta.py:611–632` · `ponto/calculador/regras.py:458–476`
- **Selo L-086.** Injetar um quinto chamador de `_escrever_dobra_do_dia` sem guarda e, em outro mutante, deslocar uma chamada original para fora do `if` sem alterar as contagens. O selo deve apontar cada chamada desprotegida e vigiar escritas diretas fora do escritor. O alvo textual de `perde_noturno` agora fica em `_noturna_da_dobra_cheia`. `ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:105–119` · `ponto/motor_calculo_v2.py:1945,2998–3001,3281–3287,3452–3454,3533–3539` · `ponto/tests/feriado_um_juiz_mutantes.py:386–388,788–797` · `ponto/calculador/regras.py:400–404`

**Teste atual.** O PR3 existente é da comp. 11 e conserva **7,00 h noturnas** na sonda. Sua extensão à comp. 10 captura a mudança de **6,00 para 7,00 h**. O F11c existente já cobre outubro com um par `13:00–23:00` e conserva **9,00 h de HE100 feriado e 1,00 h de HE100 noturna** na sonda. Mudanças de expectativa no restante da suíte [nao verificado]. `ponto/tests/test_feriado_sem_limite_do_suprimido.py:254–262,310–314` · `ponto/tests/test_o280_bateria_da_lei.py:1783–1827`

## 28/11 17:47 · sessao 9f225d9c1b90 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

**REPROVADO.** Na cópia entregue, o BACKLOG tem `ORDEM-VIVA-TOPO` e não tem `RAIAS`. Rodei o juiz sem flags, em modo de leitura, e ele imprimiu `RAIAS AUSENTE` com status `1`, antes das três listas. Mesmo com a linha instalada, o selo aceita um segundo commit como escritor das raias, e a sondagem pode atribuir à obra A a lease viva da obra B. `app/docs/BACKLOG.md:8`, `bin/rc_sem_colher.py:269`, `bin/rc_sem_colher.py:323`, `bin/rc_sem_colher.py:348`, `bin/tests/test_rc_sem_colher.sh:407`

Os dois blobs conferem com o diff anexo. Conferi a sintaxe Bash e fiz sondas em memória, sem criar, editar ou apagar arquivos. A cópia está sem metadados Git. O commit informado, o selo integral, a instalação do `vercodex`, logs e ocorrências em produção ficam [nao verificado]. `bin/rc_sem_colher.py:375`, `bin/tests/test_rc_sem_colher.sh:62`, `bin/tests/test_rc_sem_colher.sh:546`

### 1. Aval e item do BACKLOG

- **Cabeça e pouso.** `cabecas` pula os terminais e seleciona o primeiro ID restante de cada raia, inclusive se falta a linha desse ID. A escolha de “pousado” está registrada e usa a autoridade existente, `_item_fechado`. Isso inclui os estados terminais no início de `[3]` e `~~` em `[2]` ou `[3]`. A seleção funciona no formato esperado, mas `raias` aceita nomes livres, raias repetidas e partes sem `=`. `<!-- RAIAS: qualquer -->` passa como uma raia vazia. Também aceita o primeiro comentário válido em qualquer lugar do BACKLOG, sem exigir que esteja junto ao ponteiro. `bin/rc_sem_colher.py:37`, `bin/rc_sem_colher.py:206`, `bin/rc_sem_colher.py:234`, `bin/hook_stop_fila1.py:59`, `bin/hook_stop_fila1.py:156`
- **Escritor e frescor.** A ancestralidade detecta a linha de raias anterior à ordem, mas aceita uma edição independente posterior. O selo exige que esse segundo escritor passe em `raias-depois`, embora o aval atribua a escrita ao commit que move o ponteiro. O conteúdo usado para escolher as cabeças vem da árvore de trabalho, enquanto o frescor vem de `HEAD`. Assim, uma edição local das raias passa sob o carimbo de outro conteúdo. `git show` e ambos os `blame` também resolvem `HEAD` separadamente. E a regex do juiz aceita até o prefixo de um ponteiro incompleto, que o hook rejeita. `bin/rc_sem_colher.py:88`, `bin/rc_sem_colher.py:305`, `bin/rc_sem_colher.py:348`, `bin/hook_stop_fila1.py:265`, `bin/tests/test_rc_sem_colher.sh:405`, `bin/tests/test_rc_sem_colher.sh:472`
- **Parada legítima.** `_pareis_do_topo` usa tudo até o primeiro `# RELATO`, descarta a substring `RESPONDIDA por` e aceita ID inteiro no texto anterior ao primeiro ` | `. Isso deixa texto histórico acima do título calar uma cabeça. Na cópia, as linhas 45, 89 e 113 passam como `PAREI` de censo, embora estejam fora da faixa que o Stop lê. O juiz aceita inclusive `PAREI: censo-OB-A | espera pessoa errada`, sem a forma literal nem prova de produtor que o reconhecedor da casa exige. `bin/rc_sem_colher.py:246`, `bin/rc_sem_colher.py:258`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:822`, `app/docs/RELATO.md:2`, `app/docs/RELATO.md:45`, `app/docs/RELATO.md:89`, `app/docs/RELATO.md:113`, `app/docs/RELATO.md:2422`
- **Job vivo e prazo.** O prazo é a idade do arquivo regular mais novo que entrou na varredura. A ausência de job ou `PAREI` não é medida por 600 s. Uma cabeça sem arquivo na leitura pode listar imediatamente com `idade=?`. Um arquivo recente pode adiar o aviso sem haver uma parada legítima. O código só procura leases Codex de construtor. Jobs de pista e outros trabalhos vivos ficam fora. Se a cabeça tem 599 s na entrada, o laço observa apenas `.rc` novo e pode terminar aos 300 s sem listar a cabeça. Isso falha o RED de acordar em até 10 min que consta do item. `bin/rc_sem_colher.py:125`, `bin/rc_sem_colher.py:266`, `bin/rc_sem_colher.py:286`, `bin/codex_pergunta.sh:335`, `bin/suite.sh:383`, `bin/suite.sh:453`, `bin/disjuntor.py:2020`, `app/docs/BACKLOG.md:2264`
- **Próximo passo e escopo.** `passo=` é a célula `[3]` com espaços normalizados e corte em 80 caracteres. Pode sair `registrada`, `SEM-LINHA` ou a descrição de uma regra. Em `FERIADO-L097-MOTOR`, por exemplo, a sequência de ações está em `[4]`. O diff estende o juiz existente, sem introduzir outro comando ou laço na sessão. O teto Opus não foi alterado pelo diff. A cópia já documenta o corte posterior de dois construtores em raias sem arquivo em comum. `bin/rc_sem_colher.py:300`, `bin/rc_sem_colher.py:357`, `bin/disjuntor.py:2020`, `app/docs/BACKLOG.md:2199`, `app/docs/BACKLOG.md:2264`, `CLAUDE.md:403`

### 2. Escritores, leitores e semântica

| Campo | Quem escreve e quem lê |
|---|---|
| **`RAIAS` e `ORDEM-VIVA-TOPO`** | Pelo aval fornecido, o commit que move o ponteiro é o escritor de `RAIAS`. O escritor efetivo da linha fica [nao verificado]. A edição do ponteiro é manual e o gerador republica a janela a partir do ponteiro até `OBRAS:FIM`. Ele conserva `RAIAS` se estiver dentro dessa janela e só tem guarda explícita para o ponteiro e `OBRAS:INICIO`. O Stop lê o alvo do ponteiro. O juiz novo lê a ordem interna de cada raia e usa o ponteiro como referência de frescor. A fixture escreve ambos e também os altera em commits separados. `app/docs/BACKLOG.md:8`, `bin/gerar_backlog.py:111`, `bin/gerar_backlog.py:119`, `bin/gerar_backlog.py:131`, `bin/hook_stop_fila1.py:246`, `bin/rc_sem_colher.py:206`, `bin/rc_sem_colher.py:313`, `bin/tests/test_rc_sem_colher.sh:71`, `bin/tests/test_rc_sem_colher.sh:401` |
| **Células de `OBRAS`** | A sessão registra as linhas à mão. `backlog_estado.py` identifica a linha por `[1]` e escreve `[3]`. O gerador republica o bloco. O Stop lê `[1]` como ID, `[2]` como descrição e sinal de tachado, `[3]` como estado ou trava. O juiz novo usa a primeira linha daquele ID, chama `_item_fechado` e reaproveita `[3]` como próximo passo. A outra tabela dentro de `OBRAS` chama `[3]` de `portao`, e o gerador do painel também deriva estado de `obra`, `portao` e `onde esta`. Há dois usos da célula e formatos reais diferentes. `[4+]` ficam fora do cálculo novo. `CLAUDE.md:494`, `bin/backlog_estado.py:32`, `bin/backlog_estado.py:58`, `bin/gerar_backlog.py:103`, `bin/hook_stop_fila1.py:175`, `bin/hook_stop_fila1.py:275`, `bin/rc_sem_colher.py:218`, `bin/rc_sem_colher.py:300`, `app/docs/BACKLOG.md:727`, `app/docs/BACKLOG.md:1328`, `bin/gerar_backlog_topo.py:19` |
| **`PAREI` no topo do `RELATO`** | A sessão escreve a trava e quem se espera. A negativa de censo compõe o literal e chama `esteira_vigia.no_topo`, que publica sob a trava do RELATO. `disco_estado` também escreve sua linha de máquina abaixo da janela do Stop, pela mesma porta de gravação. Stop, handoff e alarme existente leem essas linhas, com prova de censo. O juiz novo lê a faixa maior, usa o ID e o texto da trava, e usa `RESPONDIDA por` como veto. O mesmo `PAREI` pode calar a ociosidade sem provar espera nem devolver o turno no Stop. `CLAUDE.md:276`, `bin/disjuntor.py:311`, `bin/disjuntor.py:322`, `bin/disjuntor.py:334`, `app/core/esteira_vigia.py:865`, `bin/disco_estado.py:408`, `bin/disco_estado.py:441`, `bin/hook_stop_fila1.py:847`, `bin/hook_stop_fila1.py:1550`, `bin/handoff_sessao.sh:139`, `bin/alarme_sessao_ociosa.py:119`, `bin/rc_sem_colher.py:246` |
| **`vaga.k.json`** | `codex_pergunta.sh` publica `abre`, `inicia` e `fecha` por troca atômica. `obra` vem de `CODEX_OBRA`. O wrapper lê o registro anterior e seu `id_chamada` para arquivá-lo, confere o dono nas atualizações e relê os hashes dos insumos em `inicia`. O juiz só lê `obra` e infere `k` pelo nome do arquivo. `codex_vagas_estado.py` lê `vagas.log`. O JSON é projeção que persiste após o fecho. Seu `obra` vira atribuição de lease no juiz, com a corrida descrita abaixo. `bin/codex_pergunta.sh:118`, `bin/codex_pergunta.sh:241`, `bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:281`, `bin/codex_pergunta.sh:295`, `bin/codex_pergunta.sh:310`, `bin/codex_pergunta.sh:554`, `bin/rc_sem_colher.py:271`, `bin/codex_vagas_estado.py:4` |
| **`vaga.k`** | O Code provisiona o inode no pouso. O titular toma o flock e passa o descritor ao executor. A admissão sonda o universo `1..3`, considera também a gêmea legada para k=1 e revalida a vaga própria. O juiz sonda apenas os inodes dos JSONs selecionados. O bit do kernel significa posse da vaga, inclusive antes de `GO`, depois de `RC` e durante uma sondagem de vaga livre. Portanto, “flock preso” tem alcance diferente de “executor em execução”. `bin/codex_admissao.py:33`, `bin/codex_admissao.py:37`, `bin/codex_admissao.py:188`, `bin/codex_admissao.py:205`, `bin/codex_admissao.py:235`, `bin/codex_admissao.py:244`, `bin/codex_admissao.py:297`, `bin/codex_admissao.py:307`, `bin/rc_sem_colher.py:279` |
| **`meta.lock`** | O Code provisiona o inode. O wrapper a toma na admissão, na autorização e no fecho. `pausar.sh` também a toma, e o juiz passa a tomar flock exclusivo não bloqueante. O conteúdo do arquivo é irrelevante para esses leitores. O juiz descreve “presa” como “admissão em curso”, mas ela pode estar presa por uma pausa, um fecho ou outro juiz. `bin/codex_admissao.py:37`, `bin/codex_pergunta.sh:407`, `bin/codex_pergunta.sh:490`, `bin/codex_pergunta.sh:757`, `bin/pausar.sh:23`, `bin/rc_sem_colher.py:266`, `bin/rc_sem_colher.py:279` |
| **`mtime` de `logs/<OBRA>` e dos arquivos** | O filesystem atualiza o `mtime` do diretório quando produtores criam, removem ou renomeiam entradas diretas. O wrapper é um produtor demonstrável com o temporário e o `mv` do `.rc`. O juiz usa o `mtime` dos diretórios para admitir a obra e as subpastas na janela de 24 h. Para `idade=`, usa só o maior `mtime` dos arquivos encontrados. Para `.rc`, lê conteúdo e `mtime` pelo mesmo descritor. O Stop pode usar `mtime` de arquivo em nanossegundos como prova de avanço. A espera usa o `ctime` do `.rc` para detectar publicação. A idade da atividade, a idade do diretório e a publicação são eventos diferentes. Outros produtores reais ficam [nao verificado]. `bin/codex_pergunta.sh:577`, `bin/rc_sem_colher.py:119`, `bin/rc_sem_colher.py:140`, `bin/rc_sem_colher.py:289`, `bin/hook_stop_fila1.py:693`, `bin/hook_stop_fila1.py:730`, `bin/disjuntor.py:2018` |

No restante do diff, o wrapper grava `chamada=`, `rc=` e `fim=`. O juiz extrai só `rc`, com fallback para o primeiro número ou `?`. A sessão registra `colhido` e `superado`. O juiz usa `(obra, caminho, HH:MM do mtime)` para identificar o recibo, e `HH:MM` também é apresentação. Isso permite que uma reescrita no mesmo caminho e minuto herde a marca anterior. `SEM PROXIMA` ainda usa a hora da linha para inferir o prazo. `bin/codex_pergunta.sh:554`, `bin/codex_pergunta.sh:577`, `CLAUDE.md:340`, `app/docs/RELATO.md:15402`, `bin/rc_sem_colher.py:93`, `bin/rc_sem_colher.py:109`, `bin/rc_sem_colher.py:160`, `bin/rc_sem_colher.py:190`

### 3. Reuso e derivações paralelas

- O reuso de `_item_fechado`, `_casa_id_inteiro` e `_ocupada` é real. `_linhas_obras` repete a localização do bloco, a seleção da primeira linha e a divisão em células. `_ORDEM_RE` reinterpreta o marcador para o frescor. A pergunta nova “qual é a cabeça de cada raia?” é distinta da pergunta do Stop “qual é o item em curso?”. O Stop resolve esta última pelo alvo do ponteiro e aplica `_item_parado`, que inclui estados não terminais. `bin/rc_sem_colher.py:218`, `bin/rc_sem_colher.py:240`, `bin/rc_sem_colher.py:263`, `bin/rc_sem_colher.py:281`, `bin/rc_sem_colher.py:313`, `bin/hook_stop_fila1.py:178`, `bin/hook_stop_fila1.py:246`, `bin/hook_stop_fila1.py:287`
- O recorte do topo e o reconhecimento de censo são rederivados. O Stop pula um `# RELATO` inicial e lê faixa literal de censo mais duas linhas úteis. Para o `PAREI` comum que devolve o turno, ele exige `!`, exclui casos especiais e compara o ID com a linha inteira. O juiz aceita `PAREI` comum sem `!`, corta no separador exato e para no primeiro título. A diferença de política sobre devolver o turno pode ser intencional. A aceitação de censo sem forma ou prova e a inclusão de história no topo mudam a validade da evidência. `bin/hook_stop_fila1.py:473`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:822`, `bin/hook_stop_fila1.py:1562`, `bin/hook_stop_fila1.py:1613`, `bin/rc_sem_colher.py:246`, `bin/rc_sem_colher.py:258`
- As duas listas de `.rc` compartilham a leitura materializada e o parser de marcas. Cada uma volta a aplicar a folga, calcular caminho e hora local e percorrer o texto de marcas. O mesmo `agora` entra nas três listas. A consulta de lease ocorre depois e pode observar outro estado. `bin/rc_sem_colher.py:93`, `bin/rc_sem_colher.py:152`, `bin/rc_sem_colher.py:182`, `bin/rc_sem_colher.py:298`, `bin/rc_sem_colher.py:357`

### 4. Admissão e travas

- **A ordem de aquisição inicial coincide.** O wrapper pega meta e só então inicia o titular que tenta vaga. O juiz pega meta e só então tenta a vaga em `LOCK_NB`, libera o descritor da vaga na sondagem e fecha meta no `finally`. No ciclo completo, o wrapper volta a adquirir meta enquanto o titular já segura sua vaga, na autorização e no fecho. A tentativa do juiz na vaga é não bloqueante, então essa inversão no ciclo completo não cria deadlock. `bin/codex_pergunta.sh:499`, `bin/codex_pergunta.sh:757`, `bin/codex_pergunta.sh:407`, `bin/codex_admissao.py:95`, `bin/codex_admissao.py:188`, `bin/rc_sem_colher.py:279`
- **Pode atrasar a admissão.** Pela entrada normal, meta serializa a contagem e a sondagem. A vaga livre que o juiz toma brevemente já foi solta quando a admissão protegida consegue contar, portanto não gera `SEM_VAGA` falso por essa via. Se o juiz ficar suspenso ou a sondagem de I/O demorar com meta presa, o wrapper pode esgotar seu prazo e devolver `75 META_OCUPADA`. Ocorrência em produção [nao verificado]. `bin/codex_admissao.py:244`, `bin/codex_admissao.py:264`, `bin/codex_pergunta.sh:501`, `bin/codex_pergunta.sh:518`, `bin/codex_vagas.conf:2`, `bin/rc_sem_colher.py:279`
- **Pode atribuir a vaga à obra errada.** O juiz lê JSON de A antes de meta. Entre essa leitura e a aquisição, B pode tomar o mesmo inode e publicar seu JSON sob meta. O juiz entra depois, vê o flock de B, responde que A tem lease e cala A. A sonda em memória reproduziu esse encadeamento. No outro sentido, encontrar meta presa faz o juiz listar A mesmo com a lease de A viva. E um JSON ilegível ou inválido, inclusive de outra obra, pode derrubar a chamada antes de qualquer lista. O leitor do wrapper usa abertura não bloqueante e valida o tipo do arquivo. `bin/rc_sem_colher.py:269`, `bin/rc_sem_colher.py:279`, `bin/rc_sem_colher.py:298`, `bin/rc_sem_colher.py:361`, `bin/codex_pergunta.sh:255`, `bin/codex_pergunta.sh:552`, `bin/codex_pergunta.sh:559`

### 5. Mordida do selo

- As 69 entradas de mutantes têm âncora única, com 62 substituições distintas. Nas sondas em memória, os mutantes novos de ociosidade e frescor mudaram status ou saída esperada. Há testemunhas reais de 600 e 601 s, segunda obra da raia que listaria se considerada, pousada que tomaria a cabeça, `PAREI` no topo e no corpo, respondida, outra obra, JSON residual, lease e meta presas, pasta ausente ou velha e ID sem linha. A fixture põe o `mtime` dos diretórios em 60 s e, assim, exige que a idade venha dos arquivos. `bin/tests/test_rc_sem_colher.sh:385`, `bin/tests/test_rc_sem_colher.sh:417`, `bin/tests/test_rc_sem_colher.sh:423`, `bin/tests/test_rc_sem_colher.sh:431`, `bin/tests/test_rc_sem_colher.sh:442`, `bin/tests/test_rc_sem_colher.sh:449`, `bin/tests/test_rc_sem_colher.sh:547`, `bin/tests/test_rc_sem_colher.sh:605`
- **Há cobertura vacuosa e lacunas.** `caso_bytecode` ignora status e stdout, então uma falha antes dos imports satisfaz sua asserção. `caso_ociosa_espera` começa com 20 min de idade e prova acordar na entrada, deixando de testar a travessia dos 600 s. Os casos de `RAIAS` usam só repos de fixture e deixam a ausência na árvore entregue passar pelo selo. O controle `raias-depois` exige aceitar a escrita separada. Os casos de lease mantêm o JSON estático, e `meta-ocupada` fixa o falso negativo como esperado. O censo de teste cala sem produtor vivo. `bin/tests/test_rc_sem_colher.sh:399`, `bin/tests/test_rc_sem_colher.sh:426`, `bin/tests/test_rc_sem_colher.sh:431`, `bin/tests/test_rc_sem_colher.sh:470`, `bin/tests/test_rc_sem_colher.sh:473`, `bin/tests/test_rc_sem_colher.sh:484`
- **O arnés aceita qualquer falha do mutante.** `raias-ausente-cala` cai porque perde a mensagem exigida e, na fixture sem `RAIAS` também no `HEAD`, ainda sai com `1` por `RAIAS VELHAS`. Isso prova o diagnóstico, sem provar sozinho que a remoção da guarda produziria sucesso indevido. `caso_quebrado` prova a propagação genérica de erro com um juiz falso. Falta a integração específica `RAIAS AUSENTE/VELHAS` com a espera real. `bin/tests/test_rc_sem_colher.sh:399`, `bin/tests/test_rc_sem_colher.sh:470`, `bin/tests/test_rc_sem_colher.sh:532`, `bin/tests/test_rc_sem_colher.sh:558`, `bin/tests/test_rc_sem_colher.sh:623`, `bin/rc_sem_colher.py:315`

### 6. `vercodex` e `ESPERA_UNICA`

Pelo leitor sem flags informado no enunciado, o painel passa a mostrar sob `RC SEM COLHER` até 15 linhas das três classes, na ordem `RC SEM COLHER`, `RC SEM PROXIMA`, `OBRA OCIOSA`. Não há `RESUMO`, e `min_idade` começa em zero. As primeiras classes podem preencher o limite antes de qualquer `OBRA OCIOSA`. Na cópia, o stdout é só `RAIAS AUSENTE`. Com frescor recusado, seria só `RAIAS VELHAS`. O tratamento do status pelo executável instalado fica [nao verificado]. `~/.local/bin/vercodex:165` conforme o enunciado, `bin/rc_sem_colher.py:4`, `bin/rc_sem_colher.py:328`, `bin/rc_sem_colher.py:350`, `bin/rc_sem_colher.py:362`

Com rc `1`, `ESPERA_UNICA` deixa o diagnóstico sair, pula o laço, ainda roda o `find` final e termina com status `1` pelo teste de `r`. Se um `.rc` novo aparecer entre a marca e o `find`, seu caminho pode sair junto do diagnóstico. Com rc `3`, a espera também pula o laço e termina com sucesso. `bin/disjuntor.py:2020`, `bin/disjuntor.py:2022`

### 7. Classes de reprovação

| Classe | Veredito na cópia |
|---|---|
| **2º juiz que duplica juiz registrado** | **Sim**, no recorte do topo e no reconhecimento de censo. O juiz de fechamento é reutilizado. `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:822`, `bin/rc_sem_colher.py:240`, `bin/rc_sem_colher.py:246` |
| **2º escritor fora da porta** | **O selo permite.** Aceita a edição posterior independente. O diff não introduz escritor de conteúdo de produção. O escritor efetivo de `RAIAS` fica [nao verificado]. `bin/rc_sem_colher.py:323`, `bin/rc_sem_colher.py:345`, `bin/tests/test_rc_sem_colher.sh:407` |
| **Relógio lido fora da borda** | **Não no juiz entregue.** Uma leitura explícita e três consumidores. A regressão ainda pode escapar do selo. `bin/rc_sem_colher.py:357`, `bin/tests/test_rc_sem_colher.sh:636` |
| **Derivação paralela de fonte única** | **Sim.** Marcador e extração das linhas de `OBRAS`, recorte de `PAREI` e junção do JSON com o flock em instantes diferentes. `bin/hook_stop_fila1.py:265`, `bin/rc_sem_colher.py:218`, `bin/rc_sem_colher.py:246`, `bin/rc_sem_colher.py:269`, `bin/rc_sem_colher.py:313` |
| **Selo ou RED sem mordida** | **Sim.** Bytecode pode passar com o juiz quebrado. O prazo em curso e a instalação real de `RAIAS` ficam descobertos. `bin/tests/test_rc_sem_colher.sh:399`, `bin/tests/test_rc_sem_colher.sh:473`, `bin/tests/test_rc_sem_colher.sh:484` |
| **Ordem de trava** | **Há nova contenção e leitura fora da meta.** Sem ciclo de espera na vaga, conforme item 4. `bin/rc_sem_colher.py:273`, `bin/rc_sem_colher.py:279`, `bin/codex_admissao.py:95`, `bin/codex_pergunta.sh:757` |
| **Pouso antes do pré-requisito** | **Pouso deste hash [nao verificado].** O RELATO registra FUJ e CUSTO F1 pousadas antes do despacho, e registra retenção da L097. O item do BACKLOG ainda põe a vez após FUJ e L097. O cumprimento desse pré-requisito fica [nao verificado]. `app/docs/BACKLOG.md:2264`, `app/docs/RELATO.md:15256`, `app/docs/RELATO.md:15382`, `app/docs/RELATO.md:15405`, `app/docs/RELATO.md:15406` |
| **Campo com dois significados** | **Sim.** `[3]` como e

[truncado em 20000 de 22821 caracteres]

## 28/11 17:34 · sessao 7be9b868bdef · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

Os dois bloqueantes procedem na cópia. Reproduzi o caso dos dois pares e o mutante do selo em memória, com as funções reais extraídas por AST e cadastro e dia do turno injetados. A execução com ORM, o impacto em produção e a identidade Git da cópia, que veio sem `.git`, ficam [nao verificado]. `app/ponto/calculador/regras.py:386–467`, `app/ponto/services/dia_pago.py:139–157`, `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:105–119`.

## CENSO

| Campo ou caminho | Escrita, leitura e significado |
|---|---|
| `PeriodoCalculo.minutos_extra_100_noturna` | Nasce zero. `_aplicar_he_noturna` escreve a parte noturna da HE100 que recebeu. `_escrever_dobra_do_dia` zera o campo, aplica o split sobre todo o trabalhado e **lê a noturna cheia** para montar `partes`. Em seguida sobrescreve o campo com a **noturna final, sem o suprimido**. Também zeram o campo o bloqueio L-097 e as passadas mensais do partido e do comercial. `app/ponto/motor_calculo_v2.py:225,1101–1116,1637–1640,1936–1946,3121–3128,3511–3520`. |
| Quatro entradas no escritor da dobra | 12x36 e comercial em `calcular_periodo`, por par. Partido e comercial em `calcular_mes`, por dia, sobre `resultado.periodos`. A FT fica em `periodos_ft`, portanto a passada mensal do comercial deixa nela o resultado **por par**. `app/ponto/motor_calculo_v2.py:2678–2680,2998–3001,3117–3127,3281–3287,3452–3454,3508–3539`. |
| Leitores do valor final do período | `ResultadoMes` soma os períodos regulares e alimenta o mensal. `dia_pago.lavrar` e `alimentacao._rubricas_da_particao_ft` somam o campo dos períodos regulares como HE100 noturna final. `diff_calculador` e `desvio_o68b` também o leem como rubrica final. `app/ponto/motor_calculo_v2.py:342–344`, `app/ponto/services/fechamento.py:994`, `app/ponto/services/dia_pago.py:197–208`, `app/ponto/calculador/alimentacao.py:385–394`, `app/ponto/management/commands/diff_calculador.py:237–248`, `app/ponto/management/commands/desvio_o68b.py:114–131`. |
| `FolgaEmFeriado.minutos_noturnos` | Os dois construtores ficam em `particionar_ft`. Histórico, antes de `(2026,11)`, exige escala certa e `feriado_vira_folga`, e copia o campo do período. Quando o escritor já descontou o suprimido por par, esse insumo chega **reduzido**. Atual recompõe a **noturna cheia** da promoção e aplica o teto no trabalhado. Usa pontas cruas ou efetivas e tem ramo próprio para prorrogação em par acima de 17 h. `app/ponto/calculador/regras.py:380–409,429–462`, `app/folha/export.py:383–394`. |
| Promoção da FT | `dobra_da_folga_feriado` lê `f[1]` como **cheia**, agrupa pelo dia da jornada e aplica o desconto diário. Consomem o resultado final o mensal em `fechamento.py:1004`, a lavra diária e a projeção do oráculo. A chamada do oráculo recebe a partição a partir da vigência nova. `app/ponto/services/dia_pago.py:126–132,139–157,261–274`, `app/ponto/services/fechamento.py:997–1015,1295–1300`, `app/ponto/calculador/alimentacao.py:353–384`. |
| TXT e vigia | `export.py:385` fornece o corte à partição e muda a emissão histórica pelo ciclo/59-A para a leitura do mensal classificado. O TXT emite **HE100 feriado total** e adicional noturno em eventos próprios de cada rubrica. O subconjunto HE100 noturna fica no mensal e no DiaPago. Já `porta_export.medir` passa o valor final do período na posição da noturna cheia, agrupa pela data civil da entrada e descarta a noturna devolvida. Para o mesmo grupo, a soma do teto continua `max(0, ΣT−ΣS)`. A chave civil é uma questão distinta. `app/folha/export.py:383–394,434–462`, `app/folha/porta_export.py:541–577`, `app/ponto/motor_calculo_v2.py:772–791`. |

## DECISÕES — construtor

1. **Comp. 10 dá 720 min de HE100 feriado, com 240 noturnos. Comp. 11 dá os mesmos 720, com 300 noturnos.** Em outubro a promoção recebe `N=(240,0)` e devolve `A=(240,240)`, `B=(480,0)`. Em novembro recebe `N=(300,0)` e devolve `A=(300,300)`, `B=(420,0)`. Os pares de saída são `(HE100, noturna)`. C1 (2) manda tirar primeiro do diurno do próprio par, depois do diurno dos outros pares e só então do noturno. Os 60 saem de B nas duas competências. Nesse exemplo o evento de feriado do TXT continua em **12,00 h** para o 6x1. `app/ponto/motor_calculo_v2.py:753–791`, `app/ponto/calculador/regras.py:393–404,434–462`, `app/ponto/services/dia_pago.py:149–157`, `app/folha/export.py:434–462`.

2. **Opção preferida, corrigir a origem da promoção em `particionar_ft`.** Fazer os dois ramos entregarem a noturna admitida na dobra **antes** de descontar S, preservando a classificação e o adicional noturno legal de cada vigência. Para o histórico, recuperar pelo `he_noturna` e pela régua do motor da fatia o split que o escritor por par reduziu. O contexto já chega também no histórico. Preservar o split histórico onde ele já é o insumo original, inclusive nos caminhos sem escritor por par, e manter o tratamento atual dos pares longos. O valor final sozinho perdeu informação. Tanto `N cheia=240` quanto `N cheia=300` podem resultar em `(240,240)` para `T=300, S=60`. Dar preferência à procedência do cálculo ao escolher as pontas. O `==` de HE em `regras.py:452` é uma inferência numérica, inclusive na borda `S=T`. `app/ponto/calculador/regras.py:393–462`, `app/ponto/services/fechamento.py:339–351,997–999`, `app/ponto/motor_calculo_v2.py:409–448,772–791,1101–1116,1936–1946,3066–3086`.

3. **Alternativas.** Carimbar a noturna cheia no próprio escritor, antes de `:1946`, elimina a reconstrução para pares que o motor dobrou. Mantém o campo final para seus leitores e ainda exige a medição já existente para promoções sem dobra prévia. Essa opção toca o motor e exige aval de escopo. Outra opção é fazer a origem da promoção também devolver a HE e a noturna **finais** por dia, usando `dobra_sem_o_suprimido`. Isso move o agrupamento e a aplicação do desconto para antes dos consumidores e amplia o diff a `dia_pago.py`, `fechamento.py` e `alimentacao.py`. O juiz do feriado e a conta diária já existem nas duas opções. `CLAUDE.md:145–146`, `app/core/juizes.py:320`, `app/ponto/motor_calculo_v2.py:753–765,1928–1949`, `app/ponto/services/dia_pago.py:139–157`, `app/ponto/services/fechamento.py:1004–1015`, `app/ponto/calculador/alimentacao.py:353–384`.

4. **Arquivos e raia.** A opção preferida toca `app/ponto/calculador/regras.py` e os dois testes citados abaixo. C7-TELA-ADMIN-ENCERRA tem quatro arquivos de código relatados em `chamados` e seus templates, sem interseção com essa lista. A opção com carimbo cruza FERIADO-L097-MOTOR pelo arquivo do motor. A obra L097 de herança D+1 também nomeia `regras.py:410–432`, de modo que convém conferir a raia antes de abrir edição nesse arquivo. O estado efetivo dos diffs em voo fica [nao verificado]. O insumo do vigia pode ser corrigido à parte em `folha/porta_export.py`, pedindo só o teto total à conta existente. Trocar a chave civil pelo dia da jornada é outra mudança observável. `app/docs/RELATO.md:15247,15263–15266`, `app/docs/BACKLOG.md:2192–2193`, `CLAUDE.md:318–320`, `app/folha/porta_export.py:541–577`.

## RED — opus

**Bloqueante 1.** Usar 6x1 de base comercial, CLT, escala certa, vínculo `trabalha_em_feriado=False`, célula de folga, feriado na janela, janela HE desligada e prorrogação pós-5h desligada. Rodar a mesma geometria em 10 e 11. Primeiro afirmar quantidade de `periodos_ft`, dia da jornada e `T/S` de cada par. Depois afirmar o insumo cheio de cada promoção e as rubricas finais em `FechamentoMensal` e `DiaPago`. Isso pega a quebra de contrato mesmo quando o total pago coincide. A fixture real de referência está em `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:226–269,289–319`. O bloqueio da janela está em `app/ponto/motor_calculo_v2.py:1612–1620`.

| Batidas | Resposta da regra em **ambas** as competências |
|---|---|
| **Dois pares, S=60** — `17:00–18:30`, `22:00–05:00` | `T=510, S=60, N cheia=420`. Saída diurna `(30,0)` e noturna `(420,420)`. Mensal e dia **7,50 h HE100 feriado / 7,00 h HE100 noturna / 1,00 h intra**. No caminho histórico isolado reproduzi 6,00 h de HE100 noturna. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:310–314`, `app/ponto/calculador/regras.py:393–404`, `app/ponto/motor_calculo_v2.py:778–791`. |
| **Um par, S=60** — `22:00–05:00` | Insumo cheio **420** nos dois ramos. Saída `(360,360)` e intra 60. A c7 histórica entrega 360 já no insumo e coincide na saída. O RED precisa olhar dentro da partição. `app/ponto/motor_calculo_v2.py:3422–3439,3449–3454`, `app/ponto/calculador/regras.py:393–404,444–462`. |
| **S=0, um e dois pares** — `22:00–02:00`, com e sem `15:00–19:00` no mesmo dia da jornada | Um par `(240,240)`. Dois pares `(240,0)+(240,240)`. Intra zero em ambos. São guardas de identidade. Manter também a guarda do par longo com prorrogação, que distingue o split cru do motor do teto da promoção. `app/ponto/motor_calculo_v2.py:767–791,3422–3439`, `app/ponto/calculador/regras.py:435–462`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:67–87,380–401`. |

**Bloqueante 2.** O selo conta **uma** atribuição e **quatro** chamadas ao juízo. Injete um quinto chamador de `_escrever_dobra_do_dia` sem guarda, mantendo os quatro originais. Reproduzi em memória que a desigualdade antiga segue verde. O selo novo deve apontar o sítio da chamada sem decisão positiva de `_feriado_dobra_no_dia` para aquele dia, além de vigiar escritas diretas fora do escritor. Um segundo mutante move uma chamada existente para fora do `if`, preservando todas as contagens. Esse é o caso que prova que a nova mordida depende da guarda de cada chamada. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:105–119`, `app/ponto/motor_calculo_v2.py:1945,2998–3001,3281–3287,3452–3454,3533–3539`.

### Perguntas de lei: 0 abertas

1. **Qual minuto sai?** O diurno primeiro, no conjunto de pares do dia. A vigência muda a classificação histórica, e C1 (2) resolve a ordem do desconto depois que a FT foi promovida. `app/ponto/motor_calculo_v2.py:753–765`, `app/ponto/calculador/regras.py:393–433`.
2. **Como tratar a comp. 10?** Pelo rito L-113, com DIFF antes do ato de frota e aviso ao DP se houver mudança aplicável. A guarda da 09 está cadastrada. Prova de pouso pedida no anexo: hash 09 intacto, zero colab-dia com `S=0` movido, contagem dos dias de dois pares FT na 10 e 24x48 em linha própria. Esses resultados de frota estão [nao verificado]. `app/docs/LEIS.md:155–156`, `app/ponto/services/fechamento.py:37–50`.

## 28/11 17:21 · sessao 3423a0d714f5 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

**REPROVADO no recorte c1.** Caracas e Moncton passam nos cenários do selo. A varredura ainda perde o início de minutos reais quando o offset muda por segundos e pode atrasar o alarme. O selo também perdeu a capacidade de detectar a exclusão do dia civil `+2`. `bin/rc_sem_colher.py:141`, `bin/rc_sem_colher.py:166`, `bin/tests/test_rc_sem_colher.sh:318`, `bin/tests/test_rc_sem_colher.sh:325`

Conferi os blobs dos dois arquivos contra os identificadores do diff anexo, validei a sintaxe Bash e fiz as sondas em memória. Hash do commit `4e1767c73`, execução integral do selo, instalação do vercodex e comportamento em produção ficam [nao verificado]. O selo integral cria e apaga arquivos durante a execução. `bin/tests/test_rc_sem_colher.sh:52`, `bin/tests/test_rc_sem_colher.sh:418`

## 1. Quem escreve e quem lê

| Campo | Escritores e leitores |
|---|---|
| `.rc`, conteúdo e metadados | O `EXIT` de `codex_pergunta.sh` escreve `chamada=`, `rc=` e `fim=` num temporário e publica por `mv`, sob a trava da resposta do construtor. A escrita dá o `mtime` do conteúdo e o rename atualiza o `ctime`. Há também recibos de pista, gravados pela coleta de `ssh pista espera` e lidos por `pista_certifica.sh` como prova de job, SHA, `rc` e OOM. O censo de todos os escritores reais fica [nao verificado]. `bin/codex_pergunta.sh:570`, `bin/codex_pergunta.sh:577`, `bin/disjuntor.py:2018`, `bin/pista_certifica.sh:13`, `bin/pista_certifica.sh:51` |
| `mtime`, `ctime` e texto no juiz | `_obras_vivas` usa `mtime` das pastas para a janela de vida, `stat` preliminar para decidir se abre e `fstat` para escolher o `.rc`. O texto vem do mesmo descritor. As duas listas usam `mtime` em segundos para a folga e a ordenação, e o formatam no fuso local. Só `SEM COLHER` usa `--min-idade` e extrai `rc=` do texto, com fallback no primeiro número ou `?`. Após a consulta inicial, a espera usa `-cnewer` e compara o `ctime` do `.rc` com o `mtime` da marca de início. O Stop pode ler o mesmo arquivo via `arquivo=`, em nanossegundos, para provar avanço entre observações. São comparações de eventos distintos. `bin/rc_sem_colher.py:75`, `bin/rc_sem_colher.py:89`, `bin/rc_sem_colher.py:103`, `bin/rc_sem_colher.py:124`, `bin/rc_sem_colher.py:153`, `bin/disjuntor.py:2020`, `bin/hook_stop_fila1.py:585`, `bin/hook_stop_fila1.py:730` |
| Marca do `RELATO` | A regra atribui a marca à sessão que colheu o `.rc`. O `RELATO` registra que `logs/marca_job_vivo.py` gravou uma marca, foi retirado e teve a marca desfeita. `marcas_datadas` lê a chave `(obra, caminho, HH:MM do mtime)` e guarda tipo e `HH:MM` da linha. `SEM COLHER` usa só a existência da chave. `SEM PROXIMA` lê as horas de `colhido` e veta `superado` na mesma chave. O processo que gravou cada marca e a coincidência entre o fuso da sessão e o dos leitores ficam [nao verificado]. `CLAUDE.md:337`, `app/docs/RELATO.md:15402`, `bin/rc_sem_colher.py:59`, `bin/rc_sem_colher.py:128`, `bin/rc_sem_colher.py:157` |
| Stdout, status e `--resumo` | O `main` imprime as duas classes, com horas locais sem data, offset ou instante inferido. Com a flag, imprime uma linha final com as contagens e `min_idade` em segundos. O status `3` significa que ao menos uma classe listou. A espera deixa o stdout passar, entra no laço com `0`, pula com `3` e valida o status do juiz depois do `find` final. O vercodex descrito no anexo chama `--min-idade 900 --resumo`, imprime o resumo recebido, limita os detalhes e informa o status do juiz. A versão antiga registrada no `RELATO` contava todo stdout como `SEM COLHER`. Há também uma divergência textual de unidade temporal: o contrato no `RELATO` diz “menos de 15 min”, mas `--min-idade 900` exige idade **maior** que 900 s, inclusive excluindo exatamente 900 s. `bin/rc_sem_colher.py:124`, `bin/rc_sem_colher.py:184`, `bin/rc_sem_colher.py:196`, `bin/disjuntor.py:2020`, `vercodex.py:165` no anexo, `app/docs/RELATO.md:13937`, `app/docs/RELATO.md:14473` |
| `logs/vagas/vaga.k` e `.json` | O Code provisiona o inode. O titular em `codex_admissao.py` toma e sonda o `flock`, revalida o inode e passa o descritor ao executor. O construtor em `codex_pergunta.sh` lê e publica atomicamente o JSON em `abre`, `inicia` e `fecha`, conferindo `id_chamada` para atualizar e arquivando o registro anterior no reuso. O JSON é projeção diagnóstica e persiste após o fecho. `codex_vagas_estado.py` lê `vagas.log`. O juiz de `.rc` ignora a pasta `vagas`; no diff, o acesso ao JSON aparece no fixture e no mutante. `CLAUDE.md:395`, `bin/codex_admissao.py:205`, `bin/codex_admissao.py:235`, `bin/codex_admissao.py:297`, `bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:295`, `bin/codex_vagas_estado.py:18`, `bin/rc_sem_colher.py:51`, `bin/rc_sem_colher.py:93`, `bin/tests/test_rc_sem_colher.sh:340`, `bin/tests/test_rc_sem_colher.sh:484` |

## 2. Ocorrências, bordas e custo

- **Há ocorrência real perdida e há seleção posterior à mais antiga.** Na sonda com `Africa/Monrovia`, `.rc` em `07/01/1972 00:43:40 UTC`, hora local `23:59:10` sob offset `−00:44:30`, a grade fica em `:30` UTC. Depois da virada para UTC, a marca `00:45` começa em `00:45:00`. Com `agora=00:45:10`, o juiz retorna `None`. Depois escolhe `00:45:30`. Às `01:01:01` já se passaram 901 s desde o fim real do minuto, mas o juiz só lista a partir de `01:01:31` em segundos inteiros. A própria marca parcial `00:44`, que começa às `00:44:30` nessa virada, termina às `00:45:00`, enquanto o código soma 60 s. `bin/rc_sem_colher.py:141`, `bin/rc_sem_colher.py:166`
- **Bordas.** Com timestamps positivos e a grade alinhada, `int(agora)+1` inclui o segundo inteiro de `agora` e exclui o seguinte. O piso inclui o minuto do `.rc` fracionário. O prazo exclui exatamente 900 s após o fim inferido e inclui qualquer fração acima disso. Um `.rc` futuro pode vencer a seleção e ocultar o anterior. Se seu piso estiver no futuro, a busca é vazia. Se estiver no minuto corrente, o início desse minuto ainda cabe, sem prazo vencido. No helper isolado, timestamps negativos quebram as duas bordas por truncamento em direção a zero: em UTC, `rc=-120`, `agora=-60.5`, marca `23:59` devolve `-60`, que é futuro. O coletor só seleciona `mtime > 0`. `bin/rc_sem_colher.py:95`, `bin/rc_sem_colher.py:109`, `bin/rc_sem_colher.py:124`, `bin/rc_sem_colher.py:143`, `bin/rc_sem_colher.py:166`
- **Um mínimo por linha, depois um máximo por `.rc`.** Para um `.rc` de `10:00:30`, marcas `10:05` e `10:50`, e consulta às `11:00:30`, confirmei que a primeira sozinha lista e as duas juntas ficam fora. A linha mais recente governa o prazo. Esse comportamento importa também para marcas duplicadas em horários diferentes, que aparecem no `RELATO` da cópia. `bin/rc_sem_colher.py:159`, `bin/rc_sem_colher.py:165`, `app/docs/RELATO.md:14199`, `app/docs/RELATO.md:14206`
- **Custo por chamada.** Cada linha `colhido` da chave selecionada que passa a guarda de `superado` custa até **1.442 `localtime`**, incluindo o do piso. A compreensão percorre a faixa inteira mesmo se achar a primeira candidata logo no início. Duas linhas para a mesma chave podem custar 2.884 chamadas. No `RELATO` da cópia contei 678 linhas `colhido` aceitas pelo parser, em 676 chaves de 47 obras, com 674 chaves de uma linha e duas de duas. Isso é um censo do texto. As chaves efetivamente selecionadas na frota e o custo de I/O em produção ficam [nao verificado]. `bin/rc_sem_colher.py:59`, `bin/rc_sem_colher.py:89`, `bin/rc_sem_colher.py:141`, `bin/rc_sem_colher.py:159`, `app/docs/RELATO.md:14199`, `app/docs/RELATO.md:14790`

## 3. O que derruba os mutantes

- **Tempo.** Repetida em Nova York, Caracas e virada comum derrubam as três cópias de `marca-mais-recente` pela mesma regra, com duas ocorrências possíveis e um resultado determinado pela escolha da primeira. Moncton derruba `marca-sem-dia-anterior` e `marca-por-mktime` com uma única ocorrência dentro da janela. Em `moncton-cedo`, tirar o piso admite uma ocorrência anterior ao `.rc` e muda a resposta para lista. As guardas de teto, `HH:MM`, virada e piso fracionário testam o helper diretamente. `proxima-piso-fracao` cai por `TypeError` do `range`. O prazo tem testemunhas próprias em 899, 900 e 901 s. `bin/tests/test_rc_sem_colher.sh:112`, `bin/tests/test_rc_sem_colher.sh:269`, `bin/tests/test_rc_sem_colher.sh:318`, `bin/tests/test_rc_sem_colher.sh:350`, `bin/tests/test_rc_sem_colher.sh:463`, `bin/tests/test_rc_sem_colher.sh:467`, `bin/tests/test_rc_sem_colher.sh:477`
- **Demais contratos.** Os mutantes de forma, `ctime`, status, gramática, idade, etapa seguinte, `superado`, passagem única, descritor, resumo e lease têm testemunhas dos respectivos contratos. O arnes exige âncora única e controle verde, mas aceita qualquer falha do caso mutado. O `perdedor` descarta stderr e exige apenas status `1` e stdout vazio. Conferi 46 rótulos, 40 substituições distintas e âncoras únicas. As repetições exatas são `espera-so-newer*`, `proxima-desligada*`, `dois-walks*`, `le-tarde-*` e `marca-mais-recente*`. Cada grupo tem controles para efeitos distintos ou cenários distintos. Outro mutante equivalente ao original em todo o universo fica [nao verificado]. `bin/tests/test_rc_sem_colher.sh:334`, `bin/tests/test_rc_sem_colher.sh:417`, `bin/tests/test_rc_sem_colher.sh:431`, `bin/tests/test_rc_sem_colher.sh:445`, `bin/tests/test_rc_sem_colher.sh:467`
- **Dependências.** Os casos explícitos de DST usam instantes UTC e dependem das regras históricas de `localtime`/tzdata. A fixture ainda chama `mktime` para a base comum, e os casos de meia-noite, fração e dia comum o usam para construir instantes. `marca-por-mktime` depende dessa função na variante, mas em Moncton a omissão do dia civil anterior é o que a derruba na sonda. Remoção e troca entre obras dependem do `sorted` de `OBRA-A` antes de `OBRA-B`, e as duas ordens do perdedor são impostas pela travessia raiz/subpasta. Permissões `000` exigem que o executor respeite a recusa. `bin/rc_sem_colher.py:91`, `bin/tests/test_rc_sem_colher.sh:115`, `bin/tests/test_rc_sem_colher.sh:146`, `bin/tests/test_rc_sem_colher.sh:213`, `bin/tests/test_rc_sem_colher.sh:233`, `bin/tests/test_rc_sem_colher.sh:478`
- **Há dependência de relógio e escalonamento.** As árvores antigas e parte dos casos `proxima` usam `date`. Os casos de espera e rename usam duração ou `sleep`. O mutante `relogio-de-parede` sobrevive se o relógio real coincidir com o intervalo que produz o mesmo resumo da fixture. Reproduzi a sobrevivência em memória fazendo o relógio da variante coincidir com o `agora` injetado. No caso de lease, `flock -n` sonda após 0,3 s e o titular dorme 3 s. Pode haver atraso antes da aquisição ou soltura entre a sonda e a leitura. O mutante verifica apenas a presença do nome da obra no JSON, então cai mesmo com JSON residual e lock livre. `bin/tests/test_rc_sem_colher.sh:60`, `bin/tests/test_rc_sem_colher.sh:85`, `bin/tests/test_rc_sem_colher.sh:292`, `bin/tests/test_rc_sem_colher.sh:340`, `bin/tests/test_rc_sem_colher.sh:382`, `bin/tests/test_rc_sem_colher.sh:483`

## 4. O que ficou mais frouxo

**A cobertura do dia civil `+2` ficou mais frouxa.** Nos dois casos de Nova York, a ocorrência `+1` já basta para o resultado esperado pela regra da mais antiga. A retirada de `+2` passa pelos dois. O mutante é equivalente **nesses casos**, mas não pela regra geral. Na sonda com `America/Sao_Paulo`, `.rc` em `03/11/2018 23:50 −0300`, marca `00:10` e consulta em `05/11 00:26:01 −0200`, o dia 04 pulou `00:10`. Só `+2` cabe e o juiz lista. `bin/rc_sem_colher.py:144`, `bin/tests/test_rc_sem_colher.sh:155`, `bin/tests/test_rc_sem_colher.sh:318`

Os casos originais de `802b7c0fc` continuam na lista. Frente ao c4b descrito no ver4, saíram `marca-dois-dias`, os três `marca-palpite-repetida*` e `marca-so-edt`. As expectativas de duas ocorrências e hora repetida mudaram de acordo com a regra nova. A asserção de resumo sem flag ficou mais forte e foram acrescentadas as guardas de perdedor e relógio. A comparação exaustiva de todas as asserções com o blob de c4b fica [nao verificado]. `bin/tests/test_rc_sem_colher.sh:299`, `bin/tests/test_rc_sem_colher.sh:318`, `bin/tests/test_rc_sem_colher.sh:413`, `bin/tests/test_rc_sem_colher.sh:467`, `bin/tests/test_rc_sem_colher.sh:448` no c4b conforme o anexo ver4

## 5. Classes de reprovação

- **Selo sem mordida e campo com dois significados.** A perda de cobertura de `+2` e a prova parcial da lease estão presentes. O `HH:MM` do `.rc` funciona como apresentação e como identidade. Uma reescrita no mesmo caminho e minuto herda a marca. O texto tem também divergência entre a idade descrita no contrato e o corte efetivo. `bin/tests/test_rc_sem_colher.sh:318`, `bin/tests/test_rc_sem_colher.sh:340`, `bin/rc_sem_colher.py:126`, `bin/rc_sem_colher.py:158`, `app/docs/RELATO.md:13937`
- **Derivação e relógio.** O `main` injeta um `agora` nas duas listas e materializa uma passagem. As listas repetem a aplicação da folga, a formatação da chave e a leitura do parser comum. O parser e a fonte das marcas são compartilhados. A espera delega a classificação inicial ao juiz. No trecho, não apareceu segundo juiz de domínio, escritor de produção novo, nova ordem de trava ou `except` novo. A escritura histórica de `marca_job_vivo.py` é registrada como desfeita. `bin/rc_sem_colher.py:121`, `bin/rc_sem_colher.py:151`, `bin/rc_sem_colher.py:189`, `bin/disjuntor.py:2020`, `app/docs/RELATO.md:15402`, `app/core/juizes.py:190`
- **Pouso e escopo.** O `RELATO` registra a dependência entre as raias e o pouso da CUSTO F1 anterior ao despacho. O pouso deste hash e o cumprimento de todos os pré-requisitos ficam [nao verificado]. O BACKLOG ainda descreve a parte de ORDEM VIVA, sem job ou `PAREI` por mais de 10 min, com indicação do próximo passo. O `main` entregue cobre as duas classes de `.rc` e o recorte de vínculo. `app/docs/RELATO.md:2`, `app/docs/RELATO.md:15405`, `app/docs/BACKLOG.md:2264`, `bin/rc_sem_colher.py:192`

## 6. Fidelidade do docstring

**Parcial.** São fiéis a folga de 5 s, o corte estrito de 900 s sobre o fim **calculado**, a leitura pelo mesmo descritor, o resumo e a ausência de filtro por lease. O vínculo do sidecar Codex com `id_chamada` existe, e o arquivo pode ser publicado antes da soltura do `flock`. A caracterização demonstrada é que um `.rc` intermediário **elegível** pode acordar a espera, inclusive com lease. O teste usa um órfão já presente e uma lease fabricada. Um vínculo factual com agente Opus real fica [nao verificado]. `bin/rc_sem_colher.py:27`, `bin/rc_sem_colher.py:106`, `bin/rc_sem_colher.py:166`, `bin/rc_sem_colher.py:201`, `bin/codex_pergunta.sh:554`, `bin/codex_pergunta.sh:577`, `bin/tests/test_rc_sem_colher.sh:340`

A promessa de **toda** ocorrência real e de **nunca** esconder parada excede o código. Além da mudança de offset com segundos, vale o máximo entre as linhas, o `.rc` pode vencer antes de a marca amadurecer e exatamente 24 h ainda passa no corte. `superado` vale para a chave do `.rc`, e reescrita pode preservar o mesmo minuto. `read(200)` está em modo texto, portanto são até 200 caracteres. A “foto” é a passagem materializada que as listas compartilham, com o `RELATO` lido antes do relógio e dos `stat`. `bin/rc_sem_colher.py:8`, `bin/rc_sem_colher.py:19`, `bin/rc_sem_colher.py:86`, `bin/rc_sem_colher.py:89`, `bin/rc_sem_colher.py:108`, `bin/rc_sem_colher.py:144`, `bin/rc_sem_colher.py:158`, `bin/rc_sem_colher.py:165`, `bin/rc_sem_colher.py:189`

## 28/11 16:49 · sessao fc31e91bb395 · PISTA3-CHROMIUM-SAI · leitura · origem=Code

**A falha também ocorreu na pista 2.** O quinto job, `1128093006_df24302c`, foi enviado a `pista`, alias documentado da pista 2, e registrou `Chromium encerrou (0)`. Isso derruba a leitura de que a falha é exclusiva da pista3. O BACKLOG registra que o teste passou na `int1` de **FERIADO-UM-JUIZ**. O quinto trecho é de **CUSTO-DE-COORDENACAO**, outro job e outro SHA, então os dois resultados podem coexistir. [CLAUDE.md:129](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/CLAUDE.md:129), [app/docs/BACKLOG.md:2672](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/BACKLOG.md:2672), [app/docs/RELATO.md:15163](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15163), anexo `logs/CUSTO-DE-COORDENACAO/f4pouso/g.log:8053`.

## 1. Lançador e ponto da falha

- O Python resolve `chromium` ou `chromium-browser` pelo `PATH`, cria um `TemporaryDirectory` por chamada a `_mede()` e executa `node smoke_feriado_chromium.js <executável> <HTML> <largura> [<respostas-htmx.json>]`. Captura stdout e stderr, dá 120 s ao Node e exige retorno zero antes de ler a medição. [app/core/tests/test_smoke_chromium.py:76](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_chromium.py:76), [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561).
- O Node chama `spawn()` com `--headless=new`, `--no-sandbox`, `--disable-gpu`, `--disable-dev-shm-usage`, `--disable-background-networking`, `--host-resolver-rules=MAP * 0.0.0.0`, `--enable-logging=stderr`, `--v=0`, `--no-first-run`, `--remote-debugging-pipe` e `--user-data-dir=<diretório do HTML>/perfil`, seguido de `about:blank`. O DevTools usa os descritores 3 e 4. A lista de argumentos não inclui porta TCP de depuração. [app/core/tests/smoke_feriado_chromium.js:18](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:18), [app/core/tests/smoke_feriado_chromium.js:60](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:60).
- O listener é instalado logo após o `spawn`. Qualquer `exit`, inclusive com `codigo=0`, chama `falha()`, que rejeita os comandos DevTools pendentes e emite `fim` com a última etapa conhecida. A linha 39 do stack identifica o listener, mas a etapa e o comando pendente em cada queda ficam **[nao verificado]**. Há um caminho no código para uma rejeição escapar dos handlers de `mede()`: o callback de `Fetch.requestPaused` descarta a promessa retornada por `responde()`. Que essa tenha sido a promessa rejeitada nos cinco jobs fica **[nao verificado]**. [app/core/tests/smoke_feriado_chromium.js:26](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:26), [app/core/tests/smoke_feriado_chromium.js:52](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:52), [app/core/tests/smoke_feriado_chromium.js:68](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:68), [app/core/tests/smoke_feriado_chromium.js:112](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:112).

**Medida 1/2 e 2/2.** O BACKLOG diz «antes da medida 2/2» para `int2` e `int3`. Na cópia, `test_MORDE_gatilho_ausente` seleciona um único cenário (`base.html`, página, feriado, 1366) e chama `_mede()` uma vez. Se chega ao ponto esperado, a sonda remove o `summary`, registra a presença do campo, do formulário e do gatilho, e encerra com `Gatilho ausente no calendário` antes de medir geometria ou clicar. `_mede()` roda antes do `assertRaisesRegex` que verifica essa mensagem. Os trechos não trazem o JSON da sonda. A correspondência de «1/2» e «2/2» com etapas do código e o que chegou a ser medido em cada queda ficam **[nao verificado]**. [app/docs/BACKLOG.md:2672](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/BACKLOG.md:2672), [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:298](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:298), [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606), [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:720](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:720), [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764).

## 2. Hipóteses para a saída com código 0

| Hipótese | O que a evidência permite concluir |
|---|---|
| Segunda instância com o mesmo perfil ou porta | O código cria perfil por chamada e usa pipe. Isso descarta colisão de uma porta de depuração **configurada pelo smoke** e enfraquece a hipótese de perfil duplicado. Compartilhamento efetivo de perfil, lock ou alteração de argumentos pelo executável instalado **[nao verificado]**. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561`, `app/core/tests/smoke_feriado_chromium.js:18`. |
| Pai encerrado ou pipe fechado | O Node ainda executou o callback de `exit`, então aquele Node estava vivo ao observar a saída do filho. Fechamento anterior de um pipe, encerramento ordenado do Chromium ou ação de um supervisor **[nao verificado]**. `app/core/tests/smoke_feriado_chromium.js:38`, anexo `logs/FERIADO-UM-JUIZ/pouso/int3/g.log:7800–7804`. |
| `/dev/shm` ou área temporária | A flag `--disable-dev-shm-usage` está presente e uma linha anterior do BACKLOG registra `/dev/shm` como descartado. Os trechos não mostram capacidade, inodes, erro de alocação ou a medição que sustentou o descarte. Saturação de `/dev/shm` ou do temporário **[nao verificado]**. `app/core/tests/smoke_feriado_chromium.js:19`, `app/docs/BACKLOG.md:1929`, anexo `logs/FERIADO-UM-JUIZ/pouso/int2/g.log:7770–7785`. |
| D-Bus | Os cinco trechos mostram erros de endereço do barramento e avisos de UPower/ScreenSaver antes do stack. Isso confirma o erro de D-Bus. Seu papel na saída do Chromium **[nao verificado]**, inclusive se as mesmas mensagens aparecem nos runs verdes. Anexo `logs/E4C-F5-INSTANTE/canario/a5/inteira2/g.log:8211–8223` e `logs/CUSTO-DE-COORDENACAO/f4pouso/g.log:8042–8054`. |
| OOM ou pressão de memória | O `0` é o código observado para o filho direto, incompatível com ele próprio ter sido reportado ao Node como morto por `SIGKILL`. O RELATO registra `oom=0` para `int2` e `int3`. Morte de outro processo do Chromium, pressão sem OOM ou OOM nos demais jobs **[nao verificado]**. `app/core/tests/smoke_feriado_chromium.js:39`, `app/docs/RELATO.md:15207`, `app/docs/RELATO.md:15232`. |
| Timeout do script | O prazo JS de 30 s começa depois da configuração CDP, logo antes de `Page.navigate`, e produz o motivo `Chromium sem medição concluída…`. O limite Python de 120 s se aplica ao Node. O stack do anexo é do `exit` do Chromium. Se algum prazo venceu ou se o `kill()` do `finally` já tinha sido chamado quando ocorreu o `exit`, **[nao verificado]**. `app/core/tests/smoke_feriado_chromium.js:89`, `app/core/tests/smoke_feriado_chromium.js:101`, `app/core/tests/smoke_feriado_chromium.js:112`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, anexo `logs/FERIADO-UM-JUIZ/pouso/int2/g.log:7777–7785`. |

## 3. Outros smokes e os cinco jobs

`test_smoke_chromium.py` chama o Chromium **diretamente do Python** em `abre()`, com as mesmas quatro flags básicas de headless, sandbox, GPU e shm. Usa `--virtual-time-budget=4000`, `--dump-dom`, URL `file://` e `--window-size` opcional. Esse comando não passa perfil explícito nem flags DevTools. Geofence e retrato da folha usam `abre()`. O smoke do formulário de feriado chama o binário diretamente com seu próprio `subprocess.run()` e `--dump-dom`. [app/core/tests/test_smoke_chromium.py:104](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_chromium.py:104), [app/core/tests/test_smoke_chromium_fio_geofence.py:147](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_chromium_fio_geofence.py:147), [app/folha/tests/test_retrato_folha_smoke_chromium.py:263](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/folha/tests/test_retrato_folha_smoke_chromium.py:263), [app/core/tests/test_smoke_clique_feriado_form.py:69](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/test_smoke_clique_feriado_form.py:69).

Cada trecho termina com `failures=1`. O RELATO da cópia atribui todas as cinco falhas ao módulo `test_smoke_clique_feriado_vira_trabalho`. **C7 caiu em outro caso do mesmo módulo**, `test_MORDE_excecao_na_medicao`. A execução ou o resultado individual dos smokes dos outros módulos fica **[nao verificado]**. [app/docs/RELATO.md:15163](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15163), [app/docs/RELATO.md:15207](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15207), [app/docs/RELATO.md:15232](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15232), [app/docs/RELATO.md:15412](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15412), [app/docs/RELATO.md:15424](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15424).

## 4. Comandos de leitura para a pista3

**Recibo, teste exato e diagnóstico anterior ao stack.** A cópia documenta `espera` e `log` para a pista3. Os comandos abaixo consultam os quatro jobs já lançados. Disponibilidade dos recibos e logs no host **[nao verificado]**. [bin/suite.sh:455](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/bin/suite.sh:455), [bin/suite.sh:482](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/bin/suite.sh:482).

```bash
for job in 1128161808_09dc7235 1128154950_de3ba88b \
           1128104940_349adabd 1128103637_349adabd; do
  ssh -o BatchMode=yes pista3 espera "$job"
  ssh -o BatchMode=yes pista3 log "$job" 1000000 |
    rg -n -i -C 4 '^(FAIL|ERROR):|^AMBIENTE (job|sha)=|^Ran |^FAILED|chromium encerrou|sem medição concluída|TimeoutExpired|EPIPE|Singleton(Lock|Socket|Cookie)|process.?singleton|dbus|/dev/shm|no space left|out of memory|oom'
done
```

**OOM histórico e estado do contêiner.** No shell do host, confira o fuso com `date -Is` antes de usar a janela extraída dos horários do anexo. Informe em `cid` o ID do contêiner da suite se ele ainda existir. Compare o horário e os PIDs de eventual OOM com o job. Retenção do journal, acesso ao Docker e correspondência entre PIDs do anexo e do host **[nao verificado]**. Anexo `logs/FERIADO-UM-JUIZ/pouso/int2/g.log:7770`, `logs/E4C-F5-INSTANTE/canario/a5/inteira2/g.log:8211`, [bin/suite.sh:479](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/bin/suite.sh:479).

```bash
date -Is
journalctl -k --no-pager -o short-iso \
  --since '2026-11-28 10:35:00' --until '2026-11-28 16:40:00' |
  rg -i 'oom|out of memory|killed process|memory cgroup|segfault|chromium'

docker ps -a \
  --filter ancestor=sha256:9e0d2b5dc7be142e8b9c341f811b56930d256b7328982609ed275860e1a484b1 \
  --format '{{.ID}} {{.Names}} {{.CreatedAt}} {{.Status}}'
read -r cid
docker inspect --format \
  '{{.Id}} pid={{.State.Pid}} oom={{.State.OOMKilled}} rc={{.State.ExitCode}} inicio={{.State.StartedAt}} fim={{.State.FinishedAt}} shm={{.HostConfig.ShmSize}} memoria={{.HostConfig.Memory}}' "$cid"
docker top "$cid" -eo pid,ppid,etimes,stat,args
```

**Durante uma suite já em execução**, use os PIDs do host mostrados pelo `docker top`, primeiro o Chromium principal e depois o Node. Compare o perfil e o inode com os de outra instância, observe a ordem em que pai, filho e descritores somem e compare espaço, D-Bus e contadores de memória com uma passagem verde. O bloco de cgroup abaixo é para v2. O polling pode perder um fechamento rápido e a disponibilidade desses dados **[nao verificado]**. [app/core/tests/smoke_feriado_chromium.js:18](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:18), [app/core/tests/smoke_feriado_chromium.js:38](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/core/tests/smoke_feriado_chromium.js:38), anexo `logs/FERIADO-UM-JUIZ/pouso/int3/g.log:7789–7795`.

```bash
read -r browser_pid node_pid
root="/proc/$browser_pid/root"
tr '\0' '\n' < "/proc/$browser_pid/cmdline"
perfil=$(tr '\0' '\n' < "/proc/$browser_pid/cmdline" |
  sed -n 's/^--user-data-dir=//p')
if [ -n "$perfil" ]; then
  stat -Lc 'dispositivo=%d inode=%i %n' -- "$root$perfil"
  ls -ld -- "$root$perfil"/Singleton*
fi
tr '\0' '\n' < "/proc/$browser_pid/environ" |
  rg '^(DBUS_SESSION_BUS_ADDRESS|DBUS_SYSTEM_BUS_ADDRESS|TMPDIR|XDG_RUNTIME_DIR)='
ls -ld -- "$root/run/dbus/system_bus_socket"
df -hT -- "$root/dev/shm" "$root/tmp"
df -i -- "$root/dev/shm" "$root/tmp"
if [ -n "$perfil" ]; then
  df -hT -- "$root$perfil"
  df -i -- "$root$perfil"
fi

cg=$(awk -F: '$1 == "0" {print $3}' "/proc/$browser_pid/cgroup")
cg_mount=$(findmnt -n -t cgroup2 -o TARGET | head -n 1)
for amostra in {1..50}; do
  date -Ins
  ps -p "$browser_pid,$node_pid" -o pid,ppid,etimes,stat,args
  ls -l -- "/proc/$browser_pid/fd/"{3,4} "/proc/$node_pid/fd/"*
  if [ -n "$cg" ] && [ -n "$cg_mount" ]; then
    cat "$cg_mount$cg"/memory.{events,current,max}
  fi
  sleep 0.2
done
```

## 5. Diferença entre os SHAs

**[nao verificado]** entre os quatro SHAs distintos. Executei `git log --full-history` para o JS do feriado, o Python chamador e `test_smoke_chromium.py`. A cópia devolveu `fatal: not a git repository`; sem os objetos Git, não foi possível comparar os arquivos históricos. Os cabeçalhos do anexo mostram `349adabd…` repetido em `int2` e `int3`; os demais são `09dc7235…`, `de3ba88b…` e `df24302c…`. Anexo `trechos.txt`, campos `AMBIENTE sha=` sem numeração.

O RELATO descreve alterações só de documentação para **pares específicos** envolvendo `09dc7235…`, `de3ba88b…` e `349adabd…`, e registra que o diff da F4 não toca o smoke do feriado. Esses registros não estabelecem que os três arquivos sejam idênticos **entre todos** os SHAs dos cinco jobs. [app/docs/RELATO.md:15417](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15417), [app/docs/RELATO.md:15403](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15403), [app/docs/RELATO.md:15192](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15192), [app/docs/RELATO.md:15163](/home/ronald/codex_ws/7feed735ac1c27e1deba2876d868808d6b24a33f/app/docs/RELATO.md:15163).

## 28/11 16:02 · sessao 729e01640cb8 · E4C-F5-INSTANTE · verificador · origem=Code

**REPROVADO por escopo.** O diff também altera dois dublês do vigia para corrigir um contrato que já existia na a4. `brief.md:8`, `app/chamados/tests/test_e4a2_c5_memoria.py:132`, `app/core/tests/test_fio_mudo_placar.py:128`  
`CargaDaTarefa.tarefa` publica `chamados_do_colab` consultando `fio_pelos_verbos` por PK. `_destinos_da_retencao` lê a tupla. `app/chamados/services/tarefa_do_dia.py:695`, `app/chamados/juizes.py:1792`, `app/folha/fora_da_folha.py:125`  
**Mesmos PKs e mesma ordem com a escada vigente.** A equivalência vale para todo mapa publicado pela carga. PKs reais de produção [nao verificado]. `app/chamados/juizes.py:1787`, `app/chamados/services/tarefa_do_dia.py:702`, `app/chamados/services/tarefa_do_dia.py:759`  
Os outros consumidores de `verbos` em código operacional são `porta_da_tarefa`, que projeta o mapa, e `diff_e3_sombra`, que o resume. A ficha mantém uma tradução paralela sobre o mapa do painel. `app/chamados/services/tarefa_do_dia.py:831`, `app/chamados/management/commands/diff_e3_sombra.py:71`, `app/colaboradores/services/ficha.py:155`  
Os cinco REDs passaram em memória na a5 e falharam contra a a4. Sobreviveu o mutante que suprime os PKs em dias **com** rota. `app/chamados/tests/test_e4c_f5_instante_chamados_do_colab.py:47`, `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:27`

### Bloqueante

- **Dois ajustes alheios ao recorte.** Os dublês C5 e do placar trocam `estoque` por `indeterminado` e completam os metadados dos contadores. A correção tem fundamento: o vigia da própria a4 já indexava `indeterminado`, portanto o retorno antigo causaria `KeyError` ao chegar a essa linha. É um reparo de testes herdado e independente da troca do leitor da Folha. Além dos dois testes novos, o diff traz **quatro** alterações em arquivos de teste existentes, contando o stub e o golden. `brief.md:8`, `app/chamados/tests/test_e4a2_c5_memoria.py:132`, `app/core/tests/test_fio_mudo_placar.py:128`, `a4/app/chamados/management/commands/vigiar_fio_morto.py:241`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:79`, `app/chamados/tests/f2_ressuscitar_tarefa_main.json:7`

### Equivalência, escritores e leitores

- **PKs da tela.** A a4 selecionava `verbo == 'cobrar'`. Na escada vigente, `cobrar` é o único verbo que dá `colab` quando julgado isoladamente. As duas versões percorrem o mesmo mapa na mesma ordem. Conferi também 400 mapas sintéticos em memória. Com a escada remapeada do teste, o mesmo mapa dá `(41,)` na a4 e `(20, 7)` na a5. Esse é um contraexemplo sob **outra escada**, a dependência do juiz que o brief pede. A tela usa esses destinos quando há célula, o motivo é `espelho_cobranca_indevida` e a tarefa está sem rota. `a4/app/folha/fora_da_folha.py:132`, `app/chamados/juizes.py:1787`, `app/chamados/juizes.py:1799`, `app/chamados/services/tarefa_do_dia.py:697`, `app/chamados/tests/test_e4c_f5_instante_chamados_do_colab.py:19`, `app/folha/fora_da_folha.py:125`, `app/folha/fora_da_folha.py:243`
- **`chamados_do_colab`.** Um escritor em memória, `CargaDaTarefa.tarefa`, e um leitor direto em produção, `_destinos_da_retencao`. O significado é o mesmo nos dois pontos: PKs do mapa do dia cujo **fio individual** é `colab`. O fio agregado do dia e a fila do dono são campos distintos. A ordem é observável: o mapa real nasce em PK crescente, a Folha preserva a sequência e o drawer renderiza os links nessa ordem. A segunda passagem de Resolver Dia conserva o mapa porque a única ação que ela acrescenta tem `porta=None`, fora da seleção de portas por PK. `app/chamados/services/tarefa_do_dia.py:136`, `app/chamados/services/tarefa_do_dia.py:697`, `app/chamados/services/tarefa_do_dia.py:727`, `app/chamados/services/tarefa_do_dia.py:747`, `app/chamados/services/tarefa_do_dia.py:759`, `app/chamados/services/tarefa_do_dia.py:795`, `app/folha/fora_da_folha.py:131`, `app/folha/retrato_folha.py:1122`, `app/templates/folha/_retrato_o_que_fazer.html:73`
- **`verbos`.** `alimentar_fila` traz a partição do painel e registra `None` para membro da fila sem verbo. `_portas_da_tarefa` monta e escreve o mapa da tarefa e usa os valores para o julgamento residual. A carga lê a chave para publicar a tupla. `porta_da_tarefa` repassa o mapa. A sombra lê os valores para a assinatura comparativa. Vigia, furo, beco e Folha usam outros campos da projeção. O golden normaliza as chaves do mapa como PKs de chamado. `app/chamados/juizes.py:1703`, `app/chamados/services/tarefa_do_dia.py:759`, `app/chamados/services/tarefa_do_dia.py:774`, `app/chamados/services/tarefa_do_dia.py:817`, `app/chamados/services/tarefa_do_dia.py:831`, `app/chamados/management/commands/diff_e3_sombra.py:77`, `app/chamados/services/vigia_fio.py:640`, `app/chamados/services/furo_sem_canal.py:98`, `app/escala/services/cadastro_realidade.py:557`, `app/folha/fora_da_folha.py:86`, `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:33`

### Os cinco REDs

| Teste | Mutantes que matou em memória | [nao verificado]
|---|---|
| Escada remapeada e ordem do mapa | Literal `cobrar`, juiz chamado com o mapa inteiro, seleção de `admin`, primeiro PK apenas e ordenação extra. `app/chamados/tests/test_e4c_f5_instante_chamados_do_colab.py:62` |
| Escada vigente | Mapa inteiro e seleção de `admin`. `app/chamados/tests/test_e4c_f5_instante_chamados_do_colab.py:68` |
| Mapa vazio | Omitir a chave quando o mapa está vazio. `app/chamados/tests/test_e4c_f5_instante_chamados_do_colab.py:73` |
| Folha lê na ordem publicada | Voltar ao literal da a4 ou ordenar os PKs na Folha. `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:37` |
| Tupla vazia na Folha | Voltar ao literal da a4 ou recorrer ao mapa `verbos` quando a tupla vier vazia. `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:42` |

O selo Haiku detectou o literal da a4 e passou na a5. A catraca L-129 também passou na a5. A execução foi em memória, com infraestrutura simulada e o corpo do juiz extraído da fonte. Suite Django completa [nao verificado]. `app/folha/tests/test_haiku_fora_da_folha.py:227`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78`, `app/chamados/juizes.py:1792`

### Fila e demais classes de reprovação

- **Derivação paralela preexistente.** `ficha_do_colab` lê a partição do painel e traduz `VERBOS_DO_ADMIN` e o literal `cobrar` em dono. A divergência sob remapeamento já está registrada na fila. `_portas_da_tarefa` também conserva o literal `cobrar` para excluir cobrança residual da **seleção de rota**. Para traduzir o residual em fio, ela consulta o juiz. `app/colaboradores/services/ficha.py:153`, `app/chamados/services/verbos.py:22`, `app/docs/BACKLOG.md:1016`, `app/chamados/services/tarefa_do_dia.py:774`
- **Lacuna de teste.** Os cinco REDs sobrevivem se a carga publicar a tupla vazia em dias com rota: o dublê fixa `rota=None` e só substitui o mapa. A lacuna é do contrato público da carga. O recorte da tela só consome destinos em dias sem rota. `app/chamados/tests/test_e4c_f5_instante_chamados_do_colab.py:47`, `app/folha/fora_da_folha.py:243`
- **Golden.** `[]` decorre da regra nos dois lados: os mapas gravados só têm `validar` e `decidir`, ambos de `admin`, e o normalizador transforma `()` em `[]`. A origem material da edição, se manual ou copiada de uma execução, fica [nao verificado]. O normalizador ainda não rotula PKs da chave nova, o que só aparece com tupla não vazia. `app/chamados/tests/f2_ressuscitar_tarefa_main.json:7`, `app/chamados/tests/f2_ressuscitar_tarefa_main.json:67`, `app/chamados/tests/f2_ressuscitar_tarefa_main.json:83`, `app/chamados/tests/f2_ressuscitar_tarefa_main.json:143`, `app/chamados/juizes.py:1787`, `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:30`
- **Stub.** O símbolo importado pela carga existe no módulo real. O dublê extrai a função e os literais da fonte e injeta o módulo em `sys.modules`. Isso resolve a ausência do símbolo no dublê e deixa a inicialização completa do módulo fora desse teste. O erro local de `django.db` no teste de C6 se repetiu na a4 e na a5, pelo caminho da estampa da trava. Importação no ambiente de produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:700`, `app/chamados/juizes.py:1792`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:79`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:102`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:212`, `app/chamados/services/trava_do_colaborador.py:9`
- **Juiz, escrita, trava e pré-requisito.** O delta chama a escada existente e só escreve no dicionário em memória. C17 segue no comparador. O caminho de escrita existente confere os donos antes de gravar e, no estoque, confere a trava da empresa antes da do dono. A cópia contém essas guardas e o relato registra o pouso da `PORTA-CONFERE-TRAVA` antes da abertura da F5. Pouso efetivo em produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:695`, `app/chamados/management/commands/diff_e3_sombra.py:143`, `app/chamados/models.py:4815`, `app/chamados/models.py:4915`, `app/docs/RELATO.md:98`, `app/docs/RELATO.md:105`
- **Relógio, `except` e fallback.** Os trechos novos têm zero `except`, fallback de leitura ou chamada ao relógio. A Folha passa o `agora` à carga e a carga o repassa à fila e à partição. O caminho antigo que decide **quem** ficou retido ainda chama `classificar_export` sem esse instante e pode chegar ao `localdate()` interno, enquanto a lista de **quais dias** usa o instante da borda. É a divergência de meia-noite já documentada. `app/folha/fora_da_folha.py:131`, `app/folha/fora_da_folha.py:153`, `app/folha/fora_da_folha.py:220`, `app/chamados/services/tarefa_do_dia.py:688`, `app/chamados/juizes.py:1706`, `app/folha/export.py:1042`, `app/folha/export.py:1324`

## 28/11 15:51 · sessao 82560315f659 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

A espera atual acorda por um `.rc` sem marca na entrada ou por qualquer `.rc` novo durante o laço. O filtro precisa valer nos dois pontos. `bin/disjuntor.py:2016–2022`  
A lease prova uma chamada admitida do Codex. Para opus, há declaração de raia e notificação de término, mas o vínculo exato entre um `.rc` intermediário e seu agente ficou [nao verificado]. `bin/codex_admissao.py:2–30`, `bin/raias_estado.py:13–21`, `bin/disjuntor.py:474–490`  
O marcador da cópia aponta para o plano `ORDEM-VIVA-2811-1450`. O hook resolve esse plano, e a próxima obra executável vem do adendo. `app/docs/BACKLOG.md:8,1932–1933`, `bin/hook_stop_fila1.py:246–284,332–343`  
O encaixe é no leitor e na espera existentes. O prazo de dez minutos depende de um início de ociosidade por obra, cuja fonte ficou [nao verificado]. `app/docs/BACKLOG.md:2264`, `bin/rc_sem_colher.py:50–83`  
O RELATO registra o pouso `824500282` e põe esta fatia em seguida na raia instrumento. A construção integral ainda tem três perguntas de corte. `app/docs/RELATO.md:15396–15399`

## 1. Mapa da espera

- **`RC SEM COLHER`.** `sem_colher` percorre pastas `logs/<OBRA>` com ID em caixa alta, dígitos e hífen e recência de 24 h. Considera o `.rc` regular mais novo da obra, exige idade estritamente maior que `--min-idade` e o exclui se houver arquivo não `.rc` mais de 5 s posterior ou marca `colhido|superado` com **obra, caminho relativo e HH:MM local do mtime**. O CLI devolve `3` quando lista e `0` quando vazio. Erro de leitura sobe. `bin/rc_sem_colher.py:13–14,21–36,46–83,86–107`
- **`ESPERA_UNICA`.** Cria a referência de tempo antes da consulta. O `3` do leitor pula o laço e o comando completo sai com sucesso. Com `0`, o laço procura `.rc` por `ctime` a cada 5 s por até 300 s, inclusive publicação por rename. A listagem final repete o `find` bruto. Assim, filtrar somente a entrada deixa um intermediário novo acordar pelo laço. Deixar o `3` bruto na entrada faz sucessivas esperas voltarem imediatamente pelo mesmo intermediário. `bin/disjuntor.py:2015–2022`, `bin/tests/test_rc_sem_colher.sh:75–103`
- **Demais leitores.** `vercodex` é documentado com `--min-idade 900`, que exclui idades de até 900 s. O RELATO registra uma versão de `~/vercodex.py` que contava todo o stdout, portanto a saída padrão merece compatibilidade. O executável de `vercodex` e o corpo de `logs/espera_unica.sh` ficaram [nao verificado]. A cópia documenta esse shell como espera de `.rc` ou 5 min. O fluxo atual do Stop consulta painel, prova de espera e fila, sem chamada ao leitor de RC nesse caminho. `bin/rc_sem_colher.py:2–4,76,96–107`, `app/docs/RELATO.md:13886,14467–14471,14493`, `bin/hook_stop_fila1.py:1700–1747`

## 2. Censo dos fatos

| Fato | Escritor e leitores | Significado que a espera pode usar |
|---|---|---|
| **RC e marca** | O produtor publica o `.rc`. No Codex construtor, o trap do wrapper publica o sidecar com `chamada=`, `rc=` e `fim=` por rename. A sessão registra a colheita no RELATO após ler o RC individualmente. `sem_colher` lê arquivo e marca. `bin/codex_pergunta.sh:566–584`, `bin/rc_sem_colher.py:26–43,71–82`, `app/docs/RELATO.md:15396` | O sidecar do wrapper é **fim daquela chamada**, mesmo durante a breve janela em que a lease segue presa. Um `.rc` genérico fornece o resultado numérico, sem identidade de produtor ou etapa no contrato do leitor. `bin/codex_pergunta.sh:577–584`, `bin/rc_sem_colher.py:39–43` |
| **Codex construtor** | O titular `codex_admissao.py` toma os flocks da vaga e do diretório da wt e passa os descritores ao executor. `codex_pergunta.sh` escreve a projeção `vaga.k.json` com obra, wt e ID de chamada e a trilha `vagas.log`, lida por `codex_vagas_estado.py` e pelo ESTADO. `bin/codex_admissao.py:188–223,260–271,296–308`, `bin/codex_pergunta.sh:295–314,552–558`, `bin/codex_vagas_estado.py:4–10`, `bin/gerar_estado.py:278–286` | O kernel prova ocupação. A projeção dá identidade diagnóstica e a trilha dá histórico. Um `abriu` sem `fechou` ou um JSON antigo junto de uma vaga retomada não prova a mesma chamada. O flock da wt prova admissão naquela wt pelo titular, com a associação à obra a conferir. O ramo Codex de leitura usa slots, sem essa lease de construtor. `bin/codex_admissao.py:4–7,20–30`, `bin/codex_pergunta.sh:510–555,679–703,781–800` |
| **Opus construtor** | `raia_agente.sh` é o escritor canônico de `OBRA`, `QUEM`, `DESDE` e `FALTA`, com baixa explícita. `raias_estado.py` lê para o ESTADO. O harness escreve lançamento e término no transcript principal. `disjuntor.agentes_sem_entrega` lê esses eventos, e o Stop o usa para CLEAR e B1. A admissão já resolve a obra pelo prompt ou pela cópia. `bin/raia_agente.sh:40–81`, `bin/raias_estado.py:13–21,51–70,125–146`, `bin/gerar_estado.py:213–215`, `bin/disjuntor.py:474–490,1959–1972`, `bin/hook_stop_fila1.py:1138–1148,1515–1519` | Na raia, “vivo” é **declarado e ainda não baixado**. No transcript, é **lançado e ainda sem notificação terminal**. A associação do `.rc` ao `agent_id` e a cobertura de morte sem notificação ficaram [nao verificado]. `bin/raias_estado.py:16–21`, `bin/disjuntor.py:474–490`, `bin/rc_sem_colher.py:39–43` |
| **VM suite** | `trava_teste.sh` toma o flock global e grava `.quem`. `suite.sh`, régua e pre-push usam a trava. `--quem` lê o texto, e o handoff testa o flock. `bin/trava_teste.sh:21–42`, `bin/suite.sh:539–564`, `bin/regua.sh:162–165`, `bin/pre-push.sh:142`, `bin/handoff_sessao.sh:261–279` | O flock prova que o recurso está tomado. `.quem` é rótulo e PID do chamador, atualizado na saída normal. A trava sozinha não identifica obra nem pedido que aguarda vez. `bin/trava_teste.sh:21–42`, `bin/suite.sh:559–564` |
| **Pista3** | O despacho documentado vincula obra, job e caminho do resultado. `pede` aceito dá ID, `estado` distingue fila, execução e fim, e o lançador remoto escreve o recibo final que `pista_certifica.sh` confere. O código da cópia ainda consulta o host `pista` fixo. O escritor remoto do `estado` e um índice uniforme obra → `(host, id, sha)` ficaram [nao verificado]. `app/docs/RELATO.md:14875–14882,15318`, `app/docs/BACKLOG.md:1931,2202`, `bin/suite.sh:379–390,442–461`, `bin/pista_certifica.sh:9–17` | Para evitar despacho duplicado, a evidência seria o **job exato** aceito e em fila ou rodando no host de origem. O recibo com `fim=` prova término. Ausência de recibo, por si só, deixa o estado [nao verificado]. `bin/suite.sh:383–390,446–461`, `bin/pista_certifica.sh:13–17` |
| **`ESPERANDO` no RELATO** | A sessão declara no painel. O wrapper construtor fornece a frase no stderr. O Stop verifica produtor/PID por `/proc`, executável, argv e starttime, e exige prova de cada campo declarado. A prova por arquivo compara avanço entre leituras e usa memória própria do hook. `CLAUDE.md:275–279`, `bin/codex_pergunta.sh:741–746`, `bin/hook_stop_fila1.py:631–680,693–739,837–887` | Prova pontual de produtor para devolver o turno. O painel cobre uma espera declarada e o formato não traz vínculo geral obra → agente → `.rc`. `bin/hook_stop_fila1.py:500–510,861–885` |

## 3. ORDEM VIVA, `PAREI` e encaixe

O marcador é mantido à mão e preservado pelo gerador. Stop, handoff, `backlog_estado`, `interrompidas_estado` e o selo O158 reutilizam o juiz do hook. Na cópia, `1450` substitui `1405` e herda sua raia instrumento. `_proximo_da_fila` devolve o ID do plano e texto truncado. `_itens_andaveis` enumera a tabela em ordem física. Para avisar “obra e próximo passo”, a fonte é o adendo apontado pelo marcador, com seus pré-requisitos. Um leitor já existente da sequência executável por raia ficou [nao verificado]. `bin/gerar_backlog.py:113–121`, `bin/gerar_estado.py:233–234`, `bin/handoff_sessao.sh:58–86`, `bin/backlog_estado.py:56–62`, `bin/interrompidas_estado.py:85–94`, `bin/tests/test_hook_nao_cobra_congelado.sh:105–151`, `app/docs/BACKLOG.md:8,1932–1933`, `bin/hook_stop_fila1.py:246–309,332–343,368–378`, `CLAUDE.md:451`

O `PAREI` comum é declaração da sessão no topo do RELATO. O hook julga se o `PAREI: !` trava o ID inteiro do item em curso, com guardas para CLEAR, COTA e SONDA. `_relato_parou` responde à pergunta mais ampla de devolver o turno. Há escritor próprio para `PAREI: censo-<OBRA>`, via `esteira_vigia.no_topo`, com prova do wrapper de censo compartilhada por Stop, handoff e alarme. O alarme mede idade da **sessão** e busca `PAREI` numa janela maior. Para o prazo desta fatia, o início de um intervalo contínuo sem job e sem trava daquela obra ficou [nao verificado]. `CLAUDE.md:275–285`, `bin/hook_stop_fila1.py:462–470,516–538,779–834,1533–1616`, `bin/disjuntor.py:311–338`, `bin/handoff_sessao.sh:133–152`, `bin/alarme_sessao_ociosa.py:119–155`

**Desenho proposto.** Dar ao leitor existente um modo explícito para a espera e preservar o inventário padrão. Aplicar a mesma decisão na entrada, aos candidatos novos por `ctime` e à saída. Adiar somente um intermediário positivamente vinculado àquela construção ainda em curso. Um final identificado acorda, inclusive com outro agente da mesma obra vivo. Sem prova do vínculo, o RC conserva a elegibilidade atual. O aval reserva `colhido` à leitura individual e o RELATO registra a reversão da marca em lote. `app/docs/BACKLOG.md:2264`, `app/docs/RELATO.md:15396`, `bin/rc_sem_colher.py:76–107`, `bin/disjuntor.py:2016–2022`, `bin/codex_pergunta.sh:577–584`

O mesmo intermediário pode ficar no conjunto de candidatos dentro da espera, sem renovar o prazo nem produzir `3` a cada passagem. Reavaliar nas publicações novas e na borda do teto existente cobre a baixa observável sem novo `.rc`. Para o alerta de ociosidade, quando houver início comprovado, limitar a espera ao menor prazo entre o teto atual e a borda dos 600 s. Isso evita cruzar os dez minutos e ainda esperar outro ciclo inteiro. A fonte que sustenta essa garantia ponta a ponta permanece [nao verificado]. `bin/disjuntor.py:2015–2022,2225–2242`, `app/docs/BACKLOG.md:2264`

## 4. REDs descritos

| Caso | Resultado esperado e mutante que deve falhar |
|---|---|
| **Obra ociosa** | Com obra elegível, próxima etapa conhecida e ausência de job e `PAREI` comprovada desde `t0`, ainda espera em 9:59 e aponta obra e passo na borda de 10:00, se confirmado `>= 600 s`. Começar a espera em 9:59 pega o mutante que espera os 300 s inteiros. `app/docs/BACKLOG.md:2264`, `bin/disjuntor.py:2015–2022` |
| **Impedimentos e ordem** | Job exato vivo ou `PAREI` válido da obra impede o alerta. Job ou `PAREI` de outra obra não impede. Obra fora da ordem não dispara e marcador apontando para ordem superada deve ser detectado pelo selo. Mordem os mutantes “qualquer job”, “qualquer `PAREI`” e “primeira linha física”. `bin/hook_stop_fila1.py:246–309,1600–1616`, `app/docs/PROMPTS.md:3233`, `app/docs/RELATO.md:15270` |
| **Intermediário com opus vivo** | Testar o mesmo RC já presente na entrada e publicado por rename durante a espera. Nenhum dos dois acorda. O RELATO continua sem marca e o inventário mantém o candidato quando ele satisfaz seus critérios. Mordem o filtro só na entrada e a marca automática. `bin/disjuntor.py:2016–2022`, `bin/tests/test_rc_sem_colher.sh:86–93`, `app/docs/RELATO.md:15396` |
| **Morte ou entrega** | Com término observável e o mesmo RC ainda elegível, a decisão volta a expô-lo sem depender de publicar outro `.rc`. Testar também entrega gravada mais de 5 s depois e final mais novo. Hoje ambos podem retirar o intermediário da lista mesmo sem marca. Esse caso distingue retirar o filtro de ampliar o inventário. `bin/disjuntor.py:474–490`, `bin/rc_sem_colher.py:61–83`, `app/docs/RELATO.md:15390–15396` |
| **Final na mesma obra** | Um final publicado enquanto há agente ou lease viva na mesma obra acorda na primeira observação. O intermediário ao lado segue sem provocar despertar. Morde o mutante que filtra toda a obra pela vaga ou pelo agente. `bin/codex_pergunta.sh:570–584`, `bin/codex_admissao.py:23–30`, `bin/disjuntor.py:2020–2022` |

## 5. Arquivos, sobreposição e perguntas de lei

- **Núcleo do desenho:** `bin/rc_sem_colher.py`, `bin/disjuntor.py` e o selo existente `bin/tests/test_rc_sem_colher.sh`. Se mudar a forma do comando, a validação, a transcrição em `CLAUDE.md` e seu selo precisam acompanhar. Para o marcador, estender `test_hook_nao_cobra_congelado.sh`, que hoje prova existência e estado do alvo. `bin/disjuntor.py:2020–2035,2225–2242`, `bin/tests/test_rc_sem_colher.sh:75–103`, `CLAUDE.md:337–351`, `bin/tests/test_agente_no_modelo.sh:285–297,365–370`, `bin/tests/test_hook_nao_cobra_congelado.sh:105–151`
- **Colisões documentadas:** CUSTO F1 v8 tem pouso registrado em `824500282`. `RC-SEM-PROXIMA` disputa o mesmo leitor com uma regra distinta de RC **já colhido** e mais de 15 min. Sua c5 foi registrada como parada. `V6-FURO-OUTPUT` declara `disjuntor.py`, e o censo de `PISTA3-NA-ESTEIRA` também aponta a guarda da espera. Diffs em voo e árvore viva atual ficaram [nao verificado]. O aval inicial da fatia cita teto 1 e a cópia registra o corte posterior de dois opus, um por raia sem arquivo comum. A espera pode consumir os fatos de trabalho sem decidir admissão. `app/docs/RELATO.md:15399,14550,14635,14885`, `app/docs/BACKLOG.md:1930,2202,2258,2260,2264`, `CLAUDE.md:401–404`

O `0` do censo anterior está registrado às 12:24. Para fechar o desenho com o item 3 das 15:35, ficam estas perguntas de corte. `app/docs/RELATO.md:15270,15396`

1. **Ordem e passo.** Qual registro existente autoriza obter mecanicamente o ID exato e a próxima etapa executável por raia quando o marcador aponta para um plano que herda outro em prosa? `app/docs/BACKLOG.md:8,1932–1933`, `bin/hook_stop_fila1.py:265–284` [nao verificado]
2. **Relógio e trava.** Qual evento existente inicia ou reinicia os 600 s por obra ao entrar na ordem, terminar o job ou retirar um `PAREI`? O disparo é em `>= 600 s`, conciliando “mais de 10 min” com o RED “em até 10 min”? E a trava considerada é o `PAREI` vigente daquela obra? `app/docs/BACKLOG.md:2264`, `bin/hook_stop_fila1.py:1533–1547,1600–1616` [nao verificado]
3. **Identidade e entrega opus.** Qual evidência existente liga o RC à tarefa construtora exata e cobre sua morte ou entrega? Se a entrega produzir um arquivo posterior ou um RC final, o intermediário deve continuar listado mesmo depois de perder a elegibilidade pela regra atual? `bin/disjuntor.py:474–490,1959–1972`, `bin/rc_sem_colher.py:61–83`, `app/docs/RELATO.md:15390–15396` [nao verificado]

## 28/11 15:51 · sessao 5968d1f54f90 · - · - · origem=Ronald (tmux)

- O marcador `ORDEM-VIVA-TOPO` aponta `ORDEM-VIVA-2811-1450`, uma linha de plano com raias que herda a ordem de instrumentos da 1405. O juiz do hook devolve esse ID e a descrição truncada. O handoff imprime o mesmo ID como próximo passo. A lista de itens andáveis segue a ordem física da tabela. A fonte estruturada de obra executável e próximo passo por raia permanece [nao verificado]. `app/docs/BACKLOG.md:8,1932-1933` `bin/hook_stop_fila1.py:246-309,332-343,368-378` `bin/handoff_sessao.sh:324-339`
- O marcador tem edição manual. O gerador preserva o bloco, `backlog_estado.py` escreve a célula de estado, e Stop, handoff, interrupções e selo perguntam ao mesmo juiz. O selo atual aceita um marcador que aponte à antiga 1405, já substituída. Confirmei esse `ok` com a troca em memória e a função real. `bin/gerar_backlog.py:113-121` `bin/backlog_estado.py:56-67` `bin/hook_stop_fila1.py:1710-1722` `bin/handoff_sessao.sh:60-80` `bin/interrompidas_estado.py:93` `bin/tests/test_hook_nao_cobra_congelado.sh:105-151` `app/docs/BACKLOG.md:1932`
- `PAREI` do item é julgado na primeira linha útil do painel, após a faixa de censo, com prefixo `PAREI:`, `!`, identificação inteira e exclusões para CLEAR, COTA e SONDA. `PAREI` da fila inteira exige que os restantes estejam parados. `PAREI: censo-…` é outro caso e vale com wrapper de leitura/censo comprovado. O disjuntor escreve pela porta `no_topo` e relê com o Stop. O alarme global procura a palavra nas primeiras 40 linhas e mede idade do transcript. Esse alarme tem outra semântica. `bin/hook_stop_fila1.py:462-470,516-538,779-835,1533-1616` `bin/disjuntor.py:311-338` `app/core/esteira_vigia.py:865-892` `bin/alarme_sessao_ociosa.py:119-155`
- Para Opus, o harness já escreve lançamento e notificação de estado no transcript principal. `agentes_sem_entrega` lê os IDs sem fim, e Stop usa o leitor em CLEAR e B1. Existe vínculo de ID a obra para verificador final, mas vínculo canônico de cada `.rc` ao agente construtor, com término confiável mesmo sem notificação, permanece [nao verificado]. `raia_agente.sh` escreve declaração com obra, quem, desde e o que falta para pousar. Seu medidor chama de vivo o agente declarado e ainda não baixado. `bin/disjuntor.py:443-490,612-637,654-676,844-858` `bin/hook_stop_fila1.py:1138-1148,1515-1519` `bin/raia_agente.sh:41-78` `bin/raias_estado.py:13-21,51-70,125-150`
- O relato da cópia registra pouso da CUSTO v8 `824500282` às 15:47 e OBRA-PRONTA-ACORDA em seguida. O teto documentado na cópia é dois Opus construtores, um por raia sem arquivo comum. A fatia deve preservar a admissão. `RC-SEM-PROXIMA` disputa `bin/rc_sem_colher.py`, com outro universo e prazo, e aparece pausada no relato. A matriz real de worktrees em voo permanece [nao verificado]. `app/docs/RELATO.md:15399,14228,14550,14635` `app/docs/BACKLOG.md:1930,1932-1933,2260,2264` `CLAUDE.md:323-325,357-360,403-404`
- O RED de recuperação precisa cobrir o intermediário cujo agente morre e o intermediário seguido de `entrega.md` ou `.rc` final mais novo. O leitor atual aplica “só o mais novo” e a folga de 5 segundos para arquivos posteriores. Uma filtragem apenas na saída pode preservar a ausência de marca e ainda deixar o intermediário fora do contador. `bin/rc_sem_colher.py:61-82` `app/docs/RELATO.md:15390-15393`
- O registro anterior de `lei 0` precede o aval de 15:35. A consulta atual pede duas decisões numeradas se o código e o aval não as resolverem. **1.** Qual campo existente fixa obra, próximo passo e início da ociosidade por raia, e qual borda concilia `>10 min` com `até 10 min`? **2.** Qual fato existente vincula o intermediário ao agente e permite recuperá-lo após morte ou entrega quando outro arquivo já o tornou invisível ao leitor atual? `app/docs/RELATO.md:15270,15396` `app/docs/BACKLOG.md:2264` `bin/rc_sem_colher.py:61-82` `CLAUDE.md:282-287`

## 28/11 15:51 · sessao 3249df36c0a2 · - · - · origem=Ronald (tmux)

- **Codex construtor.** O kernel decide a ocupação pelo `flock` da vaga e do diretório da worktree. `codex_admissao.py` segura os descritores, passa ao executor e mantém a lease até o wrapper encerrar. `codex_pergunta.sh` escreve a projeção com obra, vaga, worktree e ID de chamada. A projeção pode sobreviver à morte, ou pertencer ao dono anterior durante a admissão seguinte. A trilha `abriu/fechou`, lida pelo Estado, mede histórico. O `.rc` produzido pelo wrapper tem `chamada=` e é explicitamente final, publicado antes de soltar a lease. Uma regra que suprimisse todo `.rc` com vaga presa ocultaria esse final. `bin/codex_admissao.py:2-7,188-218,221-271,296-308`; `bin/codex_pergunta.sh:295-314,488-510,552-559,570-587`; `bin/codex_vagas_estado.py:4-12`; `bin/gerar_estado.py:279-285`.
- **Opus.** O harness escreve os eventos de lançamento e de fim do Agent no transcript principal. `agentes_sem_entrega()` identifica agentes de fundo sem notificação de fim, para o `/clear` e o B1. O censo já identifica obra pelo prompt ou worktree, e o B3 mapeia ID para obra via primeiro prompt e handback do verificador final. O leitor de `.rc` não recebe `transcript_path`. Vínculo universal entre RC intermediário e Agent, inclusive após morte sem notificação, [nao verificado]. `bin/disjuntor.py:443-447,474-490,521-535,612-637,654-676,844-857,1959-1972`; `bin/hook_stop_fila1.py:1138-1148,1515-1519,1645-1648`; `bin/rc_sem_colher.py:86-104`.
- **`ESPERANDO`.** A sessão declara o produtor no topo do RELATO. O wrapper construtor oferece a frase no stderr. O hook aceita uma palavra de produtor, exige todas as provas declaradas e verifica identidade/executável e PID vivo, ou avanço de mtime desde o Stop anterior. A prova por arquivo grava memória. A frase `ESPERANDO: agente <id>` sugerida pelo próprio hook tem duas palavras e falha nesse parser. A prova específica de `PAREI: censo-...` usa UID, wrapper da raiz e obra exata, e cobre leitura/censo. `CLAUDE.md:275-279`; `bin/codex_pergunta.sh:741-746`; `bin/hook_stop_fila1.py:631-680,775-887,893-902,1372-1373`.
- **VM.** `trava_teste.sh` é a porta canônica do `flock` global `/tmp/juliani_db_test.lock` e escreve `.quem` com chamador/PID na tomada e `livre` em `EXIT`. `suite.sh`, régua e pre-push usam a trava. `--quem` lê o texto e o handoff sonda o lock. O recurso ocupado não identifica a obra, e uma suite aguardando a vez ainda não segura o recurso. `bin/trava_teste.sh:21-42`; `bin/suite.sh:560-570`; `bin/regua.sh:165`; `bin/pre-push.sh:142`; `bin/handoff_sessao.sh:261-279`; `CLAUDE.md:135-137`.
- **Pistas.** O lançador remoto produz estado e recibo. Em `suite.sh`, `ssh pista estado` distingue `rodando`, `na fila` e `fim`; o aceite publica job/sha, e o `espera` traz o recibo final validado. A pista3 recebe `pede` direto no despacho atual registrado. O leitor `pista_certifica.sh` recebe arquivo de recibo e log e pode servir aos dois hosts. Ausência de recibo não prova job vivo e índice canônico obra↔host/job [nao verificado]. `bin/suite.sh:379-391,441-479`; `bin/pista_certifica.sh:9-17,22-30`; `app/docs/BACKLOG.md:1931-1933,2202`; `app/docs/RELATO.md:14875-14881,15358`.
- **Relógio e retorno à colheita.** A idade do alarme é do transcript da sessão, e a pasta recente do `rc_sem_colher` é janela de varredura. O relógio por obra permanece [nao verificado]. A regra atual também só mostra o `.rc` mais novo e o descarta se outro arquivo da obra for mais de 5 s posterior. Entrega `.md` posterior pode, portanto, tirar um intermediário sem marca da saída. Um RED para morte sem outro arquivo é diferente do RED de entrega. `bin/alarme_sessao_ociosa.py:48-63,148-150`; `bin/rc_sem_colher.py:50-83`; `app/docs/RELATO.md:15387-15398`.
- **Convivência.** O RELATO registra pouso `824500282`, fechamento da CUSTO F1 e OBRA-PRONTA seguinte na raia de instrumento. `RC-SEM-PROXIMA` toca o mesmo juiz e está registrada como pausada com cópia preservada. A triagem dessa obra registrou que `~/vercodex.py` contava todo stdout como SEM COLHER, e o patch proposto não foi instalado. A opção de espera deve preservar a interface default de colheita. `app/docs/RELATO.md:14467,14471,14493,14547-14550,14635,15399`; `app/docs/BACKLOG.md:2260`.

## 28/11 15:50 · sessao 3bc4953f162f · - · - · origem=Ronald (tmux)

- `RC SEM COLHER` lista o `.rc` mais recente de cada pasta de obra elegível, com atividade em até 24 h, idade estritamente maior que `--min-idade`, nenhum outro arquivo mais de 5 s posterior e nenhuma marca `colhido|superado` que case por obra, caminho relativo e hora local do mtime. O leitor retorna 3 para lista, 0 para vazio e falha com status diferente de zero se a leitura levanta erro. `bin/rc_sem_colher.py:21-36,39-83,86-111`
- A espera cria o marco antes da consulta. `rc 3` pula o laço e o comando termina com sucesso. `rc 0` inicia o `find -cnewer` a cada 5 s, limitado a 300 s. A lista final também vem do `find` cru. Filtrar só a consulta inicial deixaria o intermediário novo acordar a espera pelo laço. `bin/disjuntor.py:2015-2022`
- O `vercodex` usa `--min-idade 900` segundo o contrato. O binário está fora da cópia [nao verificado]. O `logs/espera_unica.sh` é citado no RELATO e sua forma ativa é [nao verificado]. O Stop registrado decide por PAREI, ESPERANDO e aviso de fila, sem chamar o leitor atual. `bin/rc_sem_colher.py:2-4,76`, `bin/tests/test_rc_sem_colher.sh:65`, `app/docs/RELATO.md:13886,13927-13931`, `.claude/settings.json:3-13`, `bin/hook_stop_fila1.py:1693-1748`
- Desenho proposto mantém pendências no modo atual e usa a mesma decisão de acionabilidade no começo, dentro do laço e na saída. Só adia o `.rc` comprovadamente intermediário de um construtor ainda em curso. A condição deve cair no fim/morte do agente mesmo que o `.rc` seja anterior ao marco. A publicação final precisa prevalecer mesmo com outra atividade da mesma obra, ou com lease ainda presa depois de publicar o `.rc` final. `bin/disjuntor.py:2015-2022,474-490`, `bin/codex_pergunta.sh:566-584`, `bin/codex_admissao.py:23-30`
- O harness escreve lançamento e término, e `_obra_de` e `_obra_do_caminho` já resolvem a identidade do pedido. O `.rc` genérico tem leitura de status e sua atribuição ao agente ou natureza intermediária não está provada. O painel de raias lê declaração manual ativa, cujo significado é “declarado e não baixado”. `bin/disjuntor.py:474-490,612-637,1835-1858,2322-2344`, `bin/rc_sem_colher.py:39-43`, `bin/raia_agente.sh:40-60,70-81`, `bin/raias_estado.py:13-21`
- O marcador atual aponta o adendo `ORDEM-VIVA-2811-1450`, que herda a ordem anterior. O hook devolve seu ID e até 110 caracteres da descrição da linha, enquanto `_itens_andaveis` enumera em ordem física. Os dados não provam uma fonte estruturada de obra e próximo passo de cada raia nem um instante canônico de início do intervalo contínuo sem job e sem PAREI [nao verificado]. `app/docs/BACKLOG.md:8,1932-1933`, `bin/hook_stop_fila1.py:241-309,1550-1616`
- REDs descritos: obra elegível ociosa nos limites 9/10/11 min; PAREI do próprio item e job correlacionado impedem só o alarme de ociosidade; fora da ordem fica fora; marcador antigo ainda aberto deve reprovar o novo selo; intermediário já presente e publicado durante a espera ficam sem marca e sem despertar; morte/entrega torna o mesmo arquivo acionável se os outros critérios permanecem; `.rc` final por rename desperta com intermediário da mesma obra no mesmo lote. A regra existente só mostra o `.rc` mais novo e deixa de listar quando existe um arquivo posterior mais de 5 s, portanto preservar intermediários mesmo diante desses fatos seria mudança adicional [nao verificado]. `app/docs/BACKLOG.md:2264`, `app/docs/RELATO.md:15270,15396`, `bin/rc_sem_colher.py:61-83`, `bin/tests/test_rc_sem_colher.sh:75-103`, `bin/tests/test_hook_nao_cobra_congelado.sh:105-151`
- Mudança de forma cruza a constante, o validador, a cópia em `CLAUDE.md` e seus selos. O RELATO registra o pouso próprio `824500282` às 15:47 e dá OBRA-PRONTA-ACORDA como próxima da raia instrumento. O teto não precisa ser alterado pela obra. O anexo fala em 1 e o texto da cópia traz corte posterior para 2 por raia sem arquivo em comum. `bin/disjuntor.py:2015-2035,2225-2242`, `CLAUDE.md:337-351,403-404`, `bin/tests/test_agente_no_modelo.sh:291-297,370`, `app/docs/RELATO.md:15399`, `app/docs/BACKLOG.md:2264`

## 28/11 15:33 · sessao 6319acbc4d36 · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · censo · origem=Code

**1. Dinheiro — (c)**. O pacote de impacto da cura c5+c6 estava fora do escopo da pergunta c6. `verificador.md:3`, `c6_qr.txt:1,22–24`.  
**2. Quem mais lê — (a)**. A pergunta pediu o censo de leitores e seus significados. A resposta deixou de fora o leitor em `regras.py:443`. `c6_qr.txt:22–24,32–38`, `app/ponto/calculador/regras.py:433–448`.  
**3. Motor fora do escopo — (e)**. Faltou pedir a comparação com `S=0` e `N>T`. `c6_qr.txt:5–8,15–24`, `verificador.md:5`.  
**4. Silêncio sem fila — (c)**. O tratamento dos `expectedFailure` e sua entrada na fila ficaram fora da entrega c6. `c6_qr.txt:1,17–18,24,28`, `verificador.md:6`.  
**Alcance**. As classes valem para a pergunta e a resposta c6 fornecidas. A atribuição nas demais voltas e eventuais descartes na triagem desta reprovação ficam [nao verificado]. `c6_qr.txt:1–45`.

As referências aos anexos contam a partir da primeira linha de cada trecho colado.

1. **Dinheiro.** A pergunta abre com «so codigo» e pede «diff aplicado na wt». A resposta relata «`git diff --check` limpo». Esse é o diff de código. O parecer cobra o DIFF de frota da comp 11 por rubrica na árvore da cura, reversão nova e hash da exportada, com linha própria para 24x48. O RELATO registra um despacho c4c sobre «dinheiro», mas o resultado dessa revisão e sua triagem ficam [nao verificado]. Na comp 10, a cópia confirma a ausência de linha na `GUARDA`. A condição de exportada vem do parecer, e a situação em produção fica [nao verificado]. `c6_qr.txt:1,22–27`, `verificador.md:3`, `app/docs/PROMPTS.md:3248`, `app/docs/RELATO.md:345`, `app/ponto/services/fechamento.py:37–51,604–629`, `app/docs/LEIS.md:155–156`.

2. **Quem mais lê.** A pergunta pede «cada leitor do campo» e «se todos supoem o mesmo significado». A resposta diz que «a porta devolve minutos de dobra e do subconjunto noturno» e cita `regras.do_dia`. Ficou de fora `particionar_ft`, que lê `minutos_extra_100_feriado` e prepara `FolgaEmFeriado.minutos_noturnos`. Na cópia, quando `T>0` e a HE100 de feriado difere de `T`, o `elif` recalcula o split pelas pontas efetivas, se o ramo anterior não tiver sido tomado. Assim, baixar a HE100 abaixo de `T` pode mudar a origem do split entregue à projeção e ao mensal. A escolha entre pontas efetivas e cruas já constava como questão aberta. `c6_qr.txt:22–24,32–38`, `app/ponto/calculador/regras.py:380–383,433–448`, `app/ponto/calculador/alimentacao.py:365–377`, `app/ponto/services/fechamento.py:995–1012`, `app/docs/RELATO.md:5386`.

3. **Motor fora do escopo.** A pergunta manda «leia a docstring» e proíbe tocar o motor. A resposta afirma «Único arquivo alterado» e descreve plantões que passam de 26 h para 25 h. A comparação da noturna quando `S=0` ficou sem pedido explícito. Pelo clamp citado no parecer, `N>T` devolve `T` mesmo com `S=0`. A cópia confirma o clamp em `regras.py:448`. Nas linhas citadas para o motor, a cópia contém a validação de `regua_excedente`. O clamp do motor na árvore julgada fica [nao verificado] diretamente na cópia. `c6_qr.txt:5–8,15–24,27,43–45`, `verificador.md:5`, `app/ponto/calculador/regras.py:448`, `app/ponto/motor_calculo_v2.py:765–770`.

4. **Silêncio sem fila.** A pergunta diz «teste e do opus» e pede «qual teste de hoje, alem dos 3, pode mudar de valor». A resposta aponta `test_RED_par_26h_split_nao_supera_he100` e remete os RED ao Opus. O parecer registra FN2/FD6 como `expectedFailure` sem item de fila nem prazo. Os dois casos já aparecem como falhas na c2. A cópia local termina na linha 6051, então as marcações nas linhas 6207 e 6236 da árvore julgada ficam [nao verificado] diretamente na cópia. `c6_qr.txt:1,17–18,24,28,39`, `verificador.md:6`, `app/docs/RELATO.md:408`, `app/ponto/tests/test_o280_bateria_da_lei.py:6051`.

**Pergunta que faltou no (e)** — “Com `S=0` e `N>T` num par de mais de 17 h, qual era a HE100 noturna antes da cura e qual é depois, no motor e na promoção?” `verificador.md:5`, `c6_qr.txt:5–8,15–24`.

## 28/11 15:32 · sessao 9a466d69eea1 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

**Bloqueia.** O encerramento usa a mesma porta e preserva as irmãs vivas fora da seleção, mas a tela pode anunciar que encerrou todas as perguntas marcadas. `app/chamados/models.py:2186`, `app/chamados/models.py:2250`, `app/chamados/views_disputa_admin.py:27`  
**Bloqueia.** O reenvio dito idêntico ignora os IDs escolhidos, que passaram a fazer parte da entrada. `app/chamados/models.py:2127`, `app/chamados/models.py:2141`  
**Bloqueia.** O novo julgamento C7 após os carimbos continua sem receber o instante da borda. `app/chamados/models.py:2273`, `app/docs/PLANO-PADROES.md:97`  
**Prova parcial.** A cópia tem 19 testes na classe nova. Os selos AST conferidos passaram, e o Q4b falhou ao retirar o `pop` em memória. Suíte Django e demais mutantes [nao verificado]. `app/chamados/tests/test_c7_tela_admin_encerra.py:131`, `app/chamados/tests/test_c7_tela_admin_encerra.py:452`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:417`  
**Folha 11.** O parcial pode mudar a ação exibida na folha e adiar a retomada de regularizações confirmadas. Efeito em rubricas, valores ou TXT da comp. 11 [nao verificado]. `app/chamados/services/tarefa_do_dia.py:182`, `app/folha/fora_da_folha.py:225`, `app/chamados/signals.py:122`

1. **Bloqueia — sucesso parcial enganoso.** O formulário permite marcar qualquer pergunta listada. Com uma viva e uma já não viva, desde que a segunda esteja livre da guarda de resposta sem veredito, a porta carimba só a viva. Se a disputa continua aberta, a tela afirma que *as perguntas escolhidas* foram encerradas. Se a disputa fecha, a tela comunica o fechamento, mas também omite o resultado da segunda seleção. A devolutiva precisa dizer quais IDs foram carimbados e quais ficaram sem ação, a partir do resultado da porta. O caminho distinto, de uma escolhida com resposta sem veredito, recusa o pedido inteiro antes dos carimbos. `app/templates/chamados/disputa_admin.html:19`, `app/chamados/models.py:2173`, `app/chamados/models.py:2246`, `app/chamados/models.py:2264`, `app/chamados/views_disputa_admin.py:23`, `app/chamados/views_disputa_admin.py:76`

2. **Bloqueia — reenvio com alvo diferente.** `_ja_fechada` compara autor, resolução e porta. Com a disputa fechada, as seleções `[11]`, `[12]` e `[11, 12]`, todas da disputa e com o mesmo autor e motivo, devolveram `False/reenvio_identico` na sonda em memória. Exemplo do erro: o admin encerra A com motivo X, depois B com motivo Y, fechando a disputa. Um POST de A com Y recebe a mensagem de reenvio idêntico. O teste atual repete o mesmo alvo. `app/chamados/models.py:2127`, `app/chamados/models.py:2141`, `app/chamados/views_disputa_admin.py:16`, `app/chamados/tests/test_c7_tela_admin_encerra.py:338`

3. **Bloqueia — relógio do novo julgamento.** A seleção consulta `_pv(q)` sem `agora`. A nova releitura de C7 usa `fio_vivo`, que também chama C6 sem instante, e a janela pode consultar `timezone.localdate()` em cada passagem. O carimbo de cada pergunta lê `now()` na porta e o fechamento da disputa tem outro `now()`. `SILENCIO` recebe o próprio instante do carimbo, corretamente. A lacuna é o horizonte do julgamento, que pode mudar entre a seleção e o C7 final na virada do dia. A conversão de exibição para São Paulo é independente e está presente. `app/docs/PLANO-PADROES.md:97`, `app/chamados/models.py:2186`, `app/chamados/models.py:2255`, `app/chamados/models.py:2273`, `app/chamados/models.py:3466`, `app/chamados/juizes.py:633`, `app/chamados/juizes.py:1609`, `app/config/settings/base.py:94`

4. **Fila — escritor, juiz e trava.** O diff realiza a opção do aval na escrita direta. O POST passa os IDs a `admin_encerra`, que delega a `fechar`. Os carimbos passam por `fechar_por_admin` e `_escrever_carimbo`, e o fechamento final pergunta ao `pode_fechar` registrado. A tela lê o resultado e `fechada_em`. A composição das guardas do modo inteiro já existia no trecho de base do diff. A ordem de escrita é Colaborador → Disputa → Chamado → Pergunta. Há leituras **antes** da trava, inclusive de pertencimento, do estado da instância e das guardas, com possibilidade de recusa antecipada. Para autorizar a escrita, a porta trava, relê a disputa e reavalia as perguntas. No fechamento final, o S144 existente ainda pode carimbar uma irmã sem carimbo cujo fato já esteja aprovado, pela via `juiz_aprovou`. `aval.txt:1`, `app/chamados/views_disputa_admin.py:64`, `app/chamados/models.py:2127`, `app/chamados/models.py:2201`, `app/chamados/models.py:2211`, `app/chamados/models.py:2231`, `app/chamados/models.py:2273`, `app/chamados/models.py:2287`, `app/chamados/models.py:3057`, `app/chamados/models.py:3508`, `app/core/juizes.py:299`, `app/chamados/signals.py:149`, `app/chamados/services/materializacao.py:2342`

5. **Fila — censo de leitores, escritores e chamadores.**

   - **`perguntas=` e prefetch.** O formulário produz os IDs e o POST os lê com `getlist`. `admin_encerra` encaminha e `fechar` valida e consome a seleção. `None` conserva o modo inteiro. O prefetch da tela pertence à consulta de renderização, enquanto o POST busca a disputa separadamente. O `pop` em `fechar` invalida a foto recebida de chamadores que prefetcharam perguntas, como o comando dos becos. As guardas e `pode_fechar()` sem lista passam a ler pelo gerente relacionado. `app/templates/chamados/disputa_admin.html:21`, `app/chamados/views_disputa_admin.py:38`, `app/chamados/views_disputa_admin.py:64`, `app/chamados/views_disputa_admin.py:72`, `app/chamados/models.py:2064`, `app/chamados/models.py:2124`, `app/chamados/models.py:2172`, `app/chamados/models.py:2297`, `app/chamados/management/commands/fechar_becos_disputa.py:33`, `app/chamados/services/becos.py:59`
   - **`recusa_do_fechamento` e `RecusaDaPorta`.** `fechar` zera e escreve a causa em memória. A view é a leitora de produção do atributo e traduz quatro causas. A quinta, `RECUSA_COMPETENCIA`, pertence à porta de competência e seu chamador conta pelo `bool`. `fechar` e `admin_encerra` levantam `RecusaDaPorta`, subclasse de `ValueError`. A nova view captura só esse tipo. Nos vizinhos, o comando de fatos continua capturando `ValueError`, e o reconciliador que serializa `type(exc).__name__` passa a registrar `RecusaDaPorta`. A mensagem de disputa já fechada usa `localtime` com precisão de minuto. `app/chamados/models.py:1884`, `app/chamados/models.py:1978`, `app/chamados/models.py:2120`, `app/chamados/models.py:2141`, `app/chamados/models.py:2233`, `app/chamados/models.py:2269`, `app/chamados/models.py:2294`, `app/chamados/views_disputa_admin.py:16`, `app/chamados/views_disputa_admin.py:73`, `app/chamados/services/competencia_trancada.py:232`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:93`, `app/chamados/reconciliador.py:1316`
   - **Demais chamadas diretas fora do diff.** Nenhuma passa `perguntas=`. Os usos estão em `app/chamados/reconciliador.py:415`, `app/chamados/reconciliador.py:719`, `app/chamados/reconciliador.py:1314`, `app/chamados/services/disputa_emissao.py:1298`, `app/chamados/services/disputa_emissao.py:2224`, `app/chamados/services/materializacao.py:1159`, `app/chamados/services/materializacao.py:2160`, `app/api/foto_recebida.py:126`, `app/ponto/services/entrada_sincronizada.py:60`, `app/colaboradores/services/desligamento.py:167`, `app/chamados/models.py:2422`, além de becos, competência e comando de fatos acima. A compatibilidade da exceção vale pelo tipo-base. A correção de todos os resultados já tinha ressalvas. Há chamadores que anunciam ou contam fechamento ignorando `False`, inclusive na materialização, no S128, no upload de foto, na remoção de motivo e no comando de fatos. `app/chamados/models.py:2223`, `app/chamados/services/materializacao.py:2160`, `app/chamados/services/disputa_emissao.py:2224`, `app/api/foto_recebida.py:126`, `app/chamados/models.py:2422`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89`

6. **Fila — semântica, exceções e alcance dos testes.** `True` passa a significar que houve carimbo **ou** fechamento da disputa. A view distingue pelo `fechada_em`, mas esse par perde os IDs do resultado, como no achado 1. `admin_decidiu` já servia ao silêncio do fechamento inteiro e ao veredito da célula. O rótulo da via ainda descreve só o segundo, enquanto a sequência grava `SILENCIO` e o leitor de mérito também exige resposta. A captura HTTP é estreita. Os `except Exception` já existentes dos receivers e a auditoria best-effort continuam no caminho. O teste de erro interno prova a propagação na primeira tentativa de carimbo, sem exercitar falha depois de uma primeira escrita. O Q4b morde a retirada do `pop`. Os testes de irmã viva, resposta sem veredito e recusa de todos os carimbos têm asserções sobre estado e trilha, mas não cobrem a seleção mista nem o reenvio com alvo diferente. `app/chamados/models.py:2255`, `app/chamados/models.py:2273`, `app/chamados/models.py:2923`, `app/chamados/services/fio.py:1399`, `app/chamados/views_disputa_admin.py:73`, `app/chamados/signals.py:143`, `app/chamados/signals.py:166`, `app/core/observ.py:94`, `app/chamados/tests/test_c7_tela_admin_encerra.py:143`, `app/chamados/tests/test_c7_tela_admin_encerra.py:225`, `app/chamados/tests/test_c7_tela_admin_encerra.py:251`, `app/chamados/tests/test_c7_tela_admin_encerra.py:338`, `app/chamados/tests/test_c7_tela_admin_encerra.py:423`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:417`

7. **Fila — efeito possível na folha.** O carimbo parcial altera o fio. `SILENCIO` retira a ação daquela pergunta, e a tela da folha lê a porta publicada. A retenção do TXT consulta a célula. O efeito financeiro indireto está no fechamento total: o `on_commit` retoma regularizações confirmadas, que podem criar ou alterar batidas quando já não há disputa aberta. O parcial mantém essa guarda. O aval cita 420 irmãs vivas em sete disputas e descreve o feriado da comp. 11 em outro item. Delta de pessoas, rubricas, minutos, valores ou TXT atribuível ao C7 na comp. 11 [nao verificado]. `aval.txt:1`, `app/chamados/services/tarefa_do_dia.py:182`, `app/folha/fora_da_folha.py:225`, `app/folha/export.py:999`, `app/folha/export.py:1342`, `app/chamados/signals.py:122`, `app/chamados/services/regularizacao_ext.py:57`, `app/chamados/services/regularizacao_ext.py:77`, `app/chamados/services/regularizacao_ext.py:122`

## 28/11 15:31 · sessao 2336b65785f5 · FERIADO-L097-MOTOR · leitura · origem=Code

- A c3 libera o feriado em folga com escala certa quando o dia do turno coincide com o dia julgado e o ciclo está fora de `CICLOS_FERIADO_SIMPLES`. [motor_calculo_v2.py:1579](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1579)
- A c4 pode consultar o `nao` do mesmo dia no mapa já carregado por `DecisaoHE.objects.vigentes()`, sem consulta adicional. [motor_calculo_v2.py:1530](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1530) [motor_calculo_v2.py:1569](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1569)
- A Gestão de HE já mostra o motivo genérico do bloqueio e a ciência da recusa quando o dia consta no retrato lavrado. [views.py:948](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/views.py:948) [gestao_he.html:309](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/templates/ponto/gestao_he.html:309)
- Para pagar após a recusa, o admin pode usar **Autorizar** no dia. A porta troca o estado para `autorizado` e encaminha o recálculo. [gestao_he.html:259](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/templates/ponto/gestao_he.html:259) [he.py:195](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:195) [he.py:229](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:229)
- O aval fornecido registra **17 dias recusados, 118,85 h** — 13 na emp2 comp. 11 e 4 na emp3 — e **26 dias g1 sem recusa**. Origem das recusas, presença na tela e totais em produção [nao verificado].

## 1. Guarda da c3

`MotorBase._dia_sem_previsto_fora_da_janela` recebe o período já calculado. Para chegar à exceção da c3, o par precisa ter entrada e minutos trabalhados, ser folga ou feriado, ter janela de HE vigente e ter previsto igual a zero. Uma decisão `autorizado` já faz a função retornar antes. [motor_calculo_v2.py:1554](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1554) [motor_calculo_v2.py:1503](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1503)

O `return` da c3 está em `:1601`, dentro do ramo de `_por_folga`, com colaborador conhecido e `escala_certa_no_dia` verdadeira. O predicado final exige `_dia_do_turno_do_par(entrada)[0] == dia`, `eh_feriado(dia)` e ciclo fora de `CICLOS_FERIADO_SIMPLES`, cujo único membro é `12x36`. A folga com escala incerta tem um retorno anterior. O ponto da c4 é esse `return` da c3. Com `nao` vigente para `dia`, o par cai no bloqueio existente, que transfere os minutos para fora da janela, zera as rubricas do período, colapsa o par efetivo e publica a pendência. [motor_calculo_v2.py:1579](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1579) [motor_calculo_v2.py:1599](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1599) [motor_calculo_v2.py:3757](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:3757)

## 2. Mapa e data da decisão

A chave persistida é `(colaborador, data)`. Na instância do motor, o mapa de um colaborador é `{date: estado}`. `_carregar_decisoes_he()` faz a leitura sob demanda e a guarda do bloqueio total já o chama antes da exceção. Os estados graváveis são `autorizado` e `nao`. Ausência de chave significa ausência de decisão vigente. [models.py:1287](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/models.py:1287) [models.py:1354](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/models.py:1354) [motor_calculo_v2.py:1511](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1511)

A guarda recebe `data_jornada`. O laço parte do dia atribuído pelo juiz, usa a data civil da entrada como fallback e pode herdar a jornada anterior por um vão de até seis horas. A c3 só libera quando esse `dia` coincide com `_dia_do_turno_do_par(entrada)[0]`. Assim, para um turno de D com segundo par civil em D+1 que o juiz atribui a D, a recusa relevante é a de D. O outro leitor direto do mapa é `_janela_do_dia`, que usa o dia do turno e entrega o booleano `autorizado` aos clipadores de entrada e saída. [motor_calculo_v2.py:963](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:963) [motor_calculo_v2.py:2530](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:2530) [motor_calculo_v2.py:2591](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:2591) [motor_calculo_v2.py:1663](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1663) [motor_calculo_v2.py:1781](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1781) [motor_calculo_v2.py:1825](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1825) [motor_calculo_v2.py:1869](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1869)

## 3. Juiz de vigência

`DecisaoHEQuerySet.vigentes()` é o juiz único e aplica `revogada_em__isnull=True`. O manager expõe o queryset. O motor usa `objects.vigentes()` diretamente e a porta `_vigente()` consulta esse mesmo queryset pelo PK da linha travada. A revogação automática exige recusa de origem `sistema` e passagem do limite. Para a recusa humana, a operação disponível é a troca de estado pela porta `decidir_he`. [models.py:1251](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/models.py:1251) [models.py:1348](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/models.py:1348) [motor_calculo_v2.py:1530](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1530) [he.py:130](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:130) [he.py:195](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:195) [he.py:497](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:497)

O C6 registrado em `core/juizes.py` aponta para `chamados/juizes.py::pergunta_viva`. Ali, a decisão explícita do admin sobre o mesmo dia prevalece sobre a resposta do colaborador. É o precedente citado no aval. Para HE, a autoridade executável é `DecisaoHE.objects.vigentes()`. `JUIZES.md` descreve o papel do registro e situa C6 no fluxo de perguntas. [core/juizes.py:298](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/core/juizes.py:298) [chamados/juizes.py:1516](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/chamados/juizes.py:1516) [JUIZES.md:7](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/docs/JUIZES.md:7) [JUIZES.md:97](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/docs/JUIZES.md:97)

## 4. Lista do admin e motivo

A rota **Gestão de HE** lê o retrato da competência e sobrepõe o estado vigente por colaborador e dia. Na c3, o `return` do feriado pula a publicação do bloqueio total. Na c4, ao cair nesse bloco, o motor publica `dia/minutos/hora`, o espelho converte em `sentido='dia'` e o lavrador inclui a ocorrência no retrato. Com o retrato atualizado e filtros compatíveis, a tela existente já mostra o dia como recusado. O dia fica fora da contagem **sem decisão**. [urls.py:17](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/urls.py:17) [motor_calculo_v2.py:1599](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1599) [motor_calculo_v2.py:1615](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1615) [espelho.py:757](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/services/espelho.py:757) [he_pendente_lavrado.py:138](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/services/he_pendente_lavrado.py:138) [gestao_he.py:302](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/services/gestao_he.py:302) [gestao_he.py:357](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/services/gestao_he.py:357)

O texto de `:1616` vai para `periodo.alertas`. Na Gestão de HE, a tabela de apoio mostra **“dia sem jornada prevista”** e **“ciência dada”**, e o calendário mostra **“com ciência: segue bloqueado”**. Isso cobre o motivo genérico. Para exibir explicitamente **“recusa vigente”** como causa, cabe ajustar o rótulo da tela. Para exibir a justificativa digitada, seria preciso trazer `DecisaoHE.motivo` ao leitor, que hoje busca apenas colaborador, data e estado. O motivo da recusa pode estar vazio. [motor_calculo_v2.py:1615](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1615) [gestao_he.html:262](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/templates/ponto/gestao_he.html:262) [gestao_he.html:309](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/templates/ponto/gestao_he.html:309) [gestao_he.py:92](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/services/gestao_he.py:92) [he.py:124](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:124)

## 5. Casos RED propostos no papel

- **Dia vizinho.** Cadastre D como feriado que vira folga certa em 6x1, com janela vigente. Batidas em D das 07h às 11h. Recusa vigente apenas no dia vizinho → D paga 4 h de HE100-feriado. Mova a recusa para D → zero pago e 240 min bloqueados em D. [test_feriado_um_juiz_porta.py:586](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:586) [motor_calculo_v2.py:1569](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1569)
- **D+1 civil.** Cadastre D como feriado em folga certa, com turno partido 21h–07h. Bata 21h em D, 00h01, 03h01 e 07h01 em D+1. Com os dois pares atribuídos pelo juiz a D, recusa só em D+1 → 7 h de HE100-feriado e nenhuma pendência em D. Recusa em D → os dois pares ficam bloqueados em D. [test_feriado_um_juiz_porta.py:672](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:672) [motor_calculo_v2.py:1599](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1599)
- **Recusa desfeita e “sim” vigente.** No 6x1 de D, com batidas 07h–11h, parta de `nao` vigente e 240 min bloqueados. O admin usa **Autorizar** no dia com motivo. A mesma linha passa a `autorizado` vigente e o recálculo conta 4 h. Para testar a outra transição, use uma recusa de sistema que perdeu vigência pela porta própria. No cálculo seguinte, a linha fica fora do mapa e a c3 volta a liberar D. O valor literal `sim` é inválido na porta. [he.py:75](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:75) [he.py:175](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:175) [he.py:229](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:229) [he.py:497](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:497) [motor_calculo_v2.py:1530](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1530) [motor_calculo_v2.py:1570](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1570)
- **Recusa com foto menor.** No mesmo cadastro, a recusa humana em D guarda 30 min quando as batidas eram 07h–07h30. Corrija a saída para 11h e mantenha a recusa vigente → zero pago, 240 min bloqueados na lista e 30 min na foto da decisão. A decisão tem escopo de dia e o bloqueio usa os minutos calculados do período. [models.py:1278](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/models.py:1278) [he.py:497](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/portas/he.py:497) [motor_calculo_v2.py:1602](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/motor_calculo_v2.py:1602)

## 6. Selos existentes e impacto

Os métodos `*l097*` estão em `test_feriado_um_juiz_porta.py`. Eles fixam 4 h de folga trabalhada ou de HE100-feriado conforme o cadastro, o mesmo total com escala certa ou incerta e os controles de folga comum, 12x36 e feriado com previsto zero em dia de trabalho. Os selos da virada fixam o dia do turno, e os de publicação conferem motor, espelho e segmento do oráculo. A c4 acrescenta a variante com `nao` vigente via queryset real, com zero pago e classificação de recusado após a lavratura do retrato. O selo de `nao` na janela com marcos continua aplicável àquele caminho. [test_feriado_um_juiz_porta.py:549](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:549) [test_feriado_um_juiz_porta.py:579](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:579) [test_feriado_um_juiz_porta.py:607](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:607) [test_feriado_um_juiz_porta.py:651](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:651) [test_feriado_um_juiz_porta.py:942](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_feriado_um_juiz_porta.py:942) [test_janela_he_saida.py:262](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/ponto/tests/test_janela_he_saida.py:262)

A **catraca de linhas** compara os números exatos do censo AST com `LINHAS_REGISTRADAS`. A cópia bateu com o registro. Simulei em memória uma linha adicional na guarda. O censo conservou as mesmas ocorrências e deslocou em `+1` os endereços registrados depois da guarda, incluindo a herança por vão de `2538` para `2539`. Se a edição deslocar essas linhas, o registro acompanha no mesmo commit. [test_medida_turno_do_par.py:306](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/core/tests/test_medida_turno_do_par.py:306) [test_medida_turno_do_par.py:352](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/core/tests/test_medida_turno_do_par.py:352) [test_medida_turno_do_par.py:565](/home/ronald/codex_ws/fe8f70a428f22f5c56a4adff2a2cf758a74d2cd0/app/core/tests/test_medida_turno_do_par.py:565)

A leitura e a simulação foram feitas sem gravar arquivos. Validação do hash pelo Git e execução da suíte Django [nao verificado]. [nao verificado]

## 28/11 15:21 · sessao 3bd917403db0 · E4C-F5-INSTANTE · construtor · origem=Code

1. `CargaDaTarefa.tarefa::ler` publica `chamados_do_colab` consultando a escada uma vez por PK e seguindo a ordem do mapa do dia. Com a tabela vigente, isso preserva o conjunto e a ordem do filtro anterior. `app/chamados/services/tarefa_do_dia.py:697`, `app/chamados/services/tarefa_do_dia.py:759`, `app/chamados/juizes.py:1787`
2. `fora_da_folha::_destinos_da_retencao` lê a chave da carga, inclusive quando a porta é `None`. A chave integra o retorno da carga, e os contratos de chaves de `porta_da_tarefa` e `_portas_da_tarefa` seguem iguais. `app/folha/fora_da_folha.py:125`, `app/chamados/services/tarefa_do_dia.py:817`, `app/chamados/services/tarefa_do_dia.py:821`, `app/chamados/tests/test_e3_portas_tarefa.py:257`, `app/chamados/tests/test_e3_c8b_sem_banco.py:95`
3. **Censo do código de aplicação.** Só `_destinos_da_retencao` usa a chave. Os demais leitores preservam seu resultado: `_porta`, `o_que_segura` e a pauta indireta (`app/folha/fora_da_folha.py:73`, `app/folha/fora_da_folha.py:309`, `app/ponto/services/pautas_dos_discordantes.py:87`), `censo` e `censo_alcance` (`app/chamados/services/vigia_fio.py:391`, `app/chamados/services/vigia_fio.py:634`), `medir` (`app/chamados/services/furo_sem_canal.py:97`), `beco_em_lote` (`app/escala/services/cadastro_realidade.py:557`) e o backfill (`app/chamados/management/commands/backfill_fio_morto_e4b.py:90`). A fachada `tarefa_do_dia` repassa a chave, e `diff_e3_sombra` continua lendo a projeção, inclusive `verbos`. `app/chamados/services/tarefa_do_dia.py:852`, `app/chamados/management/commands/diff_e3_sombra.py:77`, `app/chamados/management/commands/diff_e3_sombra.py:145`
4. **RED para o Opus.** Na carga, com `{41: 'cobrar', 20: 'validar', 7: 'decidir', 3: None}`, remapeie `cobrar` para `admin` e `validar` e `decidir` para `colab`. Exija `(7, 20)` na ordem canônica. Na folha, injete uma tarefa sem rota com a chave `(20, 7)` e `verbos` apontando para o PK `41`. Exija `[('chamado', 20), ('chamado', 7)]`. Cubra também a chave vazia e reaplique os selos Haiku e L-129. `app/chamados/services/tarefa_do_dia.py:697`, `app/chamados/services/tarefa_do_dia.py:759`, `app/folha/fora_da_folha.py:131`, `app/folha/tests/test_haiku_fora_da_folha.py:227`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79`
5. **Mutantes para o Opus.** Fixar `cobrar` na derivação, aplicar a escada ao mapa inteiro, selecionar `admin`, parar no primeiro PK, reordenar na folha ou devolver a tradução à folha. Sintaxe e `git diff --check` conferidos. Suíte, RED, mutantes executados e produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:697`, `app/folha/fora_da_folha.py:131`

## 28/11 15:18 · sessao fc4926ac4efb · E4C-F5-INSTANTE · construtor · origem=Code

- `app/folha/fora_da_folha.py::_destinos_da_retencao` abre os chamados de cobrança indevida cujo verbo tem fio `colab`. `app/folha/fora_da_folha.py:125`
- O filtro chama `fio_pelos_verbos({pk: verbo})` para cada chamado, usando a função pública do juiz. `app/folha/fora_da_folha.py:135`, `app/chamados/juizes.py:1792`
- Pela tabela vigente, só `cobrar` tem fio `colab`, então o filtro preserva os mesmos PKs e a ordem da carga. `app/chamados/juizes.py:1787`, `app/folha/fora_da_folha.py:133`
- Na busca em produção, esse foi o único acesso direto a `carga.tarefa(...)['verbos']`. O comando `diff_e3_sombra` lê o campo pela projeção `porta_da_tarefa`. `app/folha/fora_da_folha.py:133`, `app/chamados/management/commands/diff_e3_sombra.py:77`, `app/chamados/management/commands/diff_e3_sombra.py:145`
- A entrega altera só o leitor, e `git diff --check` passou. O selo L-129 ainda proíbe a chamada. A execução da suíte e do RED fica `[nao verificado]`. `app/folha/fora_da_folha.py:131`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:16`

**RED para o Opus**

- **Delegação ao juiz.** Com carga falsa, forneça `{41: 'cobrar', 20: 'validar', 7: 'decidir', 3: None}`. No teste, substitua temporariamente `FIO_DO_VERBO` por uma tabela em que `cobrar` tenha fio `admin` e `validar` e `decidir` tenham fio `colab`. Espere `[('chamado', 20), ('chamado', 7)]`. A base retornaria apenas o PK `41`. `5d183096b:app/folha/fora_da_folha.py:133`, `app/chamados/juizes.py:1799`
- **Selo AST.** Reaplique o selo Haiku à base para capturar o literal `cobrar`. No L-129, permita `fio_pelos_verbos` apenas no recorte de cobrança indevida com um chamado por consulta. Preserve a proibição do C17 e do acesso direto a `FIO_DO_VERBO`. `app/folha/tests/test_haiku_fora_da_folha.py:227`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:16`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:104`
- **Controle de paridade.** Com a tabela vigente e a tarefa sem rota, use `{41: 'cobrar', 20: 'validar', 7: 'cobrar', 3: None}` e espere `[('chamado', 41), ('chamado', 7)]`. Com mapa vazio, espere `[]`. `app/chamados/juizes.py:1787`, `app/folha/fora_da_folha.py:133`, `app/folha/fora_da_folha.py:247`

**Mutantes para o Opus**

- Restaurar `verbo == 'cobrar'` ou copiar a tabela para a folha. O RED de delegação e o selo Haiku devem capturar essas regressões. `app/folha/fora_da_folha.py:135`, `app/folha/tests/test_haiku_fora_da_folha.py:227`
- Consultar `fio_pelos_verbos(verbos)` com o mapa inteiro, trocar `colab` por `admin` ou parar no primeiro PK elegível. O caso misto com dois destinos deve capturar os três mutantes. `app/folha/fora_da_folha.py:134`, `app/chamados/juizes.py:1799`

## 28/11 15:05 · sessao 27b144c710dd · E4C-F5-INSTANTE · leitura · origem=Code

## RESUMO

- **3 causas distintas em 32 ocorrências.** Duas vêm do diff `b82a5ef08..5d183096b` e uma já estava na base. [vigiar_fio_morto.py:241](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/management/commands/vigiar_fio_morto.py:241), [fora_da_folha.py:133](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/folha/fora_da_folha.py:133), [RELATO.md na base:302](/home/ronald/codex_ws/b82a5ef08988438256b90c5d0b9d94f4552156e5/app/docs/RELATO.md:302)
- **Do diff, 30 erros.** O vigia passou a exigir `indeterminado`, mas os dois dublês do contador fornecem `estoque`. [vigiar_fio_morto.py:241](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/management/commands/vigiar_fio_morto.py:241), [test_fio_mudo_placar.py:128](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:128), [test_e4a2_c5_memoria.py:132](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:132)
- **Do diff, 1 falha.** O novo literal `'cobrar'` em `fora_da_folha` viola a asserção por AST. [fora_da_folha.py:133](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/folha/fora_da_folha.py:133), [test_haiku_fora_da_folha.py:235](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/folha/tests/test_haiku_fora_da_folha.py:235)
- **Preexistente, 1 falha.** A regra de vocabulário encontra `recado` nas mesmas duas linhas de `RELATO.md` em ambas as cópias. [test_contract_vocabulario.py:46](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/pautas/tests/test_contract_vocabulario.py:46), [RELATO.md na base:302](/home/ronald/codex_ws/b82a5ef08988438256b90c5d0b9d94f4552156e5/app/docs/RELATO.md:302), [RELATO.md na base:15041](/home/ronald/codex_ws/b82a5ef08988438256b90c5d0b9d94f4552156e5/app/docs/RELATO.md:15041)

### 1. Contrato do contador `ato_x_coluna` — 30 erros

Todos os 30 tracebacks terminam em **`KeyError: 'indeterminado'`** em `Command.handle`, ao montar a linha `VFM|ATO_X_COLUNA`. O hunk `@@ -231,8 +235,11 @@` de `vigiar_fio_morto.py` acrescenta o acesso a `ato_x_coluna['indeterminado']`. O contador real devolve essa chave no hunk `@@ -6,20 +10,27 @@` de `vigia_ato_x_coluna.py`. Os hunks dos dois testes acrescentam `estoque` e `marco` aos dublês, deixando `indeterminado` ausente. [vigiar_fio_morto.py:241](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/management/commands/vigiar_fio_morto.py:241), [vigia_ato_x_coluna.py:33](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/services/vigia_ato_x_coluna.py:33), [test_fio_mudo_placar.py:128](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:128), [test_e4a2_c5_memoria.py:132](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:132)

**`core.tests.test_fio_mudo_placar` — 20 erros do diff.** O hunk `@@ -125,7 +125,7 @@` altera o dublê que `_vigiar` instala antes de chamar o comando. [test_fio_mudo_placar.py:128](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:128), [test_fio_mudo_placar.py:144](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:144)

| Ocorrências | Casos que chegam ao mesmo `KeyError` |
|---:|---|
| 5 | `test_RED_alvo_um_alarma_e_sai_dois_com_chave`, `test_zero_nao_alarma`, `test_RED_totais_c5_informativos_na_linha_e_no_carimbo_sem_alarme`, `test_hoje_do_carimbo_e_dia_civil_local_nao_data_utc_nem_competencia` e `test_mesma_funcao_alimenta_a_linha_e_o_carimbo`. [test_fio_mudo_placar.py:152](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:152), [test_fio_mudo_placar.py:156](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:156), [test_fio_mudo_placar.py:174](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:174), [test_fio_mudo_placar.py:255](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:255), [test_fio_mudo_placar.py:274](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:274) |
| 3 | `test_RED_c5_publica_esperado_real_e_placar_alarma_divergencia_com_dono`, com `(numero, esperado)` igual a `(1,1)`, `(1,0)` e `(0,1)`. [test_fio_mudo_placar.py:160](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:160) |
| 3 | `test_RED_carimbo_publica_esperado_do_contador_da_rodada`, com `(7,7)`, `(0,7)` e `(1,0)`. [test_fio_mudo_placar.py:241](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:241) |
| 9 | `test_mutantes_em_memoria_sao_rejeitados_pela_assercao_pretendida` falha na verificação anterior à aplicação de cada mutante listado no anexo. `leitor_ignora_divergencia`, `carimbo_esperado_literal`, `placar_rc_zero`, `carimbo_numero_literal`, `placar_sem_leitor`, `vigia_sem_contador_c5`, `vigia_sem_esperado_c5`, `placar_sem_comparar_c5` e `carimbo_sem_informativos_c5`. [test_fio_mudo_placar.py:316](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:316), [test_fio_mudo_placar.py:333](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/core/tests/test_fio_mudo_placar.py:333) |

**`chamados.tests.test_e4a2_c5_memoria` — 8 erros do diff.** O hunk `@@ -129,7 +129,7 @@` altera o dublê injetado em `_vigiar`, que executa o `handle` com esse retorno. [test_e4a2_c5_memoria.py:132](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:132), [test_e4a2_c5_memoria.py:143](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:143)

- **2 diretos.** `test_RED_publicacao_e_comparacao_c5` e `test_RED_totais_c5_publicados_sem_virar_esperado`. [test_e4a2_c5_memoria.py:158](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:158), [test_e4a2_c5_memoria.py:180](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:180)
- **6 subtestes.** `test_mutantes_em_memoria_mordem_na_assercao_pretendida` falha em `verificar()` antes de aplicar `vigia_sem_contador_c5`, `vigia_sem_esperado_c5`, `placar_sem_comparar_c5`, `vigia_sem_informativos_c5`, `disparar_sem_informativos` ou `vigia_sem_rotulo_informativo`. [test_e4a2_c5_memoria.py:41](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:41), [test_e4a2_c5_memoria.py:223](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:223)

**`chamados.tests.test_e4a2_matriz_memoria` — 2 erros do diff por dependência.** O arquivo da matriz é idêntico nas duas cópias. `test_RED_alvo_um_no_estado_deixa_placar_vermelho` chama `C5MemoriaTest._vigiar(0, 0)` e herda o dublê alterado pelo hunk de C5. O subteste `placar_ignora_fio_mudo` de `test_mutantes_mordem_na_assercao_pretendida` chama o mesmo teste em `verificar()`, antes de aplicar o mutante. [test_e4a2_matriz_memoria.py:38](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_matriz_memoria.py:38), [test_e4a2_matriz_memoria.py:287](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_matriz_memoria.py:287), [test_e4a2_matriz_memoria.py:377](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_matriz_memoria.py:377), [test_e4a2_c5_memoria.py:132](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/chamados/tests/test_e4a2_c5_memoria.py:132)

### 2. Literal de verbo no leitor — 1 falha do diff

**`folha.tests.test_haiku_fora_da_folha`.** `test_MORDE_a_folha_nao_tem_tabela_de_verbo` levanta `AssertionError` na linha 235. A asserção espera uma interseção vazia entre os literais de string da AST e `{'cobrar', 'validar', 'decidir'}`. O hunk `@@ -122,6 +122,24 @@` de `fora_da_folha.py` introduz `_destinos_da_retencao`, cujo filtro `if verbo == 'cobrar'` acrescenta o único literal encontrado na interseção. A mesma extração na cópia da base devolve o conjunto vazio. [test_haiku_fora_da_folha.py:233](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/folha/tests/test_haiku_fora_da_folha.py:233), [test_haiku_fora_da_folha.py:235](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/folha/tests/test_haiku_fora_da_folha.py:235), [fora_da_folha.py:133](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/folha/fora_da_folha.py:133)

### 3. Vocabulário proibido em `RELATO.md` — 1 falha preexistente

**`pautas.tests.test_contract_vocabulario`.** `test_MORDE_o_produto_tem_UM_nome` levanta `AssertionError` na linha 46, porque `ruins` tem duas entradas e a asserção espera `[]`. A regra encontra a palavra `recado` em `RELATO.md:302` e `RELATO.md:15041`. O teste e o documento são idênticos entre as duas cópias, e a aplicação estática da regra encontra as mesmas duas ocorrências na base. [test_contract_vocabulario.py:19](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/pautas/tests/test_contract_vocabulario.py:19), [test_contract_vocabulario.py:46](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/pautas/tests/test_contract_vocabulario.py:46), [RELATO.md:302](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/docs/RELATO.md:302), [RELATO.md:15041](/home/ronald/codex_ws/5d183096b6dc873eb141669d7161f289aab6dadb/app/docs/RELATO.md:15041)

A atribuição usa a comparação das duas cópias locais, a leitura dos tracebacks e as verificações estáticas. Uma nova execução da suíte na base ou no canário fica **[nao verificado]**. [nao verificado]

## 28/11 14:56 · sessao a93a8f4909b4 · FERIADO-L097-MOTOR · leitura · origem=Code

**RESUMO**  
**Feito.** Conferi o corpo inteiro do motor na cópia e o hunk c3. A sonda está abaixo. `app/ponto/motor_calculo_v2.py:1536–1602`  
**Veredito.** Totais A/B, universos, erros e `g4=0` na sombra [nao verificado].  
**Próximo.** Rodar `bin/sonda_leitura.sh --sombra <arquivo.py>` e conferir a última linha `IMPACTO|rc=...`. `bin/sonda_leitura.sh:54–59,235–251`

O corpo de `motor_c3` vem das linhas **1536–1602** da cópia indicada como HEAD, com as 17 linhas do anexo inseridas após **1584**. O blob local começa com `891199180` e a aplicação em memória reproduziu o prefixo `65f7046b2` do anexo. Hash do commit pela metadata Git [nao verificado]. `app/ponto/motor_calculo_v2.py:1536–1602`

A sonda usa o universo real e faz duas passadas na mesma transação de leitura. As 24 somas mensais usam os campos numéricos que o escritor persiste. As somas incluem os valores conhecidos e `mudou_nulo` mostra transições de disponibilidade. Para o detalhe diário, a sonda usa a partição efetiva e intercepta em memória as duas operações finais de `DiaPago`. `g3` pode acompanhar outro grupo no mesmo dia e informa se a recusa registrada está vigente. `g4` inclui o resíduo diário e diferenças mensais sem delta diário comparável. `app/ponto/services/fechamento.py:619–622,995–1021,1124–1136,1152–1173,1199–1222,1237–1267` · `app/ponto/services/dia_pago.py:344–373` · `app/ponto/models.py:1265–1288,1335–1339`

O Python opera em leitura. O launcher seleciona a sombra e o schema `juliani` e tem operações próprias de credencial, temporário e trilha no host. Execução pelo launcher nesta sessão [nao verificado]. `bin/sonda_leitura.sh:93–96,126–143,216–218,235–250`

### Quem regrava a competência 10 por evento

- **Batida.** `registrar_batida` chama `_fechamento_por_evento` após criar a batida. A retratação usa a mesma porta, e o ajuste retroativo que materializa uma saída entra por `registrar_batida`. A aprovação de justificativa por si só chama `invalidar_fechamento`. `app/ponto/registro_batida.py:170–198,287–302` · `app/ponto/services/justificativa.py:187–216,478–488`
- **Ajuste de célula ou validação.** A edição e a regeneração da célula passam por `_o_chao_do_dia_mudou`, que aciona o recálculo por competência atingida. A validação de pergunta chama a porta com `data_evento`, e o aceite de folga usa o dia da folga. `app/ponto/portas/celula.py:392,490–503,682` · `app/chamados/services/validacao.py:627–628,787–799`
- **Decisão de HE.** `decidir_he` grava a decisão e chama `recalcular_por_evento` pela data decidida. O caminho idempotente retorna antes dessa chamada. `app/ponto/portas/he.py:198–208,225–231`
- **Escrita mensal.** `recalcular_por_evento` agenda em `on_commit`, resolve a competência pela janela da empresa que contém a data do fato e chama `recalcular_fechamento_mes` para um PK em modo de escrita. Se o fato cair na competência 10, o escritor usa `save()` ou `update()` conforme o status. A guarda da cópia lista apenas 09/2026. Quais eventos ocorreram e quais valores já foram regravados em produção [nao verificado]. `app/ponto/services/fechamento.py:37–51,510–513,623–630,1174–1227,1634–1644,1838–1864` · `app/ponto/services/dia_pago.py:714–731`

```python
if getattr(__import__("django.conf", fromlist=["settings"]).settings, "HASNER_SOMBRA", False) is not True:
    print("IMPACTO|rc=1|erros=1|escopos=0|motivo=settings_sombra", flush=True)
    raise SystemExit(1)

import inspect
import logging
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from decimal import Decimal
from hashlib import sha256
from io import StringIO
from sys import _getframe
from unittest.mock import patch

from ponto.motor_calculo_v2 import CICLOS_FERIADO_SIMPLES, MotorBase, localizar


def motor_c3(self, dia, entrada, periodo):
    """L-097 BLOQUEIO TOTAL NO DIA SEM PREVISTO (aval `!` Ronald 26/10 22:1x -- zona inviolavel, UMA mudanca). -> None

    A REGRA, nas palavras dele: *"dia sem previsto inteiro = ponta fora da janela"*. No dia cujo previsto e 0
    PELO JUIZ (`_previsto_do_dia`: folga, feriado, sem escala vigente), com a empresa na janela, o par inteiro
    e minuto fora do marco -- nao ha marco nenhum dentro do qual contar --, e pela L-097 *"nenhuma HE nasce
    sozinha"*: conta ZERO e vira pendencia ate o admin Autorizar. Caso nominal: col841 17/10, folga, 12h02
    pagas como HE sem decisao nenhuma (cartao 12h02 x Gestao de HE 0,00 h).

    INVERTE O O263-FT (aval 13/10 19:0x: "na folga trabalhada nao ha marco, entao a janela nao recorta"):
    la a ausencia de marco SOLTAVA o par; aqui ela o PRENDE inteiro. O selo de la troca a assercao.

    O PAR SE CALCULA INTEIRO ANTES (duracao, intervalo, noturno), e o que ele PAGARIA muda de lugar: e esse o
    numero que vira pendencia, o mesmo que Autorizar paga -- nunca o vao bruto com o intervalo dentro.
    Autorizado (B2), previsto que nao e 0, `None` (sem juiz) ou empresa fora da janela: nada muda.
    ALCANCE (aval Ronald 27/10 01:3x HE100-ALCANCE-A-PREMISSA (a); L-007, `ponto/calculador/regras.py`): folga SEM
    escala certa (`escala_certa_no_dia` False) fica fora -- a hora segue em trabalhadas, sem o 100%.
    """
    if entrada is None or not float(periodo.minutos_trabalhados or 0):
        return
    # O DIA SEM PREVISTO DO AVAL E A FOLGA E O FERIADO -- os dois casos nominais (col841 17/10 folga, col43 12/10
    # feriado) e o universo do laudo (35 dias, 34 em feriado). `previsto 0` SOZINHO e mais largo e foi MEDIDO
    # (DIFF da 10 na sombra, 26/10 22:5x): pegava o INTERMITENTE (previsto DERIVA do realizado -- excecao declarada)
    # e o dia de trabalho que o cadastro nao descreve, -1.693,83 h de trabalhadas em 32 colabs. A pergunta "e folga?"
    # e o MESMO juizo que classifica a FT neste laco (`_folga_do_par`); "e feriado?" e `eh_feriado`, o juiz de
    # feriado deste motor. Nenhum predicado novo: so os dois que ja decidem o dia.
    _por_folga = bool(getattr(self, '_folga_do_par', {}).get(localizar(entrada)))
    if not (_por_folga or self.eh_feriado(dia)):
        return
    if self._empresa_da_janela_do_dia(dia) is None:
        return
    if self._previsto_do_dia(dia) != 0:
        return
    self._carregar_decisoes_he()
    if (getattr(self, '_he_decisoes', None) or {}).get(dia) == 'autorizado':
        return
    # ALCANCE (aval Ronald 27/10 01:3x HE100-ALCANCE-A-PREMISSA (a)): a folga SEM escala certa fica FORA do
    # HE100 (nao zera, nao vira pendencia) -- o MESMO juiz `escala_certa_no_dia` que a L-007 (`ponto/calculador/regras.py`) ja usa para essa
    # hora: entra em trabalhadas sem o 100%. Vale quando o par e folga (mesmo se tambem for feriado: ele esta em
    # `periodos_ft` e `fechamento.py` aplica a `_certa` a todo `periodos_ft` antes de separar o feriado). Feriado
    # SO por `eh_feriado` (nao-folga) segue bloqueado como antes. O juiz e o caro, por isso vai por ultimo; o
    # cache e por calculo (nasce onde `_sem_previsto_fora` nasce). Sem colaborador conhecido (None) a regra se
    # aplica como antes. `assinaturas_do_colab(so_escala=True)` volta antes de chamar o motor: sem recursao.
    if _por_folga:
        _cid = getattr(self, '_colab_do_calculo', None) or getattr(getattr(self, '_ec', None), 'colaborador_id', None)
        if _cid is not None:
            from escala.services.escala_certa import escala_certa_no_dia
            if not escala_certa_no_dia(_cid, dia, getattr(self, '_escala_certa_cache', None)):
                return
            # FERIADO-L097-MOTOR (aval `!` Ronald 27/11 21:06, corte: *"feriado trabalhado e lei, paga direto pelo
            # ciclo, nao entra no filtro de autorizar HE"*): com escala CERTA, a folga que e FERIADO sai daqui com
            # o par intacto -- a rubrica e da particao de FT (`calculador/regras.py::particionar_ft`), que ja le a
            # certeza e a dobra do ciclo; o mesmo total da incerta, que retorna logo acima. Folga comum segue
            # pendente. O 12x36 segue pelos cortes vigentes (bloqueado): a pergunta e o CICLO, a mesma constante da
            # fabrica (`CICLOS_FERIADO_SIMPLES`), nunca `feriado_em_dobra`, que a CCT pode ligar no 12x36. Feriado
            # que nao e folga (so `eh_feriado`) e o colab desconhecido seguem bloqueados: leitura mais restritiva,
            # perguntas (0) e (1) no topo do RELATO.
            # c2 (reprovacao ver1 #1): o dia e o da PARTICAO que paga o par. `particionar_ft` pergunta
            # `_dia_do_turno_do_par` e, quando ele difere do dia HERDADO que chega aqui (vao de 6 h do laco),
            # leva o par ao dia do turno e ao vinculo DELE (`fechamento.py::contexto_por_dia`, de outra fatia),
            # que esta guarda nao ve. So se libera o par cujo dia do turno E este dia: ai a particao nao remapeia
            # e paga aqui, com o vinculo desta fatia. O par herdado segue bloqueado (`!` ao Ronald, sitio: a
            # heranca do dia no laco do MotorBase).
            if (self._dia_do_turno_do_par(entrada)[0] == dia and self.eh_feriado(dia)
                    and getattr(self.escala, 'tipo_ciclo', None) not in CICLOS_FERIADO_SIMPLES):
                return
    _m = float(periodo.minutos_trabalhados)
    periodo.minutos_fora_janela = float(periodo.minutos_fora_janela or 0) + _m
    for _f in ('minutos_trabalhados', 'minutos_noturnos_relogio', 'minutos_noturnos_legais', 'minutos_extra',
               'minutos_extra_50', 'minutos_extra_100', 'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
               'minutos_extra_100_noturna', 'minutos_intrajornada_indenizada'):
        setattr(periodo, _f, 0.0)
    # A TESTEMUNHA LE O MESMO PAR (L-099, LEI-AKITA 2): o oraculo (`alimentacao.py::segmentos_do_motor`) monta os
    # segmentos de `efetivo_entrada/efetivo_saida`, nao de `minutos_*` -- MEDIDO na sombra: ele pagava o dia que
    # o motor bloqueou (col300 22/09 folga 12,0 h; col365 12/10 feriado 12,0 h). O par bloqueado sai COLAPSADO
    # (`efetivo_saida = efetivo_entrada`): a mesma familia do par invertido pela janela, que o leitor ja conta em
    # `par_invertido_pela_janela` e nao paga. A decisao segue AQUI; o calculador nao ganha regra.
    if periodo.efetivo_entrada is not None:
        periodo.efetivo_saida = periodo.efetivo_entrada
    periodo.alertas.append(
        'DIA SEM JORNADA PREVISTA -- %d min fora da janela de HE (L-097, bloqueio total): pendencia na Gestao '
        'de HE ate Autorizar.' % round(_m))
    self._sem_previsto_fora.append({'dia': dia, 'minutos': int(round(_m)),
                                    'hora': localizar(entrada).strftime('%H:%M')})


ZERO = Decimal(0)
EPS = Decimal("0.000000001")
FERIADO = "horas_extras_100_feriado"
FOLGA = "horas_folga_trabalhada"
METODO = "_dia_sem_previsto_fora_da_janela"
BASE = "a95c3432bc77f1094433e6aac3947460cb85b6d08419a15319a863c06821ebab"


def decimal(valor):
    return None if valor is None else Decimal(str(valor))


def fmt(valor):
    return "NA" if valor is None else format(valor, "f")


def detalhe(valores):
    return ",".join(f"{campo}:{valor:.9f}" for campo, valor in sorted(valores.items()))


def delta_dia(a, b):
    deltas = {campo: b.get(campo, ZERO) - a.get(campo, ZERO) for campo in a.keys() | b.keys()}
    return {campo: delta for campo, delta in deltas.items() if abs(delta) > EPS}


def parar_em_log_de_erro(_logger, registro):
    if registro.levelno >= logging.ERROR:
        raise SystemExit(1)


def medir(estado):
    from django.db import connection, transaction
    from django.utils import timezone

    from colaboradores.models import Empresa
    from escala.servico_jornada import escala_vigente
    from folha.export import _FERIADO_CLASSIFICADO_NO_MENSAL
    from ponto.janelas import janela_fechamento
    from ponto.management.commands.aplicar_09_corte_b import CAMPOS
    from ponto.models import DecisaoHE, DiaPago
    from ponto.services import dia_pago, fechamento

    campos = tuple(c for c in CAMPOS if c not in ("mes", "ano"))
    recalcular = fechamento.recalcular_fechamento_mes
    original = getattr(MotorBase, METODO)

    def simular_lavra(colab, mes, ano, **dados):
        # app/ponto/services/dia_pago.py:370-373
        class Memoria:
            def filter(self, **filtro):
                return self

            def delete(self):
                return None

            def bulk_create(self, novas):
                linhas.extend(novas)

        linhas = []
        with patch.object(DiaPago, "objects", Memoria()):
            quantidade = dia_pago.lavrar(colab, mes, ano, **dados)
        if quantidade != len(linhas) or not linhas or len({linha.data for linha in linhas}) != quantidade:
            raise RuntimeError("captura_dia_pago")
        por_dia = {}
        for linha in linhas:
            valores = {c: decimal(getattr(linha, c)) for c in dia_pago.CAMPOS}
            valores["horas_extras"] = valores["horas_extras_50"] + valores["horas_extras_100"]
            por_dia[linha.data] = valores
        return por_dia

    def passada(empresa_id, mes, ano, janela, ids, metodo, anterior=None):
        marcas = {}

        def observar(motor, dia, entrada, periodo):
            antes = len(motor._sem_previsto_fora)
            metodo(motor, dia, entrada, periodo)
            marcas[id(periodo)] = (periodo, dia, len(motor._sem_previsto_fora) > antes)

        class Coleta(dict):
            def __setitem__(self, pk, furos):
                # app/ponto/services/fechamento.py:1152-1173,1237-1267
                chamador = _getframe(1)
                if chamador.f_code is not recalcular.__code__ or pk in self:
                    raise RuntimeError("origem_da_coleta")
                v = chamador.f_locals
                del chamador
                colab = v["colab"]
                if (colab.pk != pk or colab.empresa_id != empresa_id
                        or (v["_data_ini"], v["_data_fim"]) != janela):
                    raise RuntimeError("escopo_da_coleta")
                r = v["resultado"]
                certo, feriado, comum = v["_particao_ft"]
                dias = simular_lavra(
                    colab, mes, ano, periodos=r.periodos,
                    ft_certa=certo, ft_feriado=feriado, ft_sem_escala=comum,
                    orfaos_por_dia=v["_orfaos_por_dia"], faltas_por_dia=v["_faltas_por_dia"],
                    atraso_por_dia=v["_atrasos_dia"], credito_por_dia=v["_creditos_dia"],
                    reflexo_dsr=v["fechamento"].horas_reflexo_dsr,
                    banco=v["fechamento"].saldo_banco_horas, abono_por_dia=v["_abono_dia"],
                    previsto_por_dia=v["_prev_dia_m"], realizado_por_dia=v["_real_dia_m"],
                    dia_da_jornada=r.dia_da_jornada, furos_do_motor=furos,
                    versao_motor=v["_carimbo_regua"], regua_por_dia=v["_regua_por_dia"],
                    evento_origem="recalcular_fechamento_mes",
                )
                contexto = v["_ap"].contexto_por_periodo_ft
                bloqueios, pares, ocorrencias = set(), {}, Counter()
                for p in r.periodos_ft:
                    _, dia, bloqueado = marcas[id(p)]
                    _, vinculo = contexto[id(p)]
                    chave = (vinculo.pk, dia, p.entrada, p.saida)
                    ocorrencias[chave] += 1
                    chave += (ocorrencias[chave],)
                    pares[id(p)] = (chave, dia, bloqueado)
                    if bloqueado:
                        bloqueios.add(chave)
                marcas.clear()

                esperado = {}
                if anterior is not None:
                    bloqueios_a = anterior[pk][1]

                    def liberado(p):
                        chave, dia, bloqueado = pares[id(p)]
                        if (bloqueado or chave not in bloqueios_a or p.minutos_trabalhados <= 0
                                or dia_pago._dia_de(p, r.dia_da_jornada) != dia):
                            return False
                        motor, _ = contexto[id(p)]
                        return motor.eh_feriado(dia)

                    def folga_comum(p):
                        if not liberado(p):
                            return False
                        _, dia, _ = pares[id(p)]
                        _, vinculo = contexto[id(p)]
                        if (ano, mes) < _FERIADO_CLASSIFICADO_NO_MENSAL:
                            vinculo = escala_vigente(colab, dia)
                        return vinculo is not None and vinculo.feriado_vira_folga(dia) is False

                    liberados_feriado = [f for f in feriado if liberado(f.periodo)]
                    liberados_comum = [p for p in certo if folga_comum(p)]
                    if liberados_feriado or liberados_comum:
                        esperado = simular_lavra(
                            colab, mes, ano, ft_certa=liberados_comum,
                            ft_feriado=liberados_feriado, dia_da_jornada=r.dia_da_jornada,
                        )
                super().__setitem__(pk, (dias, bloqueios, esperado))

        coleta = Coleta()
        with patch.object(MotorBase, METODO, observar):
            lidos = recalcular(
                mes, ano, empresa_id=empresa_id, somente_leitura=True,
                lavrar_dias_pagos=False, coletar_furos=coleta,
            )
        if lidos.keys() != ids or coleta.keys() != ids:
            raise RuntimeError("universo_incompleto")
        mensal = {pk: {c: decimal(valores[c]) for c in campos} for pk, valores in lidos.items()}
        return mensal, coleta

    def comparar(mensal_a, mensal_b, coleta_a, coleta_b, escopo):
        linhas, grupos = [], Counter()
        recusa_candidatos = {}
        for pk in sorted(mensal_a):
            dias_a = coleta_a[pk][0]
            dias_b, _, esperados = coleta_b[pk]
            com_delta = set()
            for dia in sorted(dias_a.keys() | dias_b.keys() | esperados.keys(), key=lambda d: (d is None, d)):
                a, b = dias_a.get(dia, {}), dias_b.get(dia, {})
                mudou = delta_dia(a, b)
                esperado = esperados.get(dia, {})
                imprevisto = delta_dia(esperado, mudou)
                if not mudou and not imprevisto:
                    continue
                com_delta.update(mudou)
                onde = f"{escopo}|colab={pk}|dia={dia.isoformat() if dia is not None else 'NA'}"
                for grupo, rubrica in (("g1", FERIADO), ("g2", FOLGA)):
                    horas = esperado.get(rubrica, ZERO)
                    if horas > EPS:
                        grupos[grupo] += 1
                        linhas.append(
                            f"IMPACTO|GRUPO|{onde}|grupo={grupo}|rubrica={rubrica}"
                            f"|A={a.get(rubrica, ZERO):.9f}|B={b.get(rubrica, ZERO):.9f}"
                            f"|delta={mudou.get(rubrica, ZERO):.9f}|horas_liberadas={horas:.9f}"
                        )
                if imprevisto:
                    grupos["g4"] += 1
                    linhas.append(f"IMPACTO|GRUPO|{onde}|grupo=g4|delta={detalhe(mudou)}"
                                  f"|delta_sem_explicacao={detalhe(imprevisto)}")
                pagas = {c: mudou[c] for c in (FOLGA, "horas_extras_50", "horas_extras_100",
                                               "horas_trabalhadas") if mudou.get(c, ZERO) > EPS}
                if dia is not None and pagas:
                    recusa_candidatos[pk, dia] = detalhe(pagas)

            for campo in campos:
                a, b = mensal_a[pk][campo], mensal_b[pk][campo]
                if a != b and (a is None or b is None or campo not in com_delta):
                    delta = None if a is None or b is None else b - a
                    grupos["g4"] += 1
                    linhas.append(f"IMPACTO|GRUPO|{escopo}|colab={pk}|dia=NA|grupo=g4"
                                  f"|rubrica={campo}|A={fmt(a)}|B={fmt(b)}|delta={fmt(delta)}"
                                  "|motivo=mensal_sem_delta_diario_comparavel")

        if recusa_candidatos:
         

[truncado em 20000 de 24892 caracteres]

_8955 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
