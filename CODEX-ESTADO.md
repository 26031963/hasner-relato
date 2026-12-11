# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 07:31** · publicado em **11/12/2026 07:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 07:31 · sessao 99c3fe10df2e · AVAL-CONFERIDO-NO-CENSO-0712-1345 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o registro do marco e do primeiro efeito, depois seguir a ordem B2+6, 7+8, 3+4 | onde: x_proximo_vivo.md:3–11

### 1. O que está na cópia

- **Item 1 — código implementado, ativação [nao verificado].** O juiz procura o primeiro merge na cadeia de primeiro pai com as linhas da obra e da marca do contrato. Lê o `PROMPTS.md` desse merge e compara as ocorrências para distinguir publicação anterior de republicação posterior. O selo cobre merge marcado, aval posterior e merge subsequente sem marca. A ordem vigente registra o item como no ar, mas prevê a marca no pouso final. O recorte comprova o registro do deploy às 07:03:36. O corpo do merge `983d7c874`, a fotografia dos avais publicados e a conferência dessa fotografia no pouso estão [nao verificado]. `x_contrato_2224_r.md:12–16,94`, `x_proximo_vivo.md:3,11,103,125`, `x_vivo_recorte.md:18`, `bin/disjuntor.py:3336–3365,3641–3651`, `bin/tests/test_censo_antes_da_vaga.sh:677–694`.
- **Item 2 — parcial.** A candidatura universal saiu. Uma linha que o parser deixa sem ID gera diagnóstico com linha e motivo, e só entram no conjunto de candidatos registros vinculados à obra. Ainda assim, um campo partido como `DESENHO ALFA-0712-1359` entra como candidato e pode negar a obra. O selo atual exige essa negativa, enquanto o contrato exige só diagnóstico para ID partido ou ambíguo. A conclusão do item 4 cobre essa lacuna do item 2. `x_aval_0730.txt:1`, `x_contrato_2224_r.md:20,36`, `bin/disjuntor.py:3383–3396,3593–3595,3648–3669`, `bin/tests/test_censo_antes_da_vaga.sh:541–546,696–706`.
- **Item 5 — realizado quanto à dispensa.** Vale antes ou depois do cabeçalho, fora de cerca, com ID idêntico e motivo não vazio. O selo cobre as duas posições e rejeita cerca, prefixo, outro ID e motivo vazio. O compartilhamento da leitura de cercas com os outros consumidores pertence ao item 3. `x_contrato_2224_r.md:44–48`, `bin/disjuntor.py:3307–3308,3383–3392`, `bin/tests/test_censo_antes_da_vaga.sh:721–730`.
- **B1 — realizado nas entradas Agent e CLI.** `PROMPTS.md` ou Git do pouso indisponível gera diagnóstico e encerra o juízo do aval sem negativa. Falha ao gravar o diagnóstico e erro inesperado sobem como erro operacional. Com fontes disponíveis, a pendência demonstrada produz `NEG_AVAL` para a obra vinculada. O selo prevê restauração das fontes, passagem de outra obra e erro do juiz sem releitura. `x_contrato_2224_r.md:76–80`, `bin/disjuntor.py:3620–3640,3730–3743,4245–4253,4279–4286,4688–4706`, `bin/tests/test_censo_antes_da_vaga.sh:732–798,958–1018`.

### 2. O que falta

- **B2 e 6.** O escritor ainda deixa uma busca no corpo do laudo derrubar um resumo verde, e o selo exige esse resultado. A prova da chamada, a gravação atômica e a validação do hash já existem e integram a decisão a preservar. `x_contrato_2224_r.md:52–56,84–88`, `bin/disjuntor.py:3403–3416,3561–3585`, `bin/tests/test_censo_antes_da_vaga.sh:382–407`.
- **7 e 8.** A orientação de `_censo_nega` ainda pede conferência contra o vivo sem especificar o recorte de `logs/` e `app/docs`. A exigência do ID nos primeiros 240 caracteres já existe na prova da chamada. A leitura do BACKLOG vivo pela admissão também já existe, mas o item 8 exige que esse conteúdo chegue ao verificador. `x_contrato_2224_r.md:60–64,68–72`, `bin/disjuntor.py:3158–3169,3516–3526,3735–3743`.
- **3 e 4.** Cabeçalhos cercados ainda entram no censo, na comparação com a fotografia e na prova de vínculo do escritor. O maior carimbo e o ano independente do relógio já existem, mas o laço ainda cobra todos os empatados e também os de carimbo ilegível. Um ID íntegro sem carimbo segue sem acesso ao próprio recibo. Assim, nenhum dos seis itens sai da fatia e a lista cobre todos os itens numerados do contrato. `x_contrato_2224_r.md:26–40,50–88`, `bin/disjuntor.py:3326–3333,3393–3398,3419–3422,3480–3491,3644–3671`, `bin/tests/test_censo_antes_da_vaga.sh:503–509,526–546,799–838`.

### 3. Ordem, wrapper e isolamento

- **Ordem vigente.** `B2-4` aparece no histórico das 00:09 e não é um item do contrato. A ordem nova coincide com o aval e o BACKLOG vivo, em **B2+6 → 7+8 → 3+4**, com os três proibidos e opus final único. Há uma divergência no passo 0 do `PROXIMO`: ele chama a gravação do recibo de primeiro efeito real. O BACKLOG exige a primeira negativa ou aprovação do censo com `confere.rc`. A gravação emite `CONFERE`, e o contrato pede prova de uma negativa restrita à obra. O primeiro efeito em produção está [nao verificado]. `x_aval_0730.txt:1`, `x_proximo_vivo.md:3–12,103,125`, `x_vivo_recorte.md:3,16`, `x_contrato_2224_r.md:90–94`, `bin/disjuntor.py:3541–3543,3730–3749`.
- **7 e 8 cabem pelo `--anexo` existente.** A sessão prepara o recorte com origem, hora e HEAD. `_censo_nega` orienta a chamada, e a sessão confirma o conteúdo entregue após a raspagem. O wrapper já recebe e incorpora os anexos, com teto de 300.000 bytes. Se a exigência for que **o próprio wrapper** propague automaticamente toda falha de transporte, os pontos exatos são o `cat` do anexo na linha 880, o `head` na 884 e o `cat` do dado raspado na 910. Esses comandos seguem sem checagem explícita de retorno. Pela via prevista no contrato, a sessão deve detectar a entrega incompleta e registrar `achado` quando faltar evidência decisiva. `x_contrato_2224_r.md:60–64,68–72,93`, `bin/disjuntor.py:3462–3463,3735–3743`, `bin/codex_pergunta.sh:107,115,163–166,842–858,872–884,903–910`.
- **Fila inteira.** Nenhum item da fatia, como decidido, transforma a indisponibilidade de uma fonte em negativa de aval para todas as obras. B1 isola `PROMPTS.md` e Git. Os itens 7 e 8 tratam do insumo da conferência daquela obra. A leitura do BACKLOG para admissão é uma entrada distinta, que o item 8 preserva. `x_aval_0730.txt:1`, `x_contrato_2224_r.md:60,71,76`, `bin/disjuntor.py:3158–3169,3620–3640,3730–3749`.

Laudo entregue nesta resposta sob a regra de somente leitura. Gravação incremental, execução de selos e efeito em produção [nao verificado]. `bin/codex_pergunta.sh:898–905`.

## 11/12 07:21 · sessao 939b3d26e568 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar os escapes de reexportação estática e de tabela no ramo com previsto | onde: app/ponto/tests/test_oraculo_r1_c33.py:286

A cópia contém o selo anterior. Li a c37 pelo `x_diff.patch` e fiz os contraexemplos por rastreamento estático. O vínculo com `944456f14`, a execução da suíte e os resultados em produção ficam [nao verificado]. Entrego o laudo aqui porque a regra de somente leitura impede gravar o `r.md` incremental. `app/ponto/tests/test_oraculo_r1_c33.py:3` · `x_diff.patch:1`

### 1. Os dois bloqueios

**B1 — A estrela direta e a cadeia com `__all__` literal estão cobertas. Uma reexportação com `__all__` importado ainda escapa.** Neste exemplo, `__all__` é uma lista literal em outro módulo da cópia. `exportados()` avalia a lista com vínculos globais apenas de `ponte`, perde `nomes.PUBLICOS` e devolve `()`. O selo seleciona `leitor` como candidato por causa da estrela, mas deixa a chamada a `oficial` sem resolução. `app/ponto/tests/test_oraculo_r1_c37.py:109` · `app/ponto/tests/test_oraculo_r1_c33.py:149` · `app/ponto/tests/test_oraculo_r1_c33.py:286`

```python
# nomes.py
PUBLICOS = ['oficial']

# ponte.py
from nomes import PUBLICOS
from escala.models import piso_intervalo_art71 as oficial
__all__ = PUBLICOS

# leitor.py
from ponte import *

def ler(jornada):
    return oficial(jornada)
```

A mesma lacuna aparece com um apelido de **módulo**. Se `ponte` tem `import escala.models as modelos`, o consumidor que faz `from ponte import *` e chama `modelos.piso_intervalo_art71(jornada)` fica com a referência `ponte.modelos.piso_intervalo_art71`. O resolvedor procura o módulo `ponte.modelos` e perde o vínculo `modelos` definido em `ponte`. Ambos são defeitos de completude da descoberta estática anunciada. O censo atual abaixo não depende dessas formas. `app/core/medida_turno_do_par.py:100` · `app/ponto/tests/test_oraculo_r1_c33.py:235` · `app/ponto/tests/test_oraculo_r1_c33.py:305`

**B2 — O `tuple(map(lambda ...))` da c36 está coberto. A mesma tabela escapa com um apelido do `map`.** `_chamada` exige que o nome escrito pertença ao conjunto de funções aceitas. `projetar` é rejeitado mesmo quando resolve para `builtins.map`. A tupla interna contém apenas `0, 1, 4`, e a chamada oficial continua uma vez no mesmo sítio. O selo aceita a troca do cálculo legal no ramo com previsto. Esse é um bloqueio da regra que o selo deve guardar. A tabela é estática, a lambda é direta e o código usa operações que o avaliador já conhece. `app/ponto/tests/test_oraculo_r1_c37.py:140` · `app/ponto/tests/test_oraculo_r1_c33.py:535` · `app/ponto/tests/test_oraculo_r1_c33.py:624` · `app/core/regua_cct.py:185` · `CLAUDE.md:14`

```python
from builtins import map as projetar

_PISOS = tuple(projetar(lambda n: 15 * n, (0, 1, 4)))

# Em _piso_intrajornada, no lugar da atribuição a legal
legal = (
    _PISOS[2 if previsto > 360 else 1 if previsto > 240 else 0]
    if previsto
    else piso_intervalo_art71(int(bruto))
)
```

### 2. Censo, determinismo e custo

**Nenhum falso vermelho de leitor identificado por leitura.** As 11 chamadas diretas em sete sítios batem com o contador. São cinco sítios de produção, com uma chamada cada, e dois de teste, com cinco e uma. A composição tem os três chamadores esperados. O relato informa o mesmo universo de 300 módulos nas duas versões e 106/106 verdes com dublês. O resultado de execução fica [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:56` · `app/core/regua_cct.py:189` · `app/escala/models.py:594` · `app/ponto/calculador/periodo.py:208` · `app/ponto/calculador/regras.py:676` · `app/ponto/motor_calculo_v2.py:2084` · `app/escala/tests/test_w6x1_horario_por_dia.py:30` · `app/ponto/tests/test_inventario_escala.py:486` · `app/core/regua_cct.py:228` · `app/core/regua_cct.py:400` · `app/core/regua_cct.py:478` · `x_r_construtor.md:11` · `x_r_construtor.md:49`

**Determinismo geral, não.** A ordem dos módulos é estabilizada, mas o avaliador aceita conjuntos e o `map` combina as origens com `zip`. Um conjunto de quatro chaves textuais mapeadas para `0, 15, 60, 30`, combinado com uma segunda origem de três itens, pode incluir ou descartar um piso conforme a ordem do conjunto. Incidência desse caso na cópia atual [nao verificado]. **Custo isolado [nao verificado].** Os 135,654 s informados são da família com dublês. O `map` materializa o resultado sem teto, inclusive com uma origem como `range(1_000_000_000)`. `app/ponto/tests/test_oraculo_r1_c33.py:187` · `app/ponto/tests/test_oraculo_r1_c33.py:425` · `app/ponto/tests/test_oraculo_r1_c33.py:526` · `x_r_construtor.md:49`

### 3. RED e mutantes

O **RED 32 é coerente por leitura** com 11 rejeições ausentes, 20 fronteiras ausentes da docstring da base e uma divergência na igualdade da lista. O `DictComp` já tinha cobertura na c36. A nova expressão exige a ocorrência da própria compreensão, enquanto o `zip` interno só produz limiares e fatores. O executor confere o total de falhas e imprime os motivos, de modo que o total sozinho não certifica a distribuição. Execução [nao verificado]. `x_r_construtor.md:19` · `x_r_construtor.md:29` · `app/ponto/tests/test_oraculo_r1_c36.py:51` · `app/ponto/tests/test_oraculo_r1_c36.py:110` · `app/ponto/tests/test_oraculo_r1_c37.py:165`

| Mutantes | Conferência por leitura |
|---|---|
| Seleção por estrela e expansão dos vínculos | A primeira mutação perde a cadeia pela ponte sem menção ao nome. A segunda perde os três positivos e os dois controles com publicação explícita. Motivos coerentes. `x_r_construtor.md:35` · `app/ponto/tests/test_oraculo_r1_c37.py:109` |
| `map` e chamada direta de lambda | Cada mutação derruba a expressão que depende do seu ramo. `x_r_construtor.md:37` · `app/ponto/tests/test_oraculo_r1_c37.py:140` |
| Texto e vínculo de origem | As falhas esperadas são coerentes. O primeiro mutante remove todos os valores textuais vinculados. O segundo recusa toda `_Expressao` de outro módulo. A compreensão da fixture usa apenas literais e o iterador local, então ela também funcionaria no consumidor se fosse avaliada ali. Falta uma constante com valores diferentes na origem e no consumidor para provar qual escopo foi usado. `x_r_construtor.md:39` · `x_r_construtor.md:40` · `app/ponto/tests/test_oraculo_r1_c37.py:153` |
| Helper e literal aritmético | As duas ocorrências exigidas distinguem a chamada do helper da tupla retornada. O mutante do literal retira toda a avaliação adicional de coleções literais, inclusive casos além da aritmética. `x_r_construtor.md:41` · `app/ponto/tests/test_oraculo_r1_c37.py:159` |
| `DictComp`, remoção de `settings` e limite adicional | A asserção de ocorrência isola a compreensão com `zip` ativo. Os dois mutantes documentais atingem as asserções declaradas. `x_r_construtor.md:43` · `app/ponto/tests/test_oraculo_r1_c36.py:51` · `app/ponto/tests/test_oraculo_r1_c36.py:110` · `app/ponto/tests/test_oraculo_r1_c37.py:180` |

### 4. O que segue fechado

O delta c37 toca três arquivos de teste. Há zero `except` novo que engula erro, zero fallback de produção, zero juiz novo e zero hunk no motor financeiro. As listas de ocorrências aceitas e as asserções finais seguem iguais. O fecho transitivo e o teste do censo importado pelo leitor seguem presentes. O acumulado inclui alterações em régua, juiz e turnos, cujo efeito financeiro fica [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_oraculo_r1_c33.py:699` · `app/ponto/tests/test_oraculo_r1_c36.py:28` · `app/ponto/tests/test_oraculo_r1_c36.py:36` · `x_stat.txt:1` · `x_stat.txt:3` · `x_stat.txt:30`

O requisito de padrão da mensagem proposta está fechado. `padrao=fitness function` aparece uma vez e corresponde à ampliação do selo. O campo `RED=` inclui o `DictComp` isolado, embora o relato o registre verde na base. Identifique-o na mensagem como prova por mutação e qualifique o alcance da cobertura aos casos demonstrados. O corpo efetivo do commit fica [nao verificado]. `x_r_construtor.md:29` · `x_r_construtor.md:66` · `app/docs/LEIS.md:144` · `app/docs/PLANO-PADROES.md:57`

**Bloqueia 2.** Fechar a reexportação estaticamente resolvível e a tabela por `map` com apelido, com testemunhas que cobrem a chamada e a tabela nos sítios exatos. Os dois achados são do selo. O censo da cópia não mostrou leitor atual usando essas formas. Bateria L-114, DIFF sombra das empresas 2, 3 e 4 e opus final ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:286` · `app/ponto/tests/test_oraculo_r1_c33.py:535` · `app/ponto/tests/test_oraculo_r1_c33.py:699` · `app/docs/LEIS.md:154` · `x_aval_0115.txt:8`

## 11/12 07:17 · sessao 7f00a887ee41 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

c37 entregue em [app/r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:1), com **2/2 bloqueios tratados**, zero hunk de produção e sem commit. A mensagem proposta usa `padrao=fitness function`. [Mensagem de commit](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:59) [nao verificado]

- **32 REDs** contra o selo c36. Foram 11 falhas de detecção e 21 falhas no contrato documental. [Comando e saída](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:17)
- **11 mutantes** fizeram falhar os testes correspondentes. Eles retiram a descoberta ou a expansão de `import *`, `map` ou lambda direta, as chaves textuais, a avaliação no módulo de origem, o retorno do helper, a avaliação dos literais ou o `DictComp` com `zip` ativo. Os dois últimos retiram ou acrescentam um limite na docstring. [Matriz dos mutantes](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:31) [nao verificado]
- **106/106 testes locais verdes** com dublês de Django, ORM e PDF em memória. A execução direta encontrou dependências ausentes. [Execução local](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:47) [nao verificado]

Certificação do Code, veredito do opus e produção ficam [nao verificado].

## 11/12 07:16 · sessao e698c3682fbc · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: conferir todos os pedidos do ato, alinhar os sinais ao alias da gravação e fixar a revisão do RED | onde: app/ponto/tests/test_folha_online_defasagem.py:117

A revisão usa a cópia de entrada e o patch anexado. Os blobs reconstruídos em memória de `core/models.py`, `core/feriados.py` e `fechamento.py` conferem com as saídas do patch. Identidade Git dos commits e dos seus textos [nao verificado]. A gravação incremental de `r.md` ficou vedada pela regra de somente leitura. `app/core/models.py:33–43` · `app/core/feriados.py:86–99` · `app/ponto/services/fechamento.py:1536–1561`

### 1. c41 — Relavra e selos de árvore

**Bloqueio 1. A conferência pode aceitar emissão fora do recorte.** Antes, os casos liam o gravado depois do HTTP ou do `on_commit`. Agora capturam os callbacks, passam ao consumidor real os IDs novos do cadastro de 11/2026 para os colaboradores esperados e exigem zero falhas e os dois carimbos antes das asserções de valor. No wizard, os dois previstos passam de 240 para 180 minutos. Se o wizard também emitir por engano um pedido para um terceiro colaborador, o filtro já o exclui antes da comparação de conjuntos. Os dois previstos corretos fazem o teste passar e o pedido indevido fica na fila. A conferência deve comparar o conjunto de pedidos novos do ato antes de restringir o consumo aos alvos. `app/ponto/tests/test_folha_online_defasagem.py:117–133,175–189` · `app/chamados/reconciliador.py:1573–1578`

A checagem numérica cobre a rubrica escolhida no mensal, no dia e na soma do diário `motor`. Um valor errado em outra rubrica pode passar. Um pedido correto para 10/2026, sozinho, seria recusado pelo helper fixado em novembro. Os dois carimbos também podem existir sem nova lavra se a competência tiver sido entregue entre a emissão e o consumo. Esse caso é previsto pelo consumidor e reforça a necessidade de ler os valores. O TXT lê `FechamentoMensal`, o cartão lê totais de `DiaPago` e o estoque fotografa `motor` e `oraculo`. `app/ponto/tests/test_folha_online_defasagem.py:103–133` · `app/chamados/reconciliador.py:1741–1750,1764–1781` · `app/folha/export.py:808–820` · `app/relatorios/cartao_pela_celula.py:122–146` · `app/ponto/services/fechamento.py:2433–2442`

Os selos de árvore conservam as comparações exatas. A mudança retira os instrumentos do censo de produção e atualiza os caminhos usados pelo lançador da sombra. `SimpleNamespace` substitui instâncias ORM nas fotos, com os mesmos atributos lidos pelas decisões existentes. A emissão mensal passa a constar em `carimbar`, com a allowlist da porta vazia. `app/core/medida_turno_do_par.py:27` · `app/core/tests/test_medida_turno_do_par.py:444,625–632` · `app/core/tests/test_regua_pela_empresa.py:363–369,394–415` · `app/scripts/folha_c21_sessao.sh:53,74` · `app/escala/services/cadastro_tipo.py:339–368` · `app/escala/alimentacao.py:281–298,363–371` · `app/ponto/portas/celula.py:82–85,161–206,1165–1189` · `app/ponto/tests/test_chokepoint_celula_gate.py:22–23,63–85`

### 2. c42 — Trava e criação

**Sim para a trava e a escrita da linha existente.** `save` resolve o alias uma vez, abre `atomic(using=using)`, avalia o `SELECT FOR UPDATE` pelo mesmo PK e passa o mesmo alias a `super().save()`. Os imports nos dois sentidos são locais e executados em chamada, quando o modelo já está definido. A consulta fica na autoridade do calendário. O BUG 80 mantém os dois sítios declarados, dono e CRUD, e a asserção de zero ocorrências fora deles. `app/core/models.py:33–43` · `app/core/feriados.py:94–99` · `app/core/tests/test_contract_feriado.py:27–30,33–44,49–71`

**Bloqueio 2. O alias chega à trava e ao `save`, mas se perde nos sinais.** Se o PK 3 está em 07/11 no `default` e em 08/11 no alias `calendario`, um `save(using='calendario')` para 09/11 trava e escreve no alias certo. O `pre_save` pode ler 07/11 pelo roteamento de leitura. Em edição parcial, o `post_save` também relê pelo roteamento padrão. O callback de faltas registra `on_commit` sem `using`, e o emissor mensal usa o manager sem alias explícito. A promessa de que gravação e emissão permanecem juntas precisa ser limitada ao alias padrão ou sustentada de ponta a ponta. As configurações de produção da cópia declaram apenas `default`. Ocorrência com dois aliases em produção [nao verificado]. `app/core/models.py:36–43` · `app/core/feriados.py:86–99` · `app/core/signals.py:14–21,32–53` · `app/chamados/signals.py:342–355` · `app/ponto/portas/celula.py:1183–1189` · `app/config/settings/prod.py:9–18` · `app/config/settings/saas.py:83–93`

Com `pk=None`, a criação entra no `atomic` e segue direto à inserção. Um PK explícito ainda ausente, como o negativo da sonda, também deixa a consulta sem linha para travar. Para duas criações da mesma chave `(data, abrangencia, uf, municipio)`, a restrição única impede duas linhas. No formulário, o `create` perdedor pode propagar `IntegrityError`. O importador usa `get_or_create`. Execução da corrida em banco [nao verificado]. `app/core/models.py:24–28,33–43` · `app/core/migrations/0001_initial.py:52–68` · `app/core/views_config.py:39–45,82–98,126–151` · `app/ponto/tests/folha_c20_custo_e_diff.py:116–140`

### 3. RED e mutante

O teste simula **a ordem**. O `.first()` do ramo travado troca a foto de 07/11 pela de 08/11 enquanto o `atomic` dublado está aberto. Sem `select_for_update`, esse efeito fica fora da cadeia chamada e a primeira asserção de recálculo compara 07/11 com 08/11. O relato informa uma falha de asserção e zero erros para cada variante. Reexecução independente, bloqueio entre conexões e visibilidade no PostgreSQL [nao verificado]. O teste também passaria se apenas o `using` de `super().save()` fosse trocado, pois o dublê encaminha esse argumento a sinais que o ignoram. `app/ponto/tests/test_folha_online_defasagem_c10.py:15,304–353` · `app/chamados/tests/e4_apoio.py:8–20` · `app/core/signals.py:14–21,32–53`

**Bloqueio 3. O executor publicado usa a revisão errada quando chamado no HEAD informado.** Ele extrai `HEAD:app/core/models.py` e exige uma ocorrência de `.using(using).select_for_update()` para preparar o RED. No HEAD c42 informado, a ocorrência já saiu de `models.py`. O executor falha no preparo do RED, antes da asserção de datas, e para antes do mutante. A fixação é extrair `ca74f3988:app/core/models.py` para o RED e manter a fonte c42 para o mutante. A execução histórica relatada com a c41 em HEAD [nao verificado]. `app/core/models.py:33–43` · `app/core/feriados.py:94–99` · `app/ponto/tests/test_folha_online_defasagem_c10.py:304–353`

### 4. Fechados da c40 e veredito

Os fechados da c40 seguem demonstrados pelo fluxo. No terceiro `.pendente`, o EIO de `write` sobe com o caminho e o EIO de `close` como causa, tanto no callback quanto na reconciliação, com zero `replace` e zero `unlink` para o ato no preparo. Permanecem os casos de falha isolada, legado, colisão, chave única dos quatro carimbos e dry sem escrita. O patch só fixa variáveis dos dublês nesses testes. `app/ponto/management/commands/recalcular_fechamento.py:148–179,283–290,345–356,403–414` · `app/ponto/management/commands/aplicar_janela_he_total.py:114–137,177–183` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:762–771,780–806,808–1001`

Zero `except` novo que engula erro, zero fallback novo e zero juiz novo no delta de produção. No estoque, a falha técnica do oráculo sobe antes de conferir a foto e substituir linhas. A recusa de procedência segue o contrato anterior. O caso de 07/11 grava quatro horas no mensal e no `motor`, preservando o oráculo anterior. Por isso, a descrição correta é propagação de **falha técnica**, e a promessa de “duas lavras” no comentário é ampla demais. O padrão da obra segue CQRS com projeções reconstruíveis. `app/ponto/services/fechamento.py:1536–1561,2463–2485` · `app/ponto/tests/test_folha_online_defasagem_c30_estoque.py:202–247` · `app/ponto/portas/celula.py:161–206,1165–1189`

O dado fornecido registra uma falha de BUG 80 na inteira c41 e **20.072 testes, zero falhas** na c42. Os três bloqueios acima são da revisão estática. Certificação específica da bateria L-114, DIFF em sombra de 11/2026 para as empresas 2, 3 e 4, opus final e efeito em produção [nao verificado]. `app/core/tests/test_contract_feriado.py:49–64` · `app/docs/LEIS.md:154` · `x_aval_0115.txt:8`

## 11/12 06:59 · sessao 3d9112cdd670 · TOLERANCIA-SEM-LEITOR · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: refazer sobre a PAR e corrigir os contratos de pausa, C9, seleção e publicação do limite antes da L-114 | onde: app/ponto/motor_calculo_v2.py:724

Laudo c19 entregue no chat pelo teto de somente leitura. Usei a cópia para conferir o lado c18 e o `x_diff.patch` fornecido para conferir a c19. As referências aos hunks usam a numeração do lado c19. Identidade Git da candidata, gravação incremental de `r.md` e execução independente dos testes [nao verificado]. [nao verificado]

## 1. Os quatro bloqueios da c18 e os cinco itens da c19

| Bloqueio da c18 | Veredito na c19 |
|---|---|
| **1. Escopo e valoração da pausa** | **Mal fechado — B1 e B5.** O juiz da ata entrega **30 min** de janela congelada e **60 min** como metadado da ficha. O mensal continua lendo as pontas batidas e pode chegar a **0 descontado e 60 indenizados** num dia de 9 h, com ficha de 60, janela congelada de 30 e as duas luzes da pausa apagadas. A valoração continua dependendo do piso e da tolerância legados nos ramos alterados. `app/ponto/juiz_batida.py:354` · `app/ponto/motor_calculo_v2.py:724` · `app/ponto/motor_calculo_v2.py:3089` · `app/ponto/motor_calculo_v2.py:3619` |
| **2. Dia e C9 da PAR** | **Aberto — B2.** O concorrente de **61** perde para o estruturado de **270** no espelho. O mensal da cópia escreve a forma textual do relato. O selo injeta `pendencia_he`. Na virada, o selo de 12×36 ainda aceita **D/D e falta em D+1** para 19:00–23:55 e 00:10–08:00 ou 00:25–08:00. O selo D/D+1 injeta as duas fatias. A integração do escritor, do dia, da falta e do DSR continua pendente. `app/ponto/services/espelho.py:770` · `app/ponto/motor_calculo_v2.py:1811` · `app/ponto/motor_calculo_v2.py:2663` · `app/ponto/tests/test_tolerancia_c13.py:140` · `app/ponto/tests/test_tolerancia_c18.py:14` · `app/ponto/tests/test_tolerancia_c16.py:56` · `x_aval_0245.txt:1` |
| **3. Mesma seleção na folha e na grade** | **Mal fechado — B3.** As grades compartilham a consulta inicial ao pareador, com a mesma borda. A grade legada ainda posiciona por `_match_marcos` e alinha para pintar. A grade por turno pode projetar diretamente as luzes de dois turnos e volta ao pareador com uma ata reconstruída. O selo das quatro luzes fornece o mesmo retorno de `turnos_para_grade` nas duas flags. Ele prova a troca de porta, e deixa a identidade da seleção com o mensal sem prova. `app/escala/utils.py:1100` · `app/escala/utils.py:836` · `app/escala/utils.py:1889` · `app/escala/utils.py:2116` · `app/ponto/tests/test_tolerancia_c15.py:34` · `app/ponto/tests/test_tolerancia_c15.py:93` |
| **4. Selos de regra** | **Mal fechado — B4.** O par longo com `False` ganha asserção de **0 indenizado**, inclusive no calculador e na releitura sem ata. O selo novo usa um único par longo. Dois pares de 4 h em 12×36 no mesmo dia podem sair sem o marcador de zero e entregar **480 min** ao calculador, que volta ao mínimo de **60** com ficha de 60 e nenhum minuto de pausa entre os segmentos. A proteção estrutural da classe inteira continua com a cobertura reduzida da c18. `app/ponto/tests/test_tolerancia_c11.py:307` · `app/ponto/tests/test_tolerancia_c11.py:313` · `app/ponto/motor_calculo_v2.py:3075` · `app/ponto/calculador/alimentacao.py:617` · `app/ponto/calculador/regras.py:845` · `app/ponto/calculador/nucleo.py:147` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:87` |

| Item pedido | Veredito e caso concreto |
|---|---|
| **1. Ata 30/60** | **Fechado na ata.** E08:00/S17:00 aparece com **30 de desconto e 60 de ficha**, ou **30 e 0** sem ficha. A pausa completa de 20 mais a janela sem batida de 30 dá **50**. **B1 permanece no mensal.** Quando a primeira janela fica sem uma das pontas, o consumidor exige `inicio` e `fim` antes de abrir `pausas`. Pode descartar inclusive os **20 batidos da segunda janela**. `app/ponto/juiz_batida.py:354` · `app/ponto/tests/test_tolerancia_c18.py:64` · `app/ponto/tests/test_tolerancia_c18.py:80` · `app/ponto/motor_calculo_v2.py:724` · `app/ponto/motor_calculo_v2.py:748` |
| **2. C9 vence `ja_marcadas`** | **Fechado no espelho.** Com saída da grade às 20:01, marco 19:00 e C9 de 270 às 23:30, o espelho publica **270** e limpa o riscado de **61** da lâmpada divergente. O calendário ainda obtém sua ponta pela grade. Se o recorte efetivo confirmar a ponta de 20:01, o calendário pode exibir **61** enquanto PDF e espelho publicam **270**. Isso mantém **B2** na integração dos leitores. `app/ponto/janela_he.py:353` · `app/ponto/services/espelho.py:770` · `app/ponto/tests/test_tolerancia_c13.py:150` · `app/colaboradores/services/calendario.py:513` · `app/colaboradores/services/calendario.py:748` |
| **3. Uma porta e sem repintura** | **Mal fechado — B3.** A consulta inicial única e a supressão da repintura da ata sem seleção estão feitas. **08:04 fica `None` e 17:00 lavrado fica `ok`** no selo. A diferença restante é o ocupante exibido. Com duas jornadas e uma saída publicada às **23:30** para o marco **19:00**, a projeção por turno pode ocupar o marco pelo par publicado. O alinhamento posicional do legado, com raio de 90 min, exclui essa marca se ela estiver fora do envelope. `app/escala/services/leitor_celula.py:552` · `app/ponto/tests/test_tolerancia_c13.py:157` · `app/escala/utils.py:648` · `app/escala/utils.py:695` · `app/escala/utils.py:836` · `app/escala/utils.py:1897` |
| **4. `False` e limite explícito** | **Mal fechado — B4.** Os dois leitores mensais deixam de usar `Ellipsis → previsto`. O Comercial de virada mantém **660 previstos, limite 480, HE 120+10 ou 100+0**. A publicação genérica, porém, carimba o previsto cru para o Partido. Em modo `legais`, com **540 previstos**, o mensal do Partido usa **480** e o mapa novo publica **540**. O selo do Partido exige **60 HE** nesse caso, sem verificar o mapa entregue aos leitores. `app/ponto/calculador/alimentacao.py:616` · `app/ponto/calculador/periodo.py:631` · `app/ponto/motor_calculo_v2.py:1414` · `app/ponto/motor_calculo_v2.py:3024` · `app/ponto/motor_calculo_v2.py:3451` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:87` · `app/ponto/tests/test_tolerancia_c18.py:176` · `app/docs/PROMPTS.md:3160` |
| **5. Valoração com a INTERVALO e 480 preservado** | **Mal fechado — B5.** O Partido volta a consultar `_t_saida.data_turno`. Com gap de 30 e agregado fixo em D+1, o controle espera **30 indenizados** se o turno diz D e **0** se diz D+1. O corte **480** está preservado. A candidata ainda toma novas decisões de indenização em `regras.do_dia` e `reler`, e mantém a valoração legada nos demais ramos alterados. O caso **20/10** continua devido à INTERVALO, como detalhado abaixo. `app/ponto/motor_calculo_v2.py:3335` · `app/ponto/tests/test_tolerancia_c17.py:79` · `app/ponto/calculador/regras.py:845` · `app/ponto/calculador/periodo.py:797` · `app/docs/PROMPTS.md:3160` · `x_aval_0115.txt:5` · `x_aval_0245.txt:1` |

## 2. As 18 falhas relatadas

- **A leitura sustenta a origem na c18.** `test_grade_de_pausas_dentro_do_par` tem **8 casos × 2 motores** e `test_pausa_colada_na_entrada_efetiva_e_a_mesma_do_motor` tem **2 motores**. Ambos chamam `calcular_periodo` sem `dia_jornada` e sem mapa do juiz. O mapa preenchido depois, no `ResultadoMes`, serve ao leitor e chega tarde para a indenização do par. A primeira comparação numérica do motor espera indenização positiva nos 18 casos. No exemplo da pausa cruzando o marco, espera **40** e o motor sem dia conserva **0**, com causa. A c19 manteve essas asserções e a falta do dia na chamada. Acrescentou limites aos dublês dos leitores. Saída individual das duas execuções e identidade das 18 mensagens de falha [nao verificado]. `app/ponto/tests/test_ramo2b_c2h_saida.py:63` · `app/ponto/tests/test_ramo2b_c2h_saida.py:95` · `app/ponto/tests/test_ramo2b_c2h_saida.py:137` · `app/ponto/tests/test_ramo2b_c2h_saida.py:146` · `app/ponto/tests/test_ramo2b_c2h_saida.py:258` · `app/ponto/tests/test_ramo2b_c2h_saida.py:271` · `app/ponto/motor_calculo_v2.py:1049` · `x_aval_2130.txt:1`
- **São selos de recorte da RAMO2-B com alimentação incompleta.** O comportamento sem dia está de acordo com a exigência de declarar a pendência. Essas falhas, por si, deixam sem prova a regra de recorte e indenização com dia fornecido. O relato de **92 verdes**, **1 falha esperada** e **13 métodos interrompidos por ORM** fica [nao verificado]. `app/ponto/tests/test_ramo2b_c2h_saida.py:60` · `app/ponto/tests/test_ramo2b_c2h_saida.py:262` · `app/ponto/tests/test_tolerancia_c16.py:44` · `x_aval_2130.txt:1`

## 3. `expectedFailure` e deleções

- **O 20/10 é da INTERVALO.** O teste injeta os dois dias diretamente. Em D, **30 cadastrados − 20 gozados = 10**, com a flag habilitada. Em D+1, **60 − 20 = 40**. A c19 manteve as duas expectativas e inverteu sua ordem. O decorador envolve o método inteiro e também aceita falha do controle **20/40** ou exceção no preparo. Esse controle perdeu capacidade de reprovar a candidata. É o único `expectedFailure` novo no delta fornecido. O delta tem zero `skip` novos e zero métodos de teste excluídos. `app/ponto/tests/test_tolerancia_c11.py:17` · `app/ponto/tests/test_tolerancia_c11.py:38` · `app/ponto/tests/test_tolerancia_c11.py:68` · `x_aval_0115.txt:3` · `x_aval_0245.txt:1` · `x_diff.patch:1`
- **Expectativas trocadas.** C9 com `ja_marcadas` passa de `[]` à ponta estruturada pela L-002/L-097. Pausa incompleta passa de **60/0** para **30/30** de desconto, com e sem ficha, pela L-020/L-032. O Partido mantém **0/30**, com a variável do experimento passando do dia do agregado ao dia do turno, pela L-085 e pelo aval da PAR. O teste das duas grades conserva as quatro expectativas de status ausente e passa a diferenciar os retornos com e sem corte. Os demais ajustes de limite nos dublês são de alimentação, com as asserções numéricas preservadas. `app/ponto/tests/test_tolerancia_c18.py:43` · `app/ponto/tests/test_tolerancia_c18.py:64` · `app/ponto/tests/test_tolerancia_c17.py:79` · `app/ponto/tests/test_tolerancia_c15.py:89` · `app/ponto/tests/test_ramo2b_c2h_saida.py:94` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:115` · `app/docs/LEIS.md:117`
- **Deleções acumuladas.** A identificação de cada asserção removida em F0 e no contrato de data exige o diff integral contra a merge-base. O stat dá o saldo, e o laudo anterior registra a redução da guarda estrutural. Revisão integral dessas deleções [nao verificado]. `app/ponto/tests/test_f0_conformidade.py:12` · `app/ponto/tests/test_contract_no_batida_date.py:449` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:87`

## 4. Exceções e defaults

- **Zero `except` novos de produção e zero fallback civil adicionado no delta.** O Partido agora marca `INTERVALO_SEM_DIA` se o juiz do turno usado no gap vier sem data. O novo `KeyError` por falta do limite em `rubricas_por_dia` pode cair no `except Exception` já existente do fechamento, que registra a falha e deixa de fazer aquela lavratura `oraculo`. A composição preserva o mapa de dia por período e filtra o mapa de limite pelos dias da fatia. Se um período sobreviver com dia sem limite composto, o calculador pode perder a lavratura mesmo com trabalho presente. Ocorrência no lote [nao verificado]. `app/ponto/motor_calculo_v2.py:3335` · `app/ponto/calculador/alimentacao.py:616` · `app/ponto/calculador/periodo.py:631` · `app/ponto/services/fechamento.py:437` · `app/ponto/services/fechamento.py:1503` · `app/ponto/services/fechamento.py:1532`
- **`Ellipsis` saiu dos dois leitores mensais e da chamada normal de `grade_da_celula`.** Continua aceito nas portas diretas `do_dia`, `excesso_do_dia` e `_celulas_da_ata`. O delta acrescenta `pausa_fixa_zero=False` como estado padrão e os leitores usam `False` quando o campo está ausente. No controle longo com ata, DNA ausente ou nulo conserva a causa. Sem ata, a causa continua se perdendo antes de `periodos_do_dia`, e o par longo pode voltar ao mínimo legado de 60. Com ata e sem ficha, a guarda antiga responde `(0, 'sem cadastro')` antes de testar o modo. É uma lacuna herdada, distinta do zero afirmado novo. `app/escala/services/leitor_celula.py:154` · `app/escala/services/leitor_celula.py:552` · `app/ponto/calculador/regras.py:679` · `app/ponto/calculador/periodo.py:384` · `app/ponto/motor_calculo_v2.py:251` · `app/ponto/motor_calculo_v2.py:2056` · `app/ponto/juiz_batida.py:374` · `app/ponto/tests/test_tolerancia_c11.py:281` · `x_lei_0120_r.md:7`
- **O crédito de HE dependente da pausa conserva o corte existente.** `limite + min(suprimido, descontado)` dá **30/10/0 HE** para descontos conhecidos **0/20/60** no selo. `None` dá `HE_SEM_DESCONTO` no motor. Isso preserva a diferença entre ausência e zero. O bloqueio de valoração é o uso remanescente do mínimo e da tolerância para decidir quanto indenizar, inclusive sem leitura da flag nesses ramos. `app/ponto/motor_calculo_v2.py:912` · `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/motor_calculo_v2.py:3076` · `app/ponto/tests/test_tolerancia_c17.py:58` · `x_aval_0115.txt:3` · `x_aval_2130.txt:1`

## 5. Escopo dos hunks

| Obra | Hunks de produção |
|---|---|
| **INTERVALO** | Leitura de janelas congeladas e soma de pausa batida com pré-assinalada em `app/ponto/juiz_batida.py:174` e `app/ponto/juiz_batida.py:354`. Propagação de zero em `app/ponto/calculador/alimentacao.py:604`. Escrita de indenização em `app/ponto/calculador/regras.py:845` e `app/ponto/calculador/periodo.py:797`. No motor, campo de período, leitura de DNA, supressão em 12×36 e Comercial e gap do Partido em `app/ponto/motor_calculo_v2.py:251`, `app/ponto/motor_calculo_v2.py:2048`, `app/ponto/motor_calculo_v2.py:3075`, `app/ponto/motor_calculo_v2.py:3089`, `app/ponto/motor_calculo_v2.py:3335`, `app/ponto/motor_calculo_v2.py:3606` e `app/ponto/motor_calculo_v2.py:3619`. |
| **PAR** | Dia do turno usado no gap em `app/ponto/motor_calculo_v2.py:3335`. Consumo de pontas e precedência de C9 em `app/ponto/janela_he.py:313`, `app/ponto/janela_he.py:353` e `app/ponto/services/espelho.py:770`. Os hunks de grade que mudam o universo de turnos, a reserva intermitente e a alimentação com ata reconstruída ficam em `app/escala/utils.py:1100`, `app/escala/utils.py:1120`, `app/escala/utils.py:1644`, `app/escala/utils.py:1657`, `app/escala/utils.py:1707` e `app/escala/utils.py:2116`. |
| **TOLERÂNCIA** | Leitura da seleção da ata em `app/escala/services/leitor_celula.py:552`. Consumo obrigatório do limite em `app/ponto/calculador/alimentacao.py:616`, `app/ponto/calculador/periodo.py:631` e `app/ponto/calculador/periodo.py:890`. No motor, definição do limite-base, publicação mensal e consumo pelo Comercial em `app/ponto/motor_calculo_v2.py:1414`, `app/ponto/motor_calculo_v2.py:3024` e `app/ponto/motor_calculo_v2.py:3751`. |

O delta reutiliza o pareador e deixa `GUARDA_COMPETENCIA` fora dos hunks. O aval libera o motor dentro do escopo de cada obra. O escritor único de `PeriodoCalculo.c9` e a ordem efetiva de integração e pouso [nao verificado]. `app/ponto/turnos.py:3379` · `x_diff.patch:1` · `x_aval_2130.txt:1` · `x_aval_0245.txt:1`

## 6. Quem mais lê fora do delta

| Leitor | Efeito demonstrável pelo código |
|---|---|
| **Cadastro × Realidade** | Subtrai `intervalo.minutos` diretamente. No exemplo E08:00/S17:00, **480 → 510 min** quando a janela congelada vale 30 e a ficha vale 60. `app/escala/services/cadastro_realidade.py:300` · `app/escala/services/cadastro_realidade.py:303` · `app/ponto/tests/test_tolerancia_c18.py:116` |
| **Calendário, cartório e reconciliação** | O calendário recebe a lâmpada de 08:04 sem status derivado. Continua montando o tooltip de HE pela grade e pelo recorte. Cartório e `reconciliar_grade` chamam o builder e recebem as mudanças de ocupação e status quando as flags divergem. Total de minutos lavrados que muda por essa via [nao verificado]. `app/colaboradores/services/calendario.py:466` · `app/colaboradores/services/calendario.py:513` · `app/colaboradores/services/calendario.py:748` · `app/ponto/services/cartorio.py:1306` · `app/ponto/management/commands/reconciliar_grade.py:118` |
| **Fechamento e DIFF do calculador** | Ambos chamam `rubricas_por_dia`. Recebem o zero de indenização do caso coberto, a divergência do limite do Partido quando houver seleção para calcular e o erro se a publicação faltar. O fechamento usa essa saída na lavratura `oraculo`. Chamador de produção de `reler` além dos testes [nao verificado]. `app/ponto/services/fechamento.py:1503` · `app/ponto/services/fechamento.py:1523` · `app/ponto/management/commands/diff_calculador.py:416` |
| **PDF, Gestão e portão** | Leem a ponta publicada pelo espelho. Para o mesmo dia com C9 estruturado no caso do selo, recebem **270 em lugar de 61**. A lavratura da Gestão soma as pontas e o portão usa esse total na conferência. A decisão efetiva de reter o colaborador e o PDF renderizado [nao verificado]. `app/relatorios/pdf_espelho.py:628` · `app/ponto/services/he_pendente_lavrado.py:58` · `app/ponto/services/he_pendente_lavrado.py:110` · `app/folha/porta_export.py:190` |
| **TXT e furo só de pausa** | O TXT lê HE e intrajornada do **fechamento mensal**. Assim, um caso mensal que passe de 60 para 0 indenizados perde a linha de intrajornada se essa era toda a rubrica. A mudança de `intervalo.minutos` na ata não faz isso por si só. O teste do furo só de pausa continua sustentado pelos papéis e pelas luzes apagadas. Os percentuais do export leem minutos lavrados da grade. Mudança efetiva de linhas, retenção e valores no TXT [nao verificado]. `app/folha/export.py:338` · `app/folha/export.py:455` · `app/folha/export.py:462` · `app/folha/export.py:831` · `app/folha/export.py:1217` · `app/folha/export.py:1272` · `app/docs/LEIS.md:81` |

O pré-DIFF raspado registra **611 comparados**, deriva zero em atraso, saída antecipada, HE e falta, **+7 turnos abertos** atribuídos ao gravado anterior e **11 desligados** excluídos pelo filtro. Bateria integrada L-114 após a PAR, DIFF de impacto da c19 na competência 11 das empresas 2, 3 e 4, e opus final [nao verificado]. `x_aval_0215.txt:1` · `x_aval_0245.txt:1` · `x_aval_2130.txt:1` · `app/docs/LEIS.md:154`

## 11/12 06:59 · sessao ef4f13b28a73 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A c42 move a trava de `Feriado.save` para `core.feriados`. A consulta trava o mesmo PK, no mesmo alias e dentro da transação do `save`, antes de o `pre_save` ler a versão anterior. O selo BUG 80 passou com a allowlist vazia. [core/feriados.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/core/feriados.py:94) · [core/models.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/core/models.py:33) · [selo BUG 80](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/core/tests/test_contract_feriado.py:49) [nao verificado]

**RED e mutante.** A localização do teste de corrida anterior ficou [nao verificado]. Acrescentei um teste determinístico sem banco. Com a cura, ele passou. Ao retirar apenas `select_for_update()` em memória, ele falhou pelo mesmo motivo do RED sobre a c41 sem trava: o recálculo recebeu 07/11 como data anterior, quando deveria receber 08/11. [Teste de corrida](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/ponto/tests/test_folha_online_defasagem_c10.py:304) · [Comandos e resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:14) [nao verificado]

Passaram 123 testes sem banco, 12 testes estruturais e o Ruff 0.17.4 nos arquivos tocados. O ambiente local falhou ao importar Django. O selo integral, a integração com PostgreSQL e o Ruff 0.16.4 ficam [nao verificado]. [Bateria](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:74) [nao verificado]

O relato com a mensagem de commit está em [bin/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/bin/r.md:1), com cópia idêntica em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:1). [nao verificado]

## 11/12 06:53 · sessao 46b68308a8c2 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

Entreguei a c19 na cópia, sem commit. Os cinco itens têm correção local registrada, com **11 testes vermelhos na c18** e **13 mutantes derrubados por asserção**. O `r.md` traz os comandos, as saídas e a mensagem de commit. [r.md](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:1) [nao verificado]

Os mutantes repuseram o desconto da ficha vigente, a precedência ou duplicação da ponta da grade, o riscado de 61 min, a seleção sem corte, a pintura por delta, a indenização no zero declarado, o retorno ao previsto sem limite publicado, a data do agregado no Partido e a perda da causa de HE. [Mutantes executados](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:53) [nao verificado]

O recorte ampliado teve **92 verdes de 108**, com dois métodos já vermelhos na c18, 13 interrompidos por dependências do ambiente e um `expectedFailure` da INTERVALO. Esse selo preserva a expectativa **20/10** e mede **20/40** na cópia. [Resultados locais](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:51) · [Selo da virada](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/ponto/tests/test_tolerancia_c11.py:38)

Integração sobre a PAR, bateria L-114, DIFF de impacto e opus final [nao verificado]. [Aceite pendente](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:73)

## 11/12 06:47 · sessao e1df88e1fe1a · - · - · origem=Ronald (tmux)

Revisei a valoração e rodei as provas em memória. A ata e Cadastro × Realidade passaram de 60 para 30 min de desconto e de 480 para 510 min líquidos, respectivamente. A pausa da virada permaneceu `expectedFailure`, com 20/40 medidos ante 20/10 esperados pela INTERVALO. [juiz_batida.py](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/ponto/juiz_batida.py:368) · [cadastro_realidade.py](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/escala/services/cadastro_realidade.py:303) · [test_tolerancia_c11.py](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/ponto/tests/test_tolerancia_c11.py:38) [nao verificado]

Enviei ao agente principal as saídas dos REDs e dos dez mutantes, os comandos de reprodução e o diagnóstico dos fixtures legados sem publicação do limite. A certificação integrada e o DIFF de impacto estão [nao verificado].

## 11/12 06:42 · sessao 1da9068b5c9e · - · - · origem=Ronald (tmux)

Confirmei os dois REDs do item 4 com `PYTHONDONTWRITEBYTECODE=1 python3 -`, usando `unittest` e dublês em memória.

- `intervalo_livre=False` sem janela congelada retornou **60 indenizados** em ambos os motores, contra os **0** exigidos para 07:00–19:00. `app/ponto/tests/test_tolerancia_c11.py:279`
- A chave ausente em `limites_he_por_dia` produziu quatro falhas `KeyError not raised`, no calculador e na releitura para as chegadas 19:50 e 20:20. Os controles com limite publicado passaram nas asserções de 480 e nas faixas de HE. `app/ponto/tests/test_tolerancia_c18.py:133`
- A publicação atual do mapa vem apenas dos períodos normais no Comercial. A leitura estrita exige cobrir também o universo de dias visitados pelos consumidores, ou publicar causa para limite ausente. `app/ponto/motor_calculo_v2.py:3710` · `app/ponto/calculador/alimentacao.py:539` · `app/ponto/calculador/periodo.py:864`

## 11/12 06:40 · sessao e0bd5ccf09b4 · - · - · origem=Ronald (tmux)

A grade legada pode usar `turnos_para_grade` com o mesmo início, o mesmo mapa de atas com `janela_com_pad` e o mesmo corte da carga que a grade por turno. A segunda consulta da grade por turno, feita com a ata recém-montada, alimenta o realizado e deve ser preservada. `app/escala/utils.py:1115` · `app/escala/utils.py:1637` · `app/escala/utils.py:2090` · `app/ponto/turnos.py:3224` · `app/ponto/turnos.py:3379`

Calendário e exportação compartilham `grade_da_celula`. Quando a seleção mensal está ausente, esse leitor deve deixar o status ausente e conservar os status lavrados. O selo de paridade pode alimentar um turno fechado em `carga.turnos` e dois em `turnos_para_grade`, exigindo que ambas as flags publiquem as quatro marcas sem perdão. `app/colaboradores/services/calendario.py:466` · `app/folha/export.py:338` · `app/escala/services/leitor_celula.py:188` · `app/escala/services/leitor_celula.py:550` · `app/ponto/tests/test_tolerancia_c15.py:36`

## 11/12 06:38 · sessao 3b4726db1254 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Entreguei a c41 sem commit. Confirmei localmente a cura de **9 das 18 falhas**. O recorte local fechou com **239/239 testes verdes, 9 REDs reproduzidos e 7 mutantes detectados**. A mensagem de commit e a classificação das 18 falhas estão no relato. [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:1) [nao verificado]

Os mutantes voltam à trava de feriado com raiz opaca, recriam `CelulaDia` nas duas previsões, retiram a emissão mensal de `carimbar`, recolocam o `raise` dentro do tratamento do oráculo, suprimem a propagação no estoque ou deixam o dublê de feriado apenas em `sys.modules`. [Mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:36)

As outras **9 falhas** receberam a correção nos testes para consumir a fila do ato e conferir os dois carimbos antes de ler o gravado. A execução da classe com os módulos vizinhos e a suíte inteira ficam **[nao verificado]**. O ambiente local falhou no import de `django.contrib`. [Cura nos testes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/ponto/tests/test_folha_online_defasagem.py:117) · [Bateria pendente](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:54) [nao verificado]

## 11/12 06:31 · sessao 734b9517589f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: devolver c49 ao construtor e repetir a verificacao antes da bateria L-114 | onde: app/escala/models.py:1184

Os quatro bloqueios são o recorte de valoração ainda alterado, a publicação de intra sem pausa julgada, a substituição do DNA pelo template e a perda de cobertura nos testes. As figuras de B4 voltaram. [c49:app/ponto/motor_calculo_v2.py:3290] [c49:app/ponto/motor_calculo_v2.py:3322] [c49:app/ponto/motor_calculo_v2.py:2122] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:18] [nao verificado]

O `r.md` fica na conversa, conforme a restrição de somente leitura. Os dez blobs de origem da cópia coincidem com os índices do patch. As referências `c49:` usam as linhas do patch e do recorte anexado. O SHA de `cdcc90dfe`, o blob integral de `0cf69a849`, as execuções, o banco, os logs e os efeitos em produção ficam [nao verificado]. [x_diff.patch:1] [x_r_construtor.md:1]

## 1. B1 — bloqueia. O recorte ainda muda além dos argumentos

O trecho de subtração, tolerância, escrita e alerta aparece preservado no recorte. Antes dele, a c49 muda quais períodos chegam ao laço, quais vãos entram na conta e quando o resultado recebe veredito. No 12×36, a guarda de dia aberto também muda o desconto. Igualdade byte a byte do restante [nao verificado]. [0cf69a849:app/ponto/motor_calculo_v2.py:3262] [c49:app/ponto/motor_calculo_v2.py:3094] [c49:app/ponto/motor_calculo_v2.py:3310] [c49:app/ponto/motor_calculo_v2.py:3333]

Estas são as linhas divergentes no recorte fornecido de `app/ponto/motor_calculo_v2.py`. [x_r_construtor.md:1]

| Linhas c49 | O que difere de `0cf69a849` |
|---|---|
| `990–992`, `2573`, `2703` | Estado dos fechos, conjunto de dias abertos e seleção do template efetivo. [c49:app/ponto/motor_calculo_v2.py:990] [c49:app/ponto/motor_calculo_v2.py:2573] [c49:app/ponto/motor_calculo_v2.py:2703] |
| `2119–2123` | Import, linha em branco, conversão do argumento em data, leitura do template por dia e retorno. A base retornava `max(self.intrajornada_cadastrada, piso)`. Muda a fonte do cadastrado. [0cf69a849:app/ponto/motor_calculo_v2.py:2084] [c49:app/ponto/motor_calculo_v2.py:2119] |
| `2524–2546` | Lote e fecho diferido, com `try/finally`, dia julgado para intra e dia do recorte para o fecho. [c49:app/ponto/motor_calculo_v2.py:2524] |
| `3084`, `3094–3095`, `3102–3103` | Marcador de ausência de dia, condição de dia aberto, guarda de dia julgado e argumento do mínimo no 12×36. [c49:app/ponto/motor_calculo_v2.py:3084] [c49:app/ponto/motor_calculo_v2.py:3094] [c49:app/ponto/motor_calculo_v2.py:3102] |
| `3261`, `3263–3264`, `3266–3269` | Sai a segunda chamada ao juiz. O índice passa de instante e tipo gravado para dia e instante. Entram as pontas posicionais já publicadas. [0cf69a849:app/ponto/motor_calculo_v2.py:3231] [c49:app/ponto/motor_calculo_v2.py:3261] |
| `3288–3292`, `3294` | Comentários, união dos períodos comuns com FT, novo conjunto de dias e nova lista para a seleção. [c49:app/ponto/motor_calculo_v2.py:3288] |
| `3310–3312`, `3315–3324`, `3332` | Exigência de mesmo dia julgado, ramos para vão posicional ou mesmo turno, marcação de veredito, lista usada para medir o gozo e argumento do mínimo. [c49:app/ponto/motor_calculo_v2.py:3310] [c49:app/ponto/motor_calculo_v2.py:3315] [c49:app/ponto/motor_calculo_v2.py:3332] |
| `3576`, `3600`, `3602` | Marcador, guarda de dia e argumento do mínimo no Comercial. [c49:app/ponto/motor_calculo_v2.py:3576] [c49:app/ponto/motor_calculo_v2.py:3600] |

Há lastro para transportar as pontas posicionais da L-115, levar o K1 de FT ao mesmo cálculo e conservar os **240 min** já fechados de `08E 10S 11E 13S 14E 17E`. Isso não dá lastro para o motor decidir que todo vão entre pontas do mesmo turno teve zero gozo. O teste novo exige exatamente essa decisão, com **60 min** indenizados entre `12S` e `12:20E` sem marca de pausa. A valoração pertence à INTERVALO. [app/docs/LEIS.md:153] [app/docs/PROMPTS.md:3016] [app/ponto/tests/test_par_pelo_turno_c41.py:82] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:12] [x_aval.txt:3] [nao verificado]

## 2. B2 — fecha o par único e deixa um contraexemplo

No Partido **08:00–20:00** de um só bloco, tanto o override fixo sem pausa quanto a célula fixa sem marcos deixam **720 trabalhados** e o mapa de intra julgada vazio. O `None` do período significa ausência de veredito. A L-020 sustenta o que a célula declarou, a L-033 mantém pagável o dia com as duas bordas e só a pausa faltante, e o corte do miolo preserva a pergunta quando falta uma ponta da pausa. Se estiver provado que as 12 h foram corridas, o piso geral é **60 min**, salvo regra coletiva aplicável. A guarda de um bloco, sozinha, não decide essa quantia. [c49:app/ponto/motor_calculo_v2.py:3298] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:34] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [app/ponto/calculador/alimentacao.py:102] [app/docs/LEIS.md:71] [app/docs/LEIS.md:81] [app/docs/CORTES.md:424] [app/escala/models.py:6]

Com **dois blocos do mesmo turno e nenhuma pausa marcada**, a c49 escreve `intra_sem_veredito=False` antes de procurar a pausa e usa `0.0` quando a procura falha. O RED novo exige `[0,60]` nessa figura. Com dois blocos de 50 min e cadastro fixo sem pausa, o mesmo caminho publicaria `{DIA: (0,0)}`, por leitura do código, pois o mínimo seria zero. O c32 deixou de exercitar o vão não marcado no **mesmo turno** ao trocar essa fixture por dois turnos separados. [c49:app/ponto/motor_calculo_v2.py:3315] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:12] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:363] [app/ponto/calculador/alimentacao.py:109] [app/escala/models.py:17]

A correção da dobra é mais estreita. Com **720 min de dobra já publicados**, `do_dia` volta a devolver **12 h** em feriado e conserva a intra em `nao_decide`. Sem dobra publicada, com **720 trabalhados, 660 previstos e 60 cadastrados**, o mesmo leitor ainda põe o excedente em `nao_decide` pela ausência de intra. A prova nova cobre a dobra, a suspensão expressa e os controles de FT. HE comum autorizada, lavra e TXT nesse caso ficam [nao verificado]. [c49:app/ponto/calculador/regras.py:800] [c49:app/ponto/calculador/regras.py:855] [app/ponto/calculador/regras.py:715] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:84] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:214] [nao verificado]

## 3. B3 — bloqueia. Os 135 min vêm do template vivo

No caso `08E 12S 20S`, a célula congela a pausa **12:00–13:00** e o template diz **12:00–14:15**. A ata monta os marcos com o DNA, mas atribui à pausa incompleta os **135 min** do template. A c49 retira o argumento que dava acesso à pausa congelada no leitor e faz o mínimo do motor consultar o mesmo template. A data do turno está julgada. O erro é **qual cadastro responde à duração**. [app/ponto/juiz_batida.py:237] [app/ponto/juiz_batida.py:361] [app/ponto/juiz_batida.py:384] [c49:app/ponto/juiz_batida.py:113] [c49:app/ponto/motor_calculo_v2.py:2122] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:53]

Pela L-020 e pelo leitor do vínculo, o devido declarado nessa figura vem dos **60 min congelados**. Uma ponta apagada gera uma pergunta. Resposta validada materializa a pausa. Sem resposta ou com recusa, aplica-se o suprimido pelo art. 71 §4 e pelo corte do miolo. A c49 prova igualdade em **135**, sem conferir o resultado monetário do mês nem a resolução da pergunta. Já a remoção de `date.today()` na leitura sem dia tem lastro próprio no leitor dos campos padrão. [app/docs/LEIS.md:71] [app/escala/models.py:1177] [app/docs/CORTES.md:424] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:73] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:97] [app/escala/models.py:262]

## 4. B4 — figuras restauradas por leitura

- **K1:** o ORM volta a usar `{'dna_versao': 1}` e o teste em memória cobre a célula histórica e a ausência de célula. A conta bate o K1 escrito. **240 + 230 = 470 trabalhados**, **60 − 30 = 30 de intra** e **470 − 30 = 440 de dobra**. O corte sustenta esse caso histórico específico. Verde em ORM, lavras e TXT [nao verificado]. [app/docs/PROMPTS.md:3016] [app/docs/BACKLOG.md:2337] [app/ponto/services/dia_pago.py:139] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:18] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:443] [app/ponto/tests/test_feriado_um_juiz_porta.py:72] [nao verificado]
- **Controles anteriores:** o Partido com gozos de **20 e 60** mantém os blocos **120/220/300** e saldos `[0,40,0]`. Os contínuos com dois blocos brutos de **300/300** conservam `[0,0]`. A figura adicional com o primeiro bloco longo conserva `[70,0]` como testemunha da régua legada. O vão marcado de **2 min** mantém o controle de **0 de gozo e 60 indenizados**. [c49:app/ponto/tests/test_par_pelo_turno_c44.py:272] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:365] [app/ponto/tests/test_par_pelo_turno_c44.py:338] [app/ponto/tests/test_par_pelo_turno_c38.py:185] [app/ponto/turnos.py:575]

## 5. Placar — bloqueia. São 42 fora do verde [nao verificado]

O relato dá **175 verdes + 37 falhas ou erros + 5 falhas esperadas = 217**. A tabela atribui à c47 **171/208**, com 37 falhas ou erros, e o laudo anterior cita **154/185** para a c48 em outra seleção. A tabela contém erros de importação e dublês, mas também **HE noturna 0 ante 40** e divergências de saída e rubrica. Há dublês cujo erro mudou de atributo. Identidade por método e subcaso, causa exclusivamente ambiental e ausência de regressão [nao verificado]. [x_r_construtor.md:1] [x_verif_anterior_r.md:53] [app/ponto/tests/test_ramo2b_c2l_red_motor.py:161] [app/ponto/tests/test_ramo2b_c2u_escopo.py:34]

O patch mostra **zero `skip` novos e zero perdas de casos inteiros**, com renomes e extração do auxiliar K1. Mostra também cinco `expectedFailure`, retirada de asserções de valor no c44 e troca de topologia no c32. A comparação de deleções acumuladas desde a merge-base fica [nao verificado]. [x_diff.patch:1] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:363] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:262] [x_stat.txt:38]

| Falha esperada | Dono e lastro |
|---|---|
| **c30, override sem batida** | INTERVALO. O gabarito voltou a `746/0/60`, com `746/0/90` relatado. Para 90 pré-assinalados, o contrato dá **656/90/0**. O 60 é histórico. [c49:app/ponto/tests/test_par_pelo_turno_c30.py:81] [app/docs/BACKLOG.md:2863] |
| **c32, Comercial nas duas flags** | INTERVALO. Mudou para `600/0/60`, com `600/0/90` relatado. Para o ramo pré-assinalado de 90, o contrato dá **510/90/0**. O mesmo 60 nas duas flags fica sem lastro. [c49:app/ponto/tests/test_par_pelo_turno_c32.py:322] [app/docs/LEIS.md:79] [app/docs/BACKLOG.md:2863] [x_aval.txt:8] |
| **c38, dois vãos de 5 min** | INTERVALO. Os dois vãos marcados dão zero gozo pelo piso. Com uma só obrigação de 60, há lastro para **60 no total**, em vez de 120. A colocação exclusiva no último bloco em `[0,0,60]` fica [nao verificado]. [c49:app/ponto/tests/test_par_pelo_turno_c38.py:131] [app/ponto/turnos.py:575] [app/escala/models.py:6] |
| **c44, pausa que cruza a base** | INTERVALO para o saldo. Os **10 min** de gozo dentro da base têm lastro nas pontas `14:50–15:20`, cortadas às `15:00`. O `[0,30]` agrega também o vão entre blocos, e seu lastro pela regra fica [nao verificado]. O decorador também cobre as asserções de pontas, trabalhado e base. [c49:app/ponto/tests/test_par_pelo_turno_c44.py:312] [app/docs/PROMPTS.md:3071] |
| **c44, DNA histórico sem modo** | INTERVALO para o valor da pausa. A distinção entre modo desconhecido e zero declarado já tem lastro na L-020 e no O62. A marca transforma em falha esperada o contraexemplo em que o motor publica **135** apesar dessa distinção. É o mesmo problema de autoridade de B3. [c49:app/ponto/tests/test_par_pelo_turno_c44.py:214] [app/docs/LEIS.md:71] [app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119] |

## 6. Fechados da c48 e edições dos testes [nao verificado]

- **c30 e c32.** Os gabaritos pré-assinalados continuam históricos. Em c32, trocar `valores[...]` por `valores.get(...)` ainda falha se sumir a rubrica positiva. Já o novo controle sem cadastro unifica `08–12` e `08–13` em `None`, perdendo a distinção anterior, e a troca para dois turnos retira a figura adversarial de B2. [c49:app/ponto/tests/test_par_pelo_turno_c30.py:81] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:248] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:252] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:363]
- **c38 e c39.** c38 conserva `3000/360` no acumulado semanal legado e altera só o estado de intra de `False` para `None` nessa figura. c39 acrescenta a conferência de feriado em D. Preservado o piso de 60 da figura, os **20 de gozo** deixam **40 de intra**, e **430 − 40 = 390 de dobra** em D. O controle anterior de dia aberto continua exigindo **280/20 contra 300/0**. [c49:app/ponto/tests/test_par_pelo_turno_c38.py:116] [c49:app/ponto/tests/test_par_pelo_turno_c39.py:98] [app/ponto/tests/test_par_pelo_turno_c39.py:69] [app/docs/LEIS.md:117] [app/docs/CORTES.md:658]
- **c44.** Retirar `140` no Partido com pausas declaradas de **30 e 60**, ambas com **20** de gozo, corrige a pretensão de gabarito da PAR. Pela regra entregue à INTERVALO, o déficit é **10 + 40 = 50**. A edição também para de vigiar valores, desconto no teste posicional e parte do estado publicado no caso da célula fixa. São perdas de cobertura distintas da retirada dos gabaritos indevidos. [app/ponto/tests/test_par_pelo_turno_c44.py:79] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:262] [x_aval.txt:3] [nao verificado]
- **Contrato e porta de feriado.** O censo `15 → 14` tem lastro estrutural na remoção de `_intra_cadastrada_no_dia`, que o filtro por nome contava. A edição do K1 recupera a célula histórica. Os controles de **11 h de falta e um DSR perdido** e das duas viradas **540/0/540** continuam no código. Seus resultados no candidato são relatados, com execução independente [nao verificado]. [app/ponto/tests/test_contract_juiz_batida.py:145] [app/ponto/motor_calculo_v2.py:2093] [c49:app/ponto/tests/test_contract_juiz_batida.py:356] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:443] [app/ponto/tests/test_par_pelo_turno_c32.py:135] [app/ponto/tests/test_ramo2_heranca_vao.py:445] [app/ponto/tests/test_ramo2_heranca_vao.py:457] [x_r_construtor.md:1]

## 7. LEI-AKITA, C9, guarda e cadastro

Zero `except` novos e zero registros de juiz novo no delta c48→c49. A cópia já contém um `except Exception: pass` no leitor dos dias fixos de trabalho. Na fatia alterada, o desvio de autoridade é o template que toma o lugar da célula e o default de zero gozo para vão sem marca. A data mensal continua a sair do mapa do par. A conversão de `datetime` em `.date()` permanece disponível no mínimo, embora os caminhos mensais alterados passem a data julgada. [x_diff.patch:1] [app/ponto/motor_calculo_v2.py:2683] [app/ponto/motor_calculo_v2.py:1079] [c49:app/ponto/motor_calculo_v2.py:2121] [c49:app/ponto/motor_calculo_v2.py:3322] [CLAUDE.md:11]

O único escritor de produção localizado para `PeriodoCalculo.c9` é `periodo.c9 = par.c9`. A guarda de **09/2026** e a porta `classificar_export` → `montar_linhas_export` estão intactas no delta. Os hunks de produção da volta não escrevem ESCALA, VÍNCULO ou célula. O stat acumulado lista mudanças em arquivos de escala, cujo conteúdo contra a merge-base fica [nao verificado]. Também ficam [nao verificado] o dado de cobertura da parcela SDF e a retenção nominal ponta a ponta. Na cópia, a linha 81 é L-033, sobre furo só de intervalo. [app/ponto/motor_calculo_v2.py:2857] [app/ponto/services/fechamento.py:39] [app/folha/views.py:187] [app/folha/views.py:237] [app/docs/CORTES.md:531] [x_diff.patch:1] [x_stat.txt:3] [app/docs/LEIS.md:81] [x_verif_intervalo_c49_r.md:1]

## 8. REDs e mutantes

Por leitura, **M2** morde o zero indevido no par único, **M4** morde a consulta ao dia do relógio, **M5/M10** mordem a perda da dobra entregue, **M6** morde a perda do destino FT no K1, **M7/M8** distinguem dia aberto e dia do recorte, e **M9** morde a perda das pontas posicionais. **M1** exige a indenização legada para um vão sem marca. **M3** aceita a mesma fonte errada nos dois leitores. Esses dois REDs discriminam a implementação escolhida, com os desvios de B1 e B3. As seis execuções RED e as dez injeções ficam [nao verificado]. [c49:app/ponto/tests/test_par_pelo_turno_c49.py:12] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:34] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:53] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:84] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:97] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:18] [app/ponto/tests/test_par_pelo_turno_c41.py:82] [c49:app/ponto/tests/test_par_pelo_turno_c39.py:98] [app/ponto/turnos.py:740] [x_r_construtor.md:1]

## 9. Veredito

**Segurar a c49 e a INTERVALO.** A próxima volta precisa corrigir a fonte dos 135, exigir evidência da pausa antes de publicar veredito, justificar cada diferença do recorte pela regra e recuperar os controles que passaram a falhar de forma esperada ou perderam asserções de outra natureza. Depois da verificação sem bloqueios, seguem a suíte inteira e a bateria L-114. A liberação da INTERVALO exige esses portões conforme o aval. O DIFF sombra da comp. 11 nas empresas **2, 3 e 4** mede impacto por rubrica antes do Opus final. Todos esses portões ficam [nao verificado]. [app/docs/LEIS.md:71] [app/docs/LEIS.md:136] [app/docs/LEIS.md:154] [c49:app/ponto/motor_calculo_v2.py:3322] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:312] [x_aval.txt:1] [x_aval.txt:5] [nao verificado]

## 11/12 06:25 · sessao 58a08d073191 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c49 na cópia de trabalho. O Partido volta à régua da merge-base e deixa o dia sem vão sem intra julgada. Para B3, escolhi a opção do template do dia julgado. No caso de uma ponta da pausa batida, ata e motor leem 135 min. O K1 com a célula histórica deu **470 min trabalhados, 30 de intra e 440 de dobra** em memória. [Curas e gabaritos](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:5)

**Testes locais com dublês:** 175 de 217 métodos verdes, com os mesmos 37 métodos em falha ou erro da c47 e cinco falhas esperadas documentadas. A c47 deu 171 de 208 verdes. As duas viradas de vínculo deram 540/0/540. Suíte Django integral, K1 em ORM, impacto em produção e certificação pelo Code e Opus [nao verificado]. [Comparação por método](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:168) [nao verificado]

Os seis REDs falharam por asserção na c48 e passaram na c49. Os dez mutantes foram detectados por asserções. [Provas locais](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:24)

- **M1 e M2** exigem marca de pausa para admitir um vão do mesmo turno e voltam a publicar zero julgado no Partido de um só bloco, respectivamente. [REDs de B1 e B2](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:30)
- **M3 e M4** religam a pausa congelada apenas no motor e voltam a consultar o dia de hoje no construtor, respectivamente. [REDs de B3](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:33)
- **M5 e M10** voltam a cortar a dobra já julgada no dia normal e na partição de folga, respectivamente. [REDs da dobra](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:32)
- **M6 a M9** retiram os pares de folga do laço, removem a guarda do 12×36 em dia aberto, passam o dia do piso ao fecho da dobra e desligam as pontas posicionais. [Controles de autoridade](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:35)

O `r.md` contém o [diff restrito e explicado](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:40) e a [mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:224). [nao verificado]

## 11/12 06:14 · sessao 8178a608c2df · TOLERANCIA-SEM-LEITOR · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: refazer sobre a PAR e corrigir C9, selecao e contratos da pausa antes da L-114 | onde: app/ponto/janela_he.py:361

Laudo entregue no chat pela restrição de somente leitura. Conferi o código disponível e o patch fornecido. A identidade Git da c18, a mensagem gravada no commit e a execução independente dos 178/179 métodos ficam [nao verificado]. [nao verificado]

## 1. Os quatro bloqueios da c17

| Bloqueio | Veredito na c18 |
|---|---|
| **1. Escopo e valoração da pausa** | **Mal fechado.** A c18 corrige a diferença entre desconto ausente e zero explícito. No selo, `None` passa a dar pendência, e os descontos 0/20/60 preservam 30/10/0 de HE. A ata também volta a informar o total da ficha em `cadastrado_min`. Só que o ramo da pausa sem batida completa usa esse mesmo total como `intervalo.minutos`. O novo teste exige **60** de uma ficha vigente para uma janela congelada de **30** sem batidas de pausa. Os 60 cabem como metadado da ficha. O desconto devido no caso é **30**, pelo DNA do dia e pela L-032. `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/tests/test_tolerancia_c17.py:58` · `app/ponto/juiz_batida.py:331` · `app/ponto/juiz_batida.py:359` · `app/ponto/tests/test_tolerancia_c18.py:64` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` |
| **2. Dia e C9 da PAR** | **Aberto.** A dependência do **escritor** é real. Em 12×36, o juiz entrega D/D+1 para 19:00–23:55 e 00:10–08:00 ou 00:25–08:00. Sem confirmação de duas fatias, a c18 volta a atribuir D/D e registra falta em D+1. O teste verde de D/D+1 injeta as duas fatias com a mesma lista de turnos. Há também **falha própria da TOLERÂNCIA no leitor**. O espelho monta primeiro a ponta da grade e a passa em `ja_marcadas`. O novo leitor descarta o C9 estruturado se o sentido já estiver nessa lista. Assim, com **61 min** na grade e **270 min** no C9 para a mesma saída, espelho e leitores recebem **61**, mesmo com o C9 presente. Os selos usam grade vazia ou esperam que `ja_marcadas` suprima o C9. `app/ponto/motor_calculo_v2.py:2609` · `app/ponto/tests/test_tolerancia_c18.py:14` · `app/ponto/tests/test_tolerancia_c16.py:55` · `app/ponto/services/espelho.py:753` · `app/ponto/janela_he.py:361` · `app/ponto/tests/test_tolerancia_c18.py:33` · `app/ponto/tests/test_tolerancia_c13.py:132` |
| **3. Mesma seleção na folha e na grade** | **Mal fechado.** O caso dos dois turnos agora conserva 08:04, 12:04, 13:07 e 17:00 sem perdão, com pendência na grade e na folha. A grade com a flag ligada e a legada ainda obtêm turnos por portas distintas e executam seu próprio alinhamento. `turnos_para_grade` recebe as atas da grade e o corte da carga. A legada chama `carga.turnos(colab)` sem esse corte. O teste entrega a mesma lista nos dois dublês e, assim, não cobre a diferença de alimentação. Fora do espelho, leitores da ata como calendário e export ainda podem repintar a lâmpada de 08:04 pelos deltas da própria ata quando a seleção mensal está vazia. `app/ponto/tests/test_tolerancia_c15.py:36` · `app/ponto/tests/test_tolerancia_c15.py:62` · `app/escala/utils.py:1123` · `app/escala/utils.py:1891` · `app/ponto/turnos.py:3374` · `app/ponto/turnos.py:3379` · `app/escala/services/leitor_celula.py:198` · `app/colaboradores/services/calendario.py:466` · `app/folha/export.py:338` |
| **4. Selos de regra** | **Mal fechado.** Ausente e nulo passam a carregar a causa em HE e intrajornada no par longo de 12×36 e Comercial. O controle `intervalo_livre=False` verifica **zero de desconto** e ausência de causa, mas só verifica os minutos indenizados no ramo ausente/nulo. No próprio cenário de 07:00–19:00, sem janela congelada, `False` ainda cai no mínimo de 60 e pode deixar **60 indenizados** apesar do dia declarado sem pausa. O novo selo do Partido cobre quatro cenários de mensal e melhora a cobertura. A proteção estrutural da classe inteira retirada na c17 continua restrita ao pareamento e à especialização noturna. `app/ponto/tests/test_tolerancia_c11.py:17` · `app/ponto/tests/test_tolerancia_c11.py:283` · `app/ponto/juiz_batida.py:396` · `app/ponto/motor_calculo_v2.py:2040` · `app/ponto/motor_calculo_v2.py:3076` · `app/ponto/motor_calculo_v2.py:3605` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:87` · `x_lei_0120_r.md:7` |

## 2–3. O vermelho local e a pausa na virada

O único método vermelho **relatado** é `test_pausa_na_virada_le_a_janela_congelada_do_dia_julgado`. Ele injeta D, com **30 min congelados** e **20 min gozados**, e exige **20 descontados e 10 indenizados**. O resultado relatado é **20/40**. O motor conserva o mínimo de 60 e a tolerância de 10 para indenizar. Pelo contrato fornecido, com a flag habilitada no caso, o devido é o cadastro congelado e a supressão é **30 − 20 = 10**, sem tolerância. A c18 **mantém** esse erro de valoração da **INTERVALO**. O dia já chega julgado no teste, portanto a PAR sozinha não corrige o vermelho. O único **40** esperado nesse teste é o contraste explícito em **D+1**, cuja janela é de 60 min. `app/ponto/tests/test_tolerancia_c11.py:17` · `app/ponto/tests/test_tolerancia_c11.py:37` · `app/ponto/tests/test_tolerancia_c11.py:66` · `app/ponto/motor_calculo_v2.py:2014` · `app/ponto/motor_calculo_v2.py:3076` · `x_aval_0115.txt:3` · `x_aval_0245.txt:1`

## 4. Comercial de virada

**480 é uma constante do motor**, `8 * 60`. O juiz fornece o previsto e os marcos. O motor só aplica a referência de 480 quando há previsto e os marcos cruzam a meia-noite. A c18 estende a mesma regra do mensal ao par avulso e publica o limite-base para o calculador e a releitura. O corte **LEIS-2711-1610** manda **480 para a RAMO2-B** e reserva o uso do previsto da grade como limite da virada à **E1c**. Neste caso, a grade fornece **660** para as demais regras. Com **610 min** na base da HE, o resultado é **130 min de HE, 120 HE50 + 10 HE100**, e **−36,00 h** de banco no cenário mensal do selo. Com **580 min**, são **100 HE50**. `app/ponto/motor_calculo_v2.py:3544` · `app/ponto/motor_calculo_v2.py:3662` · `app/ponto/motor_calculo_v2.py:3736` · `app/docs/PROMPTS.md:3160` · `app/docs/RELATO.md:4154` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:66` · `app/ponto/tests/test_tolerancia_c18.py:95`

## 5–6. Exceções, defaults e escopo

- **Exceções e data.** O patch não acrescenta `except` de produção. O fechamento já tem captura de exceção no caminho do oráculo. A c18 não acrescenta data civil como dia substituto. Ela restringe a confirmação por uma fatia ao Partido e reativa, no caso 12×36 acima, a herança do dia anterior julgado. A geometria continua podendo alterar a atribuição publicada. `app/ponto/services/fechamento.py:1532` · `app/ponto/motor_calculo_v2.py:2609` · `app/ponto/motor_calculo_v2.py:2657` · `app/ponto/tests/test_tolerancia_c18.py:14`
- **DNA e defaults.** Ausente/nulo conserva o par técnico `(0, 'dna sem modo de intervalo')`, com causa nas rubricas dependentes do caso coberto. `False` é zero declarado de desconto. O retorno `None` de `_limite_com_suprimido` corrige o antigo crédito implícito de zero. Em contraste, os novos leitores usam `Ellipsis` para voltar ao previsto quando falta a chave de `limites_he_por_dia`. Num resultado Comercial sem publicação, isso permite voltar a **660** mesmo no caso em que a RAMO2-B pede **480**. Também resta o retorno à ficha vigente na pausa da ata sem batida completa. `app/ponto/tests/test_tolerancia_c11.py:283` · `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/calculador/alimentacao.py:615` · `app/ponto/calculador/regras.py:858` · `app/ponto/calculador/periodo.py:406` · `app/ponto/juiz_batida.py:359`
- **Hunks da INTERVALO.** `periodos_do_dia` troca a fonte da pausa não batida e conserva a consulta por dia no modo duração. O motor passa a ler a causa da ata e condiciona a indenização e a HE dependente em 12×36 e Comercial, inclusive na dobra. O Partido troca o dia da valoração do gap de `_t_saida.data_turno` para o dia do agregado. No contraste de **30 min** de gap, isso muda **0 para 30 indenizados** quando o agregado diz D e o turno diz D+1. O hunk de `_limite_com_suprimido` e seus chamadores mexe no efeito da pausa sobre a HE. `app/ponto/juiz_batida.py:331` · `app/ponto/juiz_batida.py:373` · `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/motor_calculo_v2.py:2044` · `app/ponto/motor_calculo_v2.py:3076` · `app/ponto/motor_calculo_v2.py:3139` · `app/ponto/motor_calculo_v2.py:3321` · `app/ponto/motor_calculo_v2.py:3604` · `app/ponto/motor_calculo_v2.py:3643` · `app/ponto/motor_calculo_v2.py:3784` · `app/ponto/tests/test_tolerancia_c17.py:79`
- **Hunks da PAR.** O laço mensal muda a confirmação do dia na virada. `pontas_do_relato` muda a publicação de pontas estruturadas. As duas grades passam a usar o seletor de turno fechado único para o perdão, com projeção das luzes publicadas no caminho por turno. A guarda de substituição por ata em `_periodos_pelo_marco` vem da c17. A c18 muda seus selos. O delta acrescenta leitura de `pendencia_he`. O escritor único de `PeriodoCalculo.c9` na árvore integrada fica [nao verificado]. `app/ponto/motor_calculo_v2.py:615` · `app/ponto/motor_calculo_v2.py:2609` · `app/ponto/janela_he.py:356` · `app/ponto/tolerancia.py:44` · `app/escala/utils.py:842` · `app/escala/utils.py:1889` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:97` · `x_aval_2130.txt:1`

## 7. Deleções e expectativas

- **Sem mapa:** a asserção que exigia sumir com 03:15–05:00 foi substituída pela lista exata dos dois pares preservados. A regra sustenta conservar o fato e deixar sem decisão o que exige dia julgado. O novo teste verifica os pares e deixa a pendência sem asserção. No teste da ata invertida, a inserção do mapa do juiz corrige a preparação; a expectativa numérica fica. `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:73` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:97` · `app/docs/LEIS.md:117` · `x_aval_2130.txt:1`
- **HE e grade:** no Comercial avulso, **30→0 HE** é sustentado pelo limite de **480** mais **60** de desconto conhecido, diante de **540** trabalhados. No desconto ausente, **30 HE decididos→pendência**, com **30 HE** preservados no zero explícito. As quatro luzes dos dois turnos passam de `ok/ok/atraso/ok` a status ausente, com marcas conservadas e causa. Esse caso prova que a seleção ambígua não autoriza perdão. `app/ponto/tests/test_tolerancia_c10.py:127` · `app/ponto/tests/test_tolerancia_c17.py:58` · `app/ponto/tests/test_tolerancia_c15.py:89` · `app/docs/PROMPTS.md:3160` · `x_aval_2130.txt:1`
- **Ata e virada:** c14 desloca a asserção de `periodos_do_dia` para `pausas_do_dia`. c17 passa a exigir **60** em `cadastrado_min` e preserva **30/45** como pausa batida e janela congelada. A separação tem amparo na L-020. Fica sem proteção equivalente o valor devido da própria ata quando faltam as duas batidas, e a c18 fixa **60** nesse caso. O selo do gap troca a autoridade da expectativa para o agregado. No 12×36, a c16 passa a exigir o contexto injetado de duas fatias e a c18 acrescenta um selo que aceita **D/D com falta em D+1** na cópia isolada. Esses dois selos descrevem o legado em condições distintas. O requisito de aceite permanece consumir o dia publicado pela PAR. `app/ponto/tests/test_tolerancia_c14.py:211` · `app/ponto/tests/test_tolerancia_c17.py:49` · `app/ponto/tests/test_tolerancia_c17.py:79` · `app/ponto/tests/test_tolerancia_c18.py:64` · `app/ponto/tests/test_tolerancia_c16.py:55` · `app/ponto/tests/test_tolerancia_c18.py:14` · `app/docs/LEIS.md:71` · `x_aval_0115.txt:4`
- No delta c17→c18 não identifiquei arquivo de teste excluído ou `skip` novo. O selo estrutural do Comercial troca o ponto de inspeção pelo helper e exige a chamada no par e no mensal. O teste numérico mantém **90 HE**, com os insumos do juiz declarados. O acumulado registra reduções em F0 e no contrato de data. A revisão integral dessas deleções fica [nao verificado]. `app/ponto/tests/test_turno_meia_noite_comercial.py:18` · `app/ponto/tests/test_tolerancia_c18.py:1` · `app/ponto/tests/test_f0_conformidade.py:12` · `app/ponto/tests/test_contract_no_batida_date.py:449`

## 8. Quem mais lê

- **Fechamento e DIFF do calculador.** A chamada do fechamento a `rubricas_por_dia` alimenta a lavratura `oraculo`. `diff_calculador` chama a mesma função. Ambos passam a receber as faixas **120+10** ou **100+0** no cenário do selo. `periodo.reler` também muda de número nesse cenário. Chamador de produção de `reler` além do código e dos testes examinados [nao verificado]. `app/ponto/services/fechamento.py:1503` · `app/ponto/services/fechamento.py:1529` · `app/ponto/management/commands/diff_calculador.py:416` · `app/ponto/calculador/periodo.py:876` · `app/ponto/tests/test_tolerancia_c18.py:95`
- **Espelho, PDF, Gestão e portão.** O resumo do espelho soma os períodos e as rubricas diárias do PDF leem `DiaPago`. A ponta de HE do espelho é lida pelo PDF, pela Gestão via lavratura e pelo portão. Portanto o conflito **61/270** chega a esses leitores sempre que a grade já ocupou o sentido. A renderização em bytes e a retenção efetiva no lote da c18 ficam [nao verificado]. `app/ponto/services/espelho.py:480` · `app/ponto/services/espelho.py:767` · `app/ponto/services/espelho.py:852` · `app/relatorios/pdf_espelho.py:609` · `app/relatorios/pdf_espelho.py:628` · `app/ponto/services/he_pendente_lavrado.py:58` · `app/ponto/services/gestao_he.py:9` · `app/folha/porta_export.py:190`
- **TXT e Cadastro × Realidade.** O TXT recebe os mesmos fechamentos na classificação e na montagem. Lê HE e intrajornada do fechamento. Os **130/100** do selo mensal já eram a referência da c17. O delta corrige os leitores derivados e pode mudar o TXT quando a nova pendência retira HE antes decidida. O lote relatado prova a chegada de **7,93 h e 2,00 h** à classificação, com a causa. O TXT montado fica [nao verificado]. Em Cadastro × Realidade, subtrair **60** onde a janela congelada vale **30** muda o líquido exibido de **510 para 480 min** para E08:00/S17:00 com a pausa inteira sem batida. `app/folha/views.py:182` · `app/folha/views.py:237` · `app/folha/export.py:455` · `app/ponto/tests/test_tolerancia_c15.py:226` · `app/ponto/tests/test_tolerancia_c15.py:249` · `app/escala/services/cadastro_realidade.py:303` · `app/ponto/tests/test_tolerancia_c18.py:64`

## 9. LEI-AKITA

A mensagem fornecida tem exatamente um `padrao=`, **Single Source of Truth**, aceito pelo glossário e pelo plano. A origem, a testemunha e o método RED citados resolvem no código com o patch aplicado. A linha descreve corretamente o compartilhamento do critério de turno fechado único. A afirmação de fonte única para a **seleção publicada** permanece incompleta porque as grades ainda carregam e alinham turnos separadamente, e o espelho dá precedência à grade quando ela concorre com o C9. A realização mais direta do padrão no delta é o limite-base Comercial publicado pelo mensal e consumido pelo calculador e pela releitura. `app/docs/GLOSSARIO.md:11` · `app/docs/PLANO-PADROES.md:58` · `app/ponto/tolerancia.py:44` · `app/escala/utils.py:1889` · `app/ponto/tests/test_tolerancia_c15.py:62` · `app/ponto/janela_he.py:361` · `app/ponto/motor_calculo_v2.py:3736` · `app/ponto/tests/test_tolerancia_c18.py:95`

## 10. Aceite L-114

Refazer a cópia sobre a PAR e conferir o dia, as pontas e C9 pela porta normal, incluindo D/D+1, falta, DSR e troca de vínculo. Corrigir a precedência de C9 e o consumo da seleção, devolver a valoração à INTERVALO e exigir na bateria **20/10 em D**, **20/40 em D+1**, ausência/nulo/zero declarado, pausa pré-assinalada e preservação da HE lavrada em dia misto. A bateria em banco de teste com escalas canônicas precisa chegar à Gestão, ao PDF e ao TXT montado, incluindo o furo só de pausa. `x_aval_0245.txt:1` · `app/docs/LEIS.md:154` · `app/ponto/tests/test_tolerancia_c11.py:66` · `app/ponto/tests/test_tolerancia_c16.py:14` · `app/folha/tests/test_furo_so_intervalo_nao_retem.py:83`

O pré-DIFF raspado registra **611 comparados**, deriva zero em atraso, saída antecipada, HE e falta, **+7 abertos** atribuídos ao gravado anterior e **11 desligados** fora da janela. Bateria integrada, DIFF de impacto da competência 11 para as empresas **2, 3 e 4** e opus final ficam [nao verificado]. O pouso segue a ordem do comboio. `x_aval_0215.txt:1` · `x_aval_0245.txt:1` · `x_aval_2130.txt:1` [nao verificado]

## 11/12 06:14 · sessao a940aec042e3 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir os escapes estáticos e declarar o padrão do selo | onde: app/ponto/tests/test_oraculo_r1_c33.py:479

Laudo entregue nesta resposta em respeito à regra de somente leitura. A cópia disponível contém o selo c35. A c36 foi examinada pelo patch fornecido. O vínculo com `e9c36a379` e o corpo efetivo do commit ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:144` · `x_diff.patch:1` · `x_r_construtor.md:38`

### 1. B1 segue aberto

O fecho agora é transitivo a partir das raízes do E6 e de cada lote de leitores identificados. A busca avança até esgotar os nomes reexportados que consegue resolver. `test_w6x1_horario_por_dia` é leitor reconhecido e seu import local inclui `escala.services.meio_periodo` no universo da c36. O fecho está correto para os leitores identificados, mas a descoberta ainda perde leitores por `import *`. `app/ponto/tests/test_oraculo_r1_c33.py:82,92,108,149` (c36) · `app/escala/tests/test_w6x1_horario_por_dia.py:21,30,120` · `app/core/medida_turno_do_par.py:100,113`

As compreensões e chamadas diretas a `tuple`, `list`, `dict` e `zip` dos exemplos fornecidos entram na avaliação. Ainda escapa uma segunda tabela estática usada no ramo com previsto da própria régua. Neste contraexemplo, `_PISOS` é global e a chamada oficial continua no mesmo sítio. O avaliador não resolve `map`, e a função anônima contém apenas `15`. O selo não encontra a assinatura `0/15/60`. É uma conclusão por leitura, com execução [nao verificado]. `app/core/regua_cct.py:185,189` · `app/ponto/tests/test_oraculo_r1_c33.py:25,272,479,536` (c36)

```python
_PISOS = tuple(map(lambda n: 15 * n, (0, 1, 4)))

# Dentro de _piso_intrajornada, no lugar da atribuição de legal
legal = (
    _PISOS[2 if previsto > 360 else 1 if previsto > 240 else 0]
    if previsto
    else piso_intervalo_art71(int(bruto))
)
```

| Forma conferida em memória | Resultado por leitura |
|---|---|
| Lambda chamada diretamente | `tuple((lambda n: 15 * n)(n) for n in (0, 1, 4))` escapa. O alvo da chamada interna é um nó `Lambda`, fora das chamadas que o avaliador aceita. `app/ponto/tests/test_oraculo_r1_c33.py:272,479` (c36) |
| `dict(**...)` | `dict(**{'zero': 0, 'curto': 15}, longo=60)` é detectado. Com o mesmo mapa em `BASE`, `dict(**BASE, longo=60)` escapa. A resolução de `BASE` perde as chaves textuais antes de chegar ao avaliador. `app/ponto/tests/test_oraculo_r1_c33.py:167,272,479` (c36) |
| Função que devolve a tabela | `def _montar_pisos(): return (0, 15, 15 * 4)`, com `_PISOS = _montar_pisos()`, escapa. A chamada ao helper fica sem valor. No retorno, a checagem da tupla literal enxerga os inteiros escritos e não calcula `15 * 4`. `app/ponto/tests/test_oraculo_r1_c33.py:167,272,479` (c36) |
| Constante importada com apelido | O apelido resolve um literal simples. Já `from .faixas import PISOS as VALORES`, com `PISOS = [15 * n for n in (1, 4)]`, deixa passar `dict(zip((240, 360), VALORES))`. O módulo de origem entra no fecho, mas sua compreensão só contém a metade da assinatura e o resultado não é propagado ao consumidor. `app/ponto/tests/test_oraculo_r1_c33.py:92,167,204,272,479` (c36) |
| `from x import *` | O fecho segue o módulo-base, mas `_aliases` descarta `*`. Assim, `from escala.models import *` seguido de `piso_intervalo_art71(jornada)` pode ficar fora da descoberta de leitores e da contagem de chamadas. `app/core/medida_turno_do_par.py:100,113` · `app/ponto/tests/test_oraculo_r1_c33.py:82,108,536` (c36) |

### 2. Limites declarados

A docstring enumera os quatro limites pedidos, `getattr` dinâmico, `import_module`, `settings` e valores de banco ou arquivo. O teste exige a presença desse trecho com espaços normalizados e permite texto adicional. A lista está incompleta como descrição da cobertura estática. Faltam os limites de resolução demonstrados acima, em especial `import *`, retornos de helpers e valores construídos antes de uma atribuição ou importação. O B5J explicita sua lacuna interprocedural. `app/ponto/tests/test_oraculo_r1_c33.py:3,167,272,479` (c36) · `app/ponto/tests/test_oraculo_r1_c36.py:109` · `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:26`

### 3. Escopo do diff

**Zero hunk de produção na c36.** O patch altera o selo e acrescenta o teste c36. Zero método de teste removido, zero asserção preexistente afrouxada, zero skip novo e zero expansão das listas de tabelas ou leitores aceitos. O acumulado informado inclui mudanças em régua, juiz e turnos, além de quatro linhas removidas do teste de data civil. O conteúdo dessas quatro deleções e o efeito financeiro do acumulado ficam [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_oraculo_r1_c33.py:30,42,553` (c36) · `x_stat.txt:3,5,13,31`

### 4. Mutantes

| Mutante declarado | Motivo do vermelho pela leitura |
|---|---|
| Retirar o fecho dos leitores | A tupla injetada no censo fica fora do universo e falta a asserção de segunda tabela no sítio esperado. `app/ponto/tests/test_oraculo_r1_c33.py:149` (c36) · `app/ponto/tests/test_oraculo_r1_c36.py:28` |
| Consumir só o primeiro lote | A fixture perde o leitor reexportado e seus dois imports. Falha a igualdade exata do universo. `app/ponto/tests/test_oraculo_r1_c36.py:36` |
| Retirar `zip` | A compreensão perde a origem e o `zip` interno também perde a assinatura. O mutante é coerente, mas o `zip` sozinho já dispara o selo. Esse teste ficaria verde com `DictComp` desativado e `zip` ativo. `app/ponto/tests/test_oraculo_r1_c33.py:479` (c36) · `app/ponto/tests/test_oraculo_r1_c36.py:51,78` |
| Retirar `range` | O gerador perde sua origem e a tupla externa fica sem valor. Falta a asserção de segunda tabela no sítio esperado. `app/ponto/tests/test_oraculo_r1_c36.py:70` |
| Esvaziar os resultados construídos | Os 11 subcasos positivos perdem a ocorrência exata exigida. `app/ponto/tests/test_oraculo_r1_c36.py:78` |
| Retirar o trecho da docstring | Falha a asserção textual sobre os limites. `app/ponto/tests/test_oraculo_r1_c36.py:109` |

Os seis efeitos são coerentes por leitura, com a lacuna de isolamento do `DictComp` apontada acima. A execução dos REDs, dos mutantes e dos 99/99 locais com dublês fica [nao verificado]. `x_r_construtor.md:7,19,34`

### 5. LEI-AKITA e veredito

**B2 — A mensagem proposta tem exatamente um campo `padrao=`.** O valor `n/a (instrumento)` é aceito pela exceção da L-123 para um delta só de testes. O quesito desta volta exige um termo cadastrado e realizado pelo diff. `padrao=fitness function` satisfaz esse quesito, pois a mudança amplia o teste automatizado que cobra a fonte única do piso. `x_r_construtor.md:45` · `app/docs/LEIS.md:144` · `bin/tests/test_lei_akita.sh:151,337` · `app/docs/PLANO-PADROES.md:55` · `app/ponto/tests/test_oraculo_r1_c33.py:553` (c36)

**Bloqueia 2.** O B1 persiste porque uma segunda tabela estática pode substituir o piso no ramo com previsto sem alterar a contagem de chamadas oficiais. O B2 é o padrão exigido na mensagem. Produção, bateria L-114, DIFF sombra e opus final ficam [nao verificado]. `app/core/regua_cct.py:185,189` · `app/ponto/tests/test_oraculo_r1_c33.py:479,536,553` (c36) · `x_r_construtor.md:45` · `x_aval_0115.txt:8`

## 11/12 06:08 · sessao 4870b18af3ca · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**c36 entregue com a cura local do B1.** O selo incorpora os imports transitivos dos leitores até o ponto fixo e detecta tabelas de piso construídas que consegue resolver por AST. O diff se limita ao selo, às regressões e ao relato com a mensagem de commit. [Selo do piso](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:139) · [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:1) [nao verificado]

**6 RED na base, 6 mutantes detectados e 99/99 testes locais verdes.** A rodada final usou dublês em memória nas bordas de Django, ORM e PDF. [Reprodução do RED](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:3) · [Execução local](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:32) [nao verificado]

Cada mutante fez a regressão correspondente voltar a falhar:

- Acrescentar os leitores ao universo sem percorrer seus imports fez a tupla do censo passar.
- Processar somente o primeiro lote deixou de fora o leitor reexportado e suas dependências.
- Retirar `zip` da avaliação fez o dicionário da régua passar.
- Retirar `range` da avaliação fez a tupla do gerador passar.
- Esvaziar a assinatura das construções fez falhar os 11 subcasos positivos.
- Apagar a lista da docstring fez falhar a conferência textual. [Mutantes e referências](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:15)

Certificação pelo Code, verificação pelo opus e resultados de produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:36)

## 11/12 06:08 · sessao 853625fc3f54 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

Entreguei a c18 na cópia, sem commit. **3 de 4 bloqueios curados, 12 REDs contra a c17, 15 mutantes derrubados por asserção e 178 de 179 testes locais verdes em memória.** O relato inclui a mensagem de commit e os pontos que mudam quando a cópia for refeita sobre a PAR. [app/r.md](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:1) [nao verificado]

A PAR segue pendente de integração. A cópia preserva a atribuição legada e o leitor já aceita a publicação estruturada de C9. O escritor único de `PeriodoCalculo.c9`, a L-114 e o DIFF de impacto estão [nao verificado]. [Pontos de integração](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:23)

Na pausa congelada de 30 min com 20 de gozo, a cópia isolada deu **20 descontados e 40 indenizados**. O teste conserva o esperado de **20/10** e foi o único vermelho local. **valoração = INTERVALO**. [Teste da virada](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/ponto/tests/test_tolerancia_c11.py:37) [nao verificado]

Os mutantes trataram desconto ausente como zero, trocaram o dia da pausa do Partido, estenderam a cobertura ao 12×36, descartaram `pendencia_he`, restauraram a pintura independente nas duas grades e na ata, alteraram a fonte sem cadastro e o total da ficha, apagaram a causa do DNA, retiraram o teto legal do Partido e trocaram ou ocultaram o limite de 480 nos quatro pontos do Comercial e do calculador. O relato registra a asserção que derrubou cada edição. [REDs e mutantes](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:30)

## 11/12 06:04 · sessao dac8e238f42c · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: devolver a c48 ao construtor e repetir a verificacao | onde: app/ponto/motor_calculo_v2.py:3333

**Bloqueios:** o bloco de valoração ainda tem mudanças além dos argumentos, o Partido ainda publica zero julgado em um caso sem vão, o motor e a ata ainda podem ler dois valores para a mesma pausa e os testes passaram a exigir valores sem lastro na regra. As duas figuras pedidas em B4 voltaram. A comparação abaixo usa o diff anexado para escopo e a regra escrita para conferir valores. [app/ponto/motor_calculo_v2.py:3333] [app/ponto/juiz_batida.py:361] [app/ponto/tests/test_par_pelo_turno_c32.py:329] [app/ponto/tests/test_par_pelo_turno_c44.py:261] [app/docs/LEIS.md:136] [nao verificado]

Os 11 blobs da cópia conferem com os índices de origem de `x_diff.patch`. As referências à c48 usam as linhas do patch. A identidade Git de `65350cd2e`, o blob integral de `0cf69a849` e a comparação integral byte a byte ficam [nao verificado]. Entrego o `r.md` no chat, sob a restrição de somente leitura. Sonda, suíte, banco, logs e efeito em produção [nao verificado]. [x_diff.patch:1] [x_r_construtor.md:1]

## 1. B1 — bloqueia. A soma da c47 saiu, mas o recorte ainda difere da merge-base

No Partido, **60 devidos e dois gozos de 20** voltam de `[0,0,20]` para `[0,40,40]`. Isso verifica a retirada da soma da c47. No caso com **duas pausas declaradas de 30 e 60**, ambas com gozo de 20, a regra escrita da INTERVALO dá **10 + 40 = 50**. A c48 exige **70 + 70 = 140** no Partido, porque reaplica o total cadastrado de 90 a cada vão. Esse teste identifica a aritmética da c48. A valoração por pausa é da INTERVALO. [app/ponto/tests/test_par_pelo_turno_c44.py:79] [app/ponto/tests/test_par_pelo_turno_c44.py:240] [app/ponto/motor_calculo_v2.py:3352] [x_aval.txt:3] [x_aval.txt:8] [nao verificado]

Linhas divergentes no recorte fornecido de `app/ponto/motor_calculo_v2.py`:

| c48 | `0cf69a849` | Diferença |
|---|---|---|
| `:2547–2571` | acréscimo após `:2517` | `_gozo_por_vao` e `_vaos_julgados` passam a indexar e selecionar por dia e duas pontas. O código antigo aceitava pontas do mesmo turno e usava `0.0` se não achasse o par em `intervalos_do_turno`. O novo exige chave no índice e também admite `vao_posicional`. Muda o conjunto de vãos que chega à valoração. |
| `:2573–2595` | acréscimo após `:2517` | Entram o lote de cálculo, o dicionário de fechos, a restauração no `finally` e o fecho diferido de HE. A intra usa o dia julgado e o fecho lê o dia do recorte. |
| `:3134`, `:3144–3145`, `:3152` | `:3058`, `:3068`, `:3075–3076` | No 12×36 entram o marcador, o comentário e a condição adicional de dia aberto. As duas linhas do mínimo viram uma guarda que chama `_intra_minima_do_par` e exige resposta diferente de `None`. No caso de D+1, a guarda muda **300/0 → 280/20** em trabalhado/desconto. |
| `:3309–3316` | `:3231–3242` | Saem o mapa bruto de batidas e a ordenação anterior. Entram os imports de piso e fonte, o índice de gozos e o laço explícito sobre `resultado.periodos`. |
| `:3324–3332` | `:3250–3262` | O agrupamento passa a incluir `periodos_ft`, exige duas pontas com dia julgado e seleciona os vãos do grupo. Sai o corte explícito de menos de dois períodos. |
| `:3333–3344` | `:3262–3263` | Entram a leitura do cadastro, a soma para o piso, a condição `sem_vao`, o marcador e os alertas. O `continue` tem a mesma grafia e passa a responder a cadastro desconhecido. |
| `:3345`, `:3352`, `:3364–3366` | `:3264–3279`, `:3286`, `:3250–3252` | A iteração pelo índice substitui o pareamento anterior. `:3352` é a troca de argumento para `dia_jornada`. As três linhas do acumulador semanal mudam de posição. |
| `:3598`, `:3622–3623`, `:3625` | `:3514`, `:3538`, `:3540` | No Comercial entram o marcador e a guarda de `None`. A chamada do mínimo sai da subtração, que passa a ler `_minimo`. |

A alimentação diária em `:2093–2146` também altera `_intra_minima` perante `0cf69a849:app/ponto/motor_calculo_v2.py:2059–2084`. O resto do corpo aritmético do Partido, `:3346–3351` e `:3353–3363`, aparece preservado no recorte. Igualdade dos trechos omitidos [nao verificado]. [app/ponto/motor_calculo_v2.py:2093] [app/ponto/motor_calculo_v2.py:3345] [0cf69a849:app/ponto/motor_calculo_v2.py:3280]

## 2. B2 — bloqueia. O zero julgado saiu da figura com DNA fixo

No **08:00–20:00** com DNA fixo sem pausa, ficam **720 trabalhados**, desconto zero, `intra_sem_veredito=True` e mapa de intra julgada vazio. O cadastro sustenta o desconto zero. Se ficar estabelecido que as 12 h foram corridas, o piso é **60 min**, sem exceção de CCT demonstrada no caso. [app/ponto/tests/test_par_pelo_turno_c44.py:86] [app/ponto/calculador/alimentacao.py:102] [app/docs/LEIS.md:71] [app/docs/LEIS.md:80] [app/escala/models.py:6]

O contraexemplo é o mesmo par **08:00–20:00**, sem célula, com escala fixa e override do dia sem pausa. O leitor devolve **`0, 'dia sem pausa no cadastro'`**. Essa fonte fica fora de `sem_vao`, o laço fica vazio e o calculador volta a publicar **`{DIA: (0, 0)}`**. No caminho que recebe a pendência, o mesmo marcador também corta HE e promoção da dobra. Em dia com feriado elegível, a L-097 manda pagar pelo ciclo, observadas a consulta e a recusa escritas. O teste de B2 confere o mapa do calculador. Retenção nominal no TXT e preservação da lavra ficam [nao verificado]. [app/ponto/juiz_batida.py:153] [app/ponto/motor_calculo_v2.py:3335] [app/ponto/calculador/alimentacao.py:109] [app/ponto/calculador/regras.py:408] [app/ponto/calculador/regras.py:854] [app/docs/LEIS.md:115] [app/folha/export.py:1435] [nao verificado]

## 3. B3 — bloqueia. O fallback específico de 135 saiu da chamada mensal

DNA histórico sem modo nem janela agora dá `None` com fonte explícita. Sem célula e no controle com DNA livre, a chamada recebe o **dia julgado** e lê os **90 min** do override. O `__init__` ainda consulta o leitor sem dia, que pode usar `today()`. Os novos chamadores mensais do mínimo passam o dia julgado. A conversão de `datetime` por `.date()` continua disponível no mínimo. Também permanecem a precedência do mínimo de perfil e o uso do bruto quando o previsto é zero ou ausente, com contador. [app/ponto/motor_calculo_v2.py:979] [app/ponto/motor_calculo_v2.py:2093] [app/ponto/motor_calculo_v2.py:2126] [app/ponto/juiz_batida.py:143] [app/ponto/tests/test_par_pelo_turno_c44.py:209] [app/ponto/tests/test_par_pelo_turno_c44.py:224]

A ata continua chamando `intervalo_cadastrado` **sem `cadastro_dna`**. Com pausa congelada **12:00–13:00**, template vivo **12:00–14:15** e apenas uma batida da pausa, a ata usa **135** no ramo de batida incompleta. A leitura introduzida no motor obtém **60** da janela congelada. A L-020 e o corte do miolo dão autoridade à célula. Compartilhar o nome da função deixa as duas fontes em uso. [app/ponto/juiz_batida.py:361] [app/ponto/juiz_batida.py:389] [app/ponto/motor_calculo_v2.py:2093] [app/docs/LEIS.md:71] [app/docs/CORTES.md:424] [x_lei_0120_r.md:10]

## 4. B4 — figuras restauradas

- **Partido 20/60:** voltaram as pontas, os períodos **120/220/300** e os saldos **`[0,40,0]`**. [app/ponto/tests/test_par_pelo_turno_c44.py:261]
- **Contínuos:** voltaram dois blocos brutos de **300/300**, com 20 de pausa dentro do primeiro e vão de 20, e **`[0,0]`** nos dois motores. A figura adicional do primeiro bloco longo permanece, com **`[70,0]`**. [app/ponto/tests/test_par_pelo_turno_c44.py:338] [app/ponto/tests/test_par_pelo_turno_c44.py:353]

## 5. Placar e testes — bloqueia pelos gabaritos [nao verificado]

O relato dá **154/185** na c48, **150/181** na c47 e **139/171** na c45. Isso dá **31, 31 e 32** fora do verde. O relato atribui o vermelho adicional da c45 ao caso **60 devidos/59 batidos**. Identidade dos 31 por método e subcaso, identidade Git da c45 e ausência de regressões [nao verificado]. A própria relação inclui divergências de rubrica, como **HE noturna 0 ante 40** e **intra 40 ante 30** no Comercial, além de falhas de importação e dublês. [x_r_construtor.md:1] [app/ponto/tests/test_intra_tolerancia.py:34] [app/ponto/tests/test_ramo2b_c2l_red_motor.py:161] [app/ponto/tests/test_ramo2b_c2h_saida.py:257] [nao verificado]

No patch fornecido, **zero arquivos ou métodos inteiros apagados e zero `skip` novos**. Há enfraquecimento do controle de compatibilidade do K1: o teste ORM troca a célula histórica `{'dna_versao': 1}` por uma célula com modo e janela declarados. Há também troca da resposta financeira: c30 **`746/0/60 → 746/0/90`** e c32 **`600/0/60 → 600/0/90`**. Para o pré-assinalado com 90 cadastrados e sem batida de pausa, o contrato escrito manda **descontar 90 e indenizar zero**. O aval reserva essa valoração à INTERVALO. Outro gabarito passa de **60 para 120** com dois vãos de 5 min e cadastro único de 60, sem declarar dois devidos. O stat acumulado, sozinho, deixa as deleções de voltas anteriores [nao verificado]. [app/ponto/tests/test_feriado_um_juiz_porta.py:425] [app/ponto/tests/test_par_pelo_turno_c30.py:81] [app/ponto/tests/test_par_pelo_turno_c32.py:328] [app/ponto/tests/test_par_pelo_turno_c38.py:131] [app/docs/BACKLOG.md:2863] [x_aval.txt:4] [x_stat.txt:49] [nao verificado]

## 6. Fechados da c47

- **K1:** com 60 devidamente declarados e 30 gozados, a conta continua **470 trabalhados, 30 de intra, 440 de dobra**. Com a fixture histórica anterior, se as duas pontas continuarem julgadas, a c48 marca a fonte pendente e `particionar_ft` barra a promoção da dobra. A nova fixture cobre o K1 declarado. Execução ORM com a fixture anterior e com a nova [nao verificado]. [app/docs/PROMPTS.md:3016] [app/ponto/tests/test_feriado_um_juiz_porta.py:17] [app/ponto/tests/test_feriado_um_juiz_porta.py:425] [app/ponto/calculador/regras.py:408]
- **Pausa que cruza a base da HE:** seguem os **10 min** de pausa dentro da base. O saldo certificado no teste muda de **`[0,30]` para `[50,60]`**. As pontas e o recorte seguem no teste. A quantia da c47 deixou de ser o que ele exige. [148a4aea:app/ponto/tests/test_par_pelo_turno_c44.py:228] [app/ponto/tests/test_par_pelo_turno_c44.py:303]
- **D+1, falta e DSR:** seguem, por leitura, o controle **280/20 contra 300/0**, com publicação em D, e o descarte do par sem dia com anomalia e controle de **11 h de falta e um DSR perdido**. Nas trocas de vínculo, o caso que precisa fechar é **540/0/540**, com o par **21/11 06:00–11:00** pertencendo ao dia 20 nas duas direções. Os números do laudo da INTERVALO são daquela árvore. Resultado da PAR c48 nesses testes [nao verificado]. [app/ponto/tests/test_par_pelo_turno_c39.py:69] [148a4aea:app/ponto/motor_calculo_v2.py:2804] [app/ponto/tests/test_par_pelo_turno_c32.py:135] [app/docs/CORTES.md:658] [app/ponto/tests/test_ramo2_heranca_vao.py:445]

## 7. LEI-AKITA, C9 e export

Zero `except` novos no patch. O `finally` restaura o estado dos fechos. Zero registro de juiz novo. A escolha de certas fontes para `sem_vao` e as duas respostas de cadastro dos itens 2 e 3 continuam sendo decisões divergentes. `PeriodoCalculo.c9` tem um escritor de produção na cópia, `periodo.c9 = par.c9`, preservado pelo delta. A guarda de **09/2026** e a porta `classificar_export` → `montar_linhas_export` ficam intactas. Os hunks de produção consultam ESCALA, VÍNCULO e célula, sem escrita nessas entidades. O caso nominal de `cadastro_zero` antes de `furo_espelho` fica [nao verificado]. [CLAUDE.md:11] [CLAUDE.md:26] [app/ponto/motor_calculo_v2.py:2584] [148a4aea:app/ponto/motor_calculo_v2.py:2895] [app/ponto/services/fechamento.py:39] [app/folha/views.py:187] [app/folha/views.py:237] [app/folha/export.py:1075] [x_diff.patch:1]

## 8. REDs e mutantes

Por leitura, **soma no Partido** e **soma nos contínuos** discriminam a volta da agregação da c47. Os casos **20/60** e **300/300** mordem a regressão pedida em B4. Os gabaritos **80/140** certificam a régua implementada, com a divergência do item 1. **Zero julgado** morde a pendência da figura com DNA fixo, deixando o override sem pausa descoberto. **Valor capturado** morde o fallback de 135 e o override de 90 no motor, deixando a divergência com a ata descoberta. As sete execuções RED, as 15 asserções reportadas e as quatro injeções ficam [nao verificado]. [app/ponto/tests/test_par_pelo_turno_c44.py:40] [app/ponto/tests/test_par_pelo_turno_c44.py:79] [app/ponto/tests/test_par_pelo_turno_c44.py:209] [app/ponto/tests/test_par_pelo_turno_c44.py:224] [app/ponto/tests/test_par_pelo_turno_c44.py:240] [app/ponto/tests/test_par_pelo_turno_c44.py:261] [app/ponto/tests/test_par_pelo_turno_c44.py:353]

## 9. Veredito

**Segurar a c48 e a liberação da INTERVALO.** Corrigir os quatro bloqueios e repetir o verificador. A liberação da INTERVALO exige verificador sem bloqueio e bateria L-114 verde. O DIFF sombra da comp. 11 nas empresas **2, 3 e 4** mede impacto por rubrica antes do Opus final. Esses portões ficam [nao verificado]. [x_aval.txt:1] [x_aval.txt:5] [x_aval.txt:13] [app/docs/LEIS.md:154] [nao verificado]

## 11/12 05:58 · sessao cabaa705d1c2 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c48 na cópia, sem commit, com os quatro bloqueios tratados, os diffs recortados e a mensagem de commit em [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:1). [nao verificado]

- A régua vigente dá **[0, 40, 40]** no Partido com gozos 20/20. As figuras restauradas dão **[0, 40, 0]** no Partido com gozos 20/60 e **[0, 0]** nos contínuos com dois blocos curtos. [Testes de valoração](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c44.py:240) [nao verificado]
- O Partido de 08:00 a 20:00 sem vão publica a intra como pendente. O DNA histórico sem modo nem janela publica `dna sem modo de intervalo`. Sem célula, o controle usa os **90 min** do override do dia julgado. [Testes de pendência e fonte](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c44.py:70) [nao verificado]
- No 12×36, o medido e o gabarito foram **280 trabalhados / 20 descontados** com D+1 aberto e **300 / 0** com apenas D aberto. [Teste do D+1](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c39.py:69) [nao verificado]

**RED-CERTO local.** Sete métodos falharam nas asserções esperadas sobre a c47. Os quatro mutantes restauraram, separadamente, a soma dos gozos no Partido, a soma nos contínuos, o zero julgado sem vão e o valor capturado no construtor. Todos falharam nos testes correspondentes. [Resultados dos mutantes](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:16) [nao verificado]

**Bateria local com dublês.** Foram **154/185 verdes**. Os mesmos 31 métodos ficaram fora do verde na c47. Suíte Django com ORM e validação pelo Code e pelo Opus [nao verificado]. [Placar e falhas](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:27) [nao verificado]

## 11/12 05:54 · sessao f0e8c57ae377 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar os imports a partir de todos os leitores e cobrir tabelas construídas em regressão | onde: app/ponto/tests/test_oraculo_r1_c33.py:144

Laudo da c35 por leitura da cópia c34 e do patch fornecido. Os contraexemplos foram analisados em memória. O `r.md` fica nesta resposta para respeitar a regra de somente leitura. O vínculo Git com `43cbf2fae`, a execução da suíte e os resultados de produção ficam [nao verificado]. `x_diff.patch:1` · `x_verif_anterior_r.md:3`

### 1. B1 segue aberto

**O fecho é transitivo para as raízes do E6.** A leitura estática encontrou 293 módulos nesse fecho e 295 com a união dos leitores. `periodo.py:208` e `regras.py:675–676` entram no fecho. O selo cobre tupla, lista, set e dict literais com as assinaturas registradas, além de desempacotamento sem `*` e subscrito com índice ou chave inteira resolvível. `app/ponto/tests/test_oraculo_r1_c33.py:74,102,131,144,148,156,196,226` (c35) · `app/ponto/calculador/periodo.py:208` · `app/ponto/calculador/regras.py:675`

**O fecho dos leitores está incompleto.** A linha 144 calcula o fecho das raízes e só depois acrescenta os leitores descobertos. `test_w6x1_horario_por_dia` entra como leitor, mas seu import estático de `escala.services.meio_periodo` fica de fora. Esse serviço já calcula a jornada do fim de semana para o censo. Se acrescentar ao item do censo um `piso_legal_min` calculado por uma tupla local `(0, 15, 60)`, o selo deixa passar até essa forma literal. `app/ponto/tests/test_oraculo_r1_c33.py:144` (c35) · `app/escala/tests/test_w6x1_horario_por_dia.py:21,120` · `app/escala/services/meio_periodo.py:67,93`

**Uma tabela construída escapa dentro da própria régua.** Montei em memória este contraexemplo para `core/regua_cct.py`, ligado ao ramo com previsto de `_piso_intrajornada`. `app/core/regua_cct.py:185,189` · `app/ponto/tests/test_oraculo_r1_c33.py:156,196,226,295` (c35)

```python
_PISOS_POR_LIMIAR = {
    limiar: piso for limiar, piso in zip((240, 360), (15, 60))
}

def _piso_por_faixa(minutos):
    if minutos > 360:
        return _PISOS_POR_LIMIAR[360]
    if minutos > 240:
        return _PISOS_POR_LIMIAR[240]
    return 0

# Em _piso_intrajornada
legal = _piso_por_faixa(previsto) if previsto else piso_intervalo_art71(int(bruto))
```

A compreensão é `DictComp`. As tuplas internas têm os números repartidos, o subscrito fica sem mapa resolvido e a única chamada oficial continua no sítio registrado. Pelo mesmo caminho, `tuple(15 * n for n in range(5) if n in (0, 1, 4))` produz os três pisos sem a assinatura. Uma chamada via `getattr` fica fora da contagem de leitores, e `import_module(...)` e a leitura de uma tabela via `django.conf.settings` ficam fora da resolução do módulo que contém os valores. São escapes por leitura estática, com execução [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:74,156,196,226,278` (c35) · `app/manage.py:9`

### 2. Catraca e sítios legítimos

A catraca exige igualdade para **7 sítios e 11 chamadas diretas** à autoridade, para os **3 chamadores da composição** e para as **8 assinaturas preexistentes** de coincidências numéricas. Uma ocorrência adicional detectada exige mudar o selo. Nas coincidências de valores separados, a chave guarda o sítio e as contagens, de modo que uma troca dentro do mesmo sítio que mantenha as contagens conserva a assinatura. `app/ponto/tests/test_oraculo_r1_c33.py:22,34,232,281,295,299` (c35)

Entre os sete sítios registrados, a tabela **legal** vem de `escala.models`. Para o piso **efetivo**, já há composições próprias: a régua resolve CCT, cadastro e lei, `periodo` toma o máximo entre declarado, cadastrado e legal fora do perfil, e o motor combina cadastrado e legal fora do perfil. A chamada registrada em `regras.piso_art71` delega a faixa legal. A equivalência entre as composições em produção fica [nao verificado]. `app/escala/models.py:6` · `app/core/regua_cct.py:185` · `app/ponto/calculador/periodo.py:195` · `app/ponto/calculador/regras.py:673,857` · `app/ponto/motor_calculo_v2.py:2077`

### 3. Mutantes obrigatórios

| Caso | Motivo do vermelho pela leitura |
|---|---|
| Tupla indexada | A tupla literal já contém `0/15/60` e aciona “segunda tabela”, mesmo com o índice condicional. `app/ponto/tests/test_oraculo_r1_c35.py:12` · `app/ponto/tests/test_oraculo_r1_c33.py:226` (c35) |
| Dict `{240:15,360:60}` | A assinatura conjunta de chaves e valores aciona “segunda tabela”. `app/ponto/tests/test_oraculo_r1_c35.py:20` · `app/ponto/tests/test_oraculo_r1_c33.py:232` (c35) |
| Desempacotamento em `servico_jornada` | O fecho chega pelo import em `turnos` e a tupla do lado direito aciona “segunda tabela”. `app/ponto/tests/test_oraculo_r1_c35.py:55` · `app/ponto/management/commands/e6_oraculo.py:265` · `app/ponto/turnos.py:851` |
| Apelido a dois saltos | O vínculo `piso = comum` resolve para `_piso_intrajornada` e acrescenta um chamador fora da lista da composição. `app/ponto/tests/test_oraculo_r1_c35.py:67` · `app/ponto/tests/test_oraculo_r1_c33.py:180,278,300` (c35) |

O construtor relata 7 RED, 7 mutantes e 160/160 testes locais. A execução independente desses resultados fica [nao verificado]. `x_r_construtor.md:1,19` [nao verificado]

### 4–5. Deleções, escopo e carimbo

O delta fornecido altera somente o selo em `test_oraculo_r1_c33.py` e acrescenta `test_oraculo_r1_c35.py`. Preserva as expectativas de ocupação posicional, a exigência de alcançar a composição a partir de `regua_para` e a lista exata de chamadores da composição. A fragilidade do selo é a do B1. Na volta c35, zero hunk de produção, no motor financeiro, na porta do TXT ou em `bin/`. O acumulado inclui código compartilhado de régua, juiz e turnos. A equivalência financeira do acumulado e a proveniência histórica de `bin/` ficam [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_oraculo_r1_c33.py:244,295,299` (c35) · `x_stat.txt:3,5,29,32`

**B2, escopo e deleções da volta seguem fechados.** O carimbo `R1-regra-escrita-c34` continua no cabeçalho textual e no CSV. O teste segue exigindo `560` com carimbo distinto do histórico c32. A catraca civil ainda rejeita ocorrências novas e registros obsoletos. O stat acumulado mostra quatro linhas retiradas desse teste. O conteúdo exato dessas quatro deleções contra `3a19d37ec`, o arquivamento da série anterior e o recálculo histórico ficam [nao verificado]. `app/ponto/oraculo_r1.py:6` · `app/ponto/management/commands/e6_oraculo.py:281,294` · `app/ponto/tests/test_oraculo_r1_c34.py:81,90,96` · `app/ponto/tests/test_contract_no_batida_date.py:462` · `x_stat.txt:13` · `app/docs/PROMPTS.md:3609`

### 6–7. LEI-AKITA e veredito

**Bloqueia 1.** O patch acrescenta zero `except` que engula, zero fallback decisório e zero juiz. `Single Source of Truth` é o padrão aplicável e o diff amplia a proteção da fonte única. O título proposto, “fecha os imports e as tabelas no selo do piso”, excede o que o diff prova. Falta semear o fecho com todos os leitores e colocar em RED tanto a tabela literal na dependência hoje omitida quanto a tabela construída em uso, preservando a chamada oficial no sítio registrado. O corpo efetivo do commit fica [nao verificado]. `x_diff.patch:1` · `x_r_construtor.md:1` · `app/ponto/tests/test_oraculo_r1_c33.py:144,226,295` (c35) · `CLAUDE.md:59,66` · `app/docs/GLOSSARIO.md:11`

Bateria L-114, DIFF sombra da competência 11 para as empresas 2, 3 e 4, e opus final ficam [nao verificado]. `app/docs/LEIS.md:154` · `app/docs/RELATO.md:707` · `x_aval_0115.txt:8`

_11739 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
