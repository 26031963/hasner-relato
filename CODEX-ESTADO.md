# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 02:07** · publicado em **27/12/2026 02:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 02:07 · sessao 5fa18e4db914 · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: verde | divergencias 0 | proximo: construtor Codex com as correcoes abaixo | onde: CLAUDE.md:255 [nao verificado]

## 1. As duas dúvidas

- **Pista fora:** resposta correta. O código distingue pista fora de pista ocupada. As regras 2 e 3 exigem ocupação confirmada nas duas pistas, com `rodando + na fila >= 2` em cada uma. `bin/suite.sh:504` `bin/suite.sh:514` `app/docs/RELATO.md:11357`
- **Topo da ORDEM VIVA:** resposta correta, observadas as precedências e reservas posteriores da ORDEM VIVA vigente. A aplicação à fila livre já foi registrada como decisão pela lei. `.claude/skills/fila-e-dossie/SKILL.md:25` `app/docs/RELATO.md:11358` `app/docs/CORTES.md:967` `app/docs/CORTES.md:1007`

## 2. As quatro regras

**(1) ENTRADA-DE-OBRA — aprovada com ajuste de posição.**

O número (7) está correto. Nesta cópia, porém, `Passou pelas perguntas = obra` aparece **antes** do item (6). Insira o texto proposto após `CLAUDE.md:289` e mova as duas linhas de fechamento, `CLAUDE.md:282–283`, para depois do (7), preservando seus textos. [nao verificado]

Os três baldes já constam na linha da obra no BACKLOG. A PAR-PELO-TURNO foi posteriormente encerrada sem pouso. Portanto, a condição original para realizar a leitura continua pendente. `app/docs/BACKLOG.md:3406` `app/docs/BACKLOG.md:2198`

**(2) Inteira de pre-opus — aprovada como proposta.**

Lugar e alcance corretos. Recorte e verificador verdes da mesma volta condicionam o despacho quando ambas as pistas estão cheias. `.claude/skills/suite-e-pistas/SKILL.md:20` `CLAUDE.md:150` `app/docs/PROMPTS.md:3906`

**(3) Fila livre — aprovada com ressalva explícita.**

Texto mínimo corrigido para inserir após `.claude/skills/fila-e-dossie/SKILL.md:29`:

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a fila livre, respeitados o topo, as precedencias e as reservas da ORDEM VIVA vigente, segue com entrada e dossie no Codex, mas nao lanca construtor nem suite de obra nova. Obra em voo segue. [nao verificado]

Fundamento em `.claude/skills/fila-e-dossie/SKILL.md:16`, `app/docs/CORTES.md:967` e `app/docs/CORTES.md:1007`.

**(4) Volta superada — aprovada com complemento literal.**

No item (a), em `.claude/skills/paradas-e-avais/SKILL.md:53`, usar o parêntese:

> (declarada a volta superada, a suite dela que ainda roda se cancela no ato, pelo cancela da pista no host do aceite, PECA-E-PISTA-1312-2100) [nao verificado]

A porta de cancelamento já existe e o host e job são identificados no aceite. `bin/pista.sh:254` `bin/suite.sh:678`

## 3. Compatibilidade com as regras vivas

| Regra | Resultado |
|---|---|
| VAGA-NUNCA-OCIOSA | Ressalva local resolve. `.claude/skills/fila-e-dossie/SKILL.md:16` |
| CODEX-ASSUME | Ressalva local resolve. `.claude/skills/fila-e-dossie/SKILL.md:22` |
| ROTA-PISTA3 | Compatível. A nova condição precede o despacho pela rota existente. `.claude/skills/suite-e-pistas/SKILL.md:16` |
| VOLTA DO MEIO | Compatível. `CLAUDE.md:150` |
| ORDEM-VIVA-1912-1012 | A ressalva proposta preserva as precedências e reservas. `app/docs/CORTES.md:967` |
| CORTES.md:1008 | Compatível. O item imediatamente anterior manda aplicar a PECA-E-PISTA como está. Trata-se de registrar conduta anteriormente aprovada. `app/docs/CORTES.md:1007` |

O CONTRATO-DE-INSTRUMENTO permanece exigível para regra de pista, inclusive com cinco linhas no RELATO. Cumprimento [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:36` `app/docs/PISTA.md:174`

A reconferência verde está prevista expressamente no rito do AVAL-CONFERIDO. `CLAUDE.md:237–241` [nao verificado]

## 4. Selos e referências

O selo principal dos quatro arquivos é `bin/tests/test_claude_md_regras_preservadas.sh:93`, que compõe CLAUDE.md e todas as skills.

Outros selos que leem esse conjunto:

- `bin/tests/test_teto_construtores_fonte_unica.sh:15`
- `bin/tests/test_agente_no_modelo.sh:357`
- `bin/tests/test_segredo_fora_do_argv.sh:34`
- `bin/tests/test_suite_sh.sh:20`

**Referências no mesmo commit** [nao verificado]

- `claude_md_linhas.ref` — regenerar pelo `--escrever-linhas`, incorporando as inserções e a linha alterada do item (a). Mover linhas intactas preserva seus hashes. `bin/tests/test_claude_md_regras_preservadas.sh:116–138`
- `claude_md_regras.ref` — acrescentar `PECA-E-PISTA-1312-2100` em ordem lexical. O selo informa nomes novos e orienta sua inclusão no commit. `bin/tests/claude_md_regras.ref:152–155` `bin/tests/test_claude_md_regras_preservadas.sh:149–150`
- `pista_blocos.ref` — nenhuma alteração necessária, pois os blocos de PISTA.md permanecem intactos. `bin/tests/test_claude_md_regras_preservadas.sh:76–85`

A bateria de host é exigível pelo escopo deste diff. `CLAUDE.md:150–153`

## 5. PRONTO e pendências

- **Regra 4:** o RELATO já registra o cancelamento da inteira_j1, na pista 2, job `1213202749_4a743f01`, com rc 0. Registra que estava na fila no momento do cancelamento. `app/docs/RELATO.md:11340`
- **Regra 3:** aplicação já registrada às 22:13. `app/docs/RELATO.md:11424`
- **Regras 1 e 2:** comprovação da primeira aplicação [nao verificado].
- Hash Git da cópia, estado atual das pistas, recibo da reconferência e resultado dos selos [nao verificado].

**Conclusão:** o texto pode seguir para construção com as correções indicadas, pelo rito integral da pétrea. `CLAUDE.md:348–357`

## 27/12 02:05 · sessao 51943a1f7124 · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · sonda · origem=Code

RESUMO: achado | proximo: aviso e validacao na EC141 | onde: app/escala/services/cadastro_tipo.py:310

### 1. O caso existe mesmo?

**Sim. A segunda gravação pode apagar a primeira silenciosamente.**

- Os botões de edição de raiz e filha abrem o mesmo wizard. (`app/templates/escala/_tipos_resultado.html:16,33`)
- O wizard carrega o tipo e preenche o formulário com os valores daquele instante. (`app/escala/views_wizard.py:65-92`)
- O POST envia o formulário inteiro, incluindo os horários por dia serializados. (`app/templates/escala/wizard_tipo_escala.html:438-483`)
- A view busca novamente o objeto no banco, sobrepõe o payload recebido e chama `salvar_tipo`, que executa `tipo.save()` sem conferir a versão vista pelo editor. (`app/escala/views_wizard.py:98-112`, `app/escala/services/cadastro_tipo.py:310`)

Perdem-se potencialmente nome, apelido, horários, intervalos, folgas, calendário, permissões de HE e minutos de HE fixa. O ciclo, a base e o pai são preservados na edição normal. (`app/escala/services/cadastro_tipo.py:172-269`)

**Exemplo:** A corrige o horário. B altera somente o apelido na tela aberta anteriormente. B devolve também o horário antigo e desfaz a correção de A. (`app/escala/services/cadastro_tipo.py:186-231`)

**Reescreve a grade, sim.** A edição propaga a regeneração aos vínculos ativos daquele tipo, da competência anterior até hoje, e às células futuras já geradas. Células editadas manualmente e dias protegidos pela lavra são preservados. (`app/escala/services/cadastro_tipo.py:311-374`, `app/ponto/portas/celula.py:329-385`, `app/ponto/services/cadastro_futuro.py:23-62`)

### 2. Quanto afeta?

Pelo dado raspado fornecido:

| Medida | Quantidade |
|---|---:|
| Tipos de escala | 409 |
| Registros de trilha TipoEscala | 19 |
| Ação `retificar_tipo_escala` | 8 |
| Ação `editar` | 3 |
| Dias com edição | 16 |
| Dias com duas pessoas editando o mesmo tipo | 0 |

Fonte: saída fornecida de `mede.py`. Consulta e critérios de agrupamento [nao verificado].

**A edição normal pelo wizard não grava trilha própria de TipoEscala.** Há trilha explícita, por exemplo, na aceitação de folga pelo chamado. (`app/escala/views_wizard.py:98-128`, `app/chamados/services/limbo_folgas.py:82-89`)

Seria possível medir indiretamente as regenerações de vínculos cujo motivo contém `salvar_tipo te=<id>`, contando células alteradas, vínculos, dias e autoria quando disponível. Uma edição sem regeneração efetiva pode escapar dessa contagem. (`app/escala/services/cadastro_tipo.py:352`, `app/ponto/portas/celula.py:464-485`)

O zero observado não permite concluir que houve zero sobrescritas. Colaboradores afetados, dias efetivamente prejudicados e minutos por competência [nao verificado].

### 3. Cabe em saída que já existe?

| Área | Proteção encontrada |
|---|---|
| HE | Compara o DIFF mostrado com o efetivamente produzido e desfaz o ato se divergir. `app/ponto/services/autorizacao_he_periodo.py:329-355` |
| Ausência | Relê sob trava e recusa decisão cujo estado já mudou. A edição cadastral grava campos específicos. `app/ponto/services/ausencia.py:130-142,793-849,1260-1289` |
| Colaborador | Protege contra sobrescrever um desligamento com objeto antigo. `app/colaboradores/services/colaborador.py:152-162` |
| Posto | Confere o posto que a tela mostrava contra o atual, sob trava, recusando o lote divergente. `app/colaboradores/views.py:766-835` |

**Cabe em validação simples.** Reutilizar o padrão do posto: enviar a fotografia original dos campos editáveis, conferir contra o registro sob trava antes de salvar e pedir que o editor recarregue caso tenham mudado. (`app/colaboradores/views.py:787-820`, `CLAUDE.md:269-272`)

### 4. Depende de juiz em obra?

**Vira fatia proposta da EC141.** O corte de 26/12 determina expressamente que a validação da jornada semanal entre pela mesma porta `salvar_tipo`. Há sobreposição direta de cadastro e de escritor. (`app/docs/CORTES.md:2309`, `CLAUDE.md:273-275`)

### 5. Apetite

**Uma volta, dentro da EC141**, com o seguinte recorte proposto:

- `app/templates/escala/wizard_tipo_escala.html:15` — fotografia original.
- `app/escala/views_wizard.py:98` — transporte e resposta da recusa.
- `app/escala/services/cadastro_tipo.py:143` — conferência sob trava e trilha pelo escritor existente.
- `app/escala/tests/test_cadastro_tipo_service.py:63` — RED de duas telas abertas, preservando a primeira gravação.

Teto conforme `CLAUDE.md:277-281`.

**Destino: aviso.** O defeito existe, mas o dano em produção não foi demonstrado, e a validação cabe na EC141. (`CLAUDE.md:267-275`)

## 27/12 02:04 · sessao a0963d7c7c51 · CENTRAL-DE-ACAO-LISTA · leitura · origem=Code

RESUMO: achado | proximo: juntar a lista e a fatia 1 no ar, fechar o censo sobre essa arvore e abrir o construtor da fatia 2 | onde: app/chamados/services/resolver.py:99

# DOSSIÊ — CENTRAL-DE-ACAO-LISTA — FATIA 2

**PAPEL:** leitura. **Padrão:** O-PROJECOES, O-OUTBOX, escritor único e projeção reconstruível. **Teto:** um pouso e duas voltas, conforme x_1 e x_6. `app/docs/PLANO-PADROES.md:10-22` e `.claude/skills/fila-e-dossie/SKILL.md:32-34`.

**Achados principais**

- A função `fila` perde a identidade dos casos de folha entregue quando os reduz a contadores. A reconstrução precisa aproveitar a leitura antes dessa separação. `app/chamados/services/resolver.py:115-120`.
- O lote 1 já entrega autoridades para três campos adicionais, a frase do caso, a competência exata e Chegou e viu. `app/chamados/services/resolver_caso.py:399-443`.
- A alteração de configuração da empresa e os dois atos de chegada e exibição da pergunta no aparelho ampliam o mapa dos 31 atos. `app/colaboradores/views.py:633-635`, `app/colaboradores/admin.py:7-19` e `app/chamados/services/pergunta_no_aparelho.py:28-56`.
- A chave de HE deve distinguir empresa e competência. A chave apresentada hoje na gaveta contém somente o dia. `app/chamados/services/resolver.py:57-75`.

O dossiê usa a cópia fornecida e os anexos x_1 a x_7. Identidade do commit por Git, estado dos pousos, banco, logs e conteúdo final do lote 2 [nao verificado]. [nao verificado]

## 1. Mapa curto

| Precedente | Fonte, escritor e reconstrução | O que copiar |
|---|---|---|
| `RetratoFolha` | Mesma fonte `montar_linhas` e `fora_da_folha`. Escritor `lavrar_retrato_folha`, chave empresa/mês/ano, fotografia com carimbo. `app/folha/models.py:317-403` | Fonte compartilhada, chave única, carimbo, simulação e aplicação explícita. `app/folha/management/commands/lavrar_retrato_folha.py:33-81` |
| `EventoCelula` | Aviso durável escrito por `emitir_evento_celula`. Identificador inteiro da célula, tentativas, confirmação e índices parciais. `app/escala/models.py:2006-2040`, `app/ponto/portas/celula.py:1726-1737` | Inserção do aviso por fato, processamento independente, confirmação própria, recuperação e retenção. `app/chamados/reconciliador.py:1541-1603,1654-1741` |
| Retrato de HE | `MetricaSnapshot`. Pendência e minutos vêm da foto. Decisão vigente vem de `DecisaoHE`. `app/inteligencia/models.py:81-108`, `app/ponto/services/gestao_he.py:69-107` | Reconstrução por empresa/competência e substituição ou retirada da pessoa, inclusive quando ainda inexiste fotografia. `app/ponto/services/he_pendente_lavrado.py:238-311` |

Os modelos examinados de Folha e HE possuem carimbo temporal, mas carecem de coluna explícita de versão do conjunto de juízes. O padrão O-PROJECOES exige essa declaração. `app/folha/models.py:375-403`, `app/inteligencia/models.py:81-108`, `app/docs/PLANO-PADROES.md:11,28-34`.

O precedente de versionamento do dia é `versao_para`, que responde pela competência e pelo horizonte da regra do cartório. A lista precisa de versão do conjunto de autoridades que consome. `app/ponto/services/cartorio.py:288-306`.

**Decisão técnica:** projeção em `chamados`, com leitura canônica compartilhada com a Resolver. A reconstrução da HE consome o retrato existente, pois `apurar_lote` pode revogar uma decisão pela porta original. `app/chamados/services/resolver.py:8,99-120`, `app/ponto/services/he_pendente_lavrado.py:186-214`.

## 2. As duas tabelas

### 2.1. Tabela dos casos

Nome proposto `CasoResolverLavrado`. Unidade de armazenamento de um caso, com agrupamento por pessoa na consulta. `app/chamados/services/resolver.py:49-75,133-140`.

| Coluna proposta | Fonte e unidade | Leitor e motivo da coluna |
|---|---|---|
| `id` | PK técnica da projeção. | Identificação física. |
| `tipo` | Código `chamado` ou `he`. | Distingue as duas autoridades e suas chaves. `resolver.py:49-75` |
| `chamado_id` | PK original, anulável para HE. | Identidade, abertura da gaveta e desempate. `resolver.py:53,123-126` |
| `colaborador_id` | PK do colaborador. | Agrupamento, paginação, invalidação por pessoa. `resolver.py:43-54,133-140` |
| `empresa_id` | Empresa atual do colaborador no chamado. Empresa do recorte de origem na HE. | Filtro e competência. `resolver.py:54,73-75,87-91` |
| `posto_id` | Posto atual, anulável. | Filtro, coluna Posto e opções. `resolver.py:43-46,106-109` |
| `praca_id` | Praça atual do posto, anulável. | Filtro e opções. `resolver.py:43-46,106-109` |
| `verbo` | `validar`, `decidir`, `cobrar` da partição. Anulável para HE. | Conserva a classificação original. `resolver.py:27,37-40`, `verbos.py:30-61` |
| `lado` | `LADO_DO_VERBO`, Resolver para HE. | Pilulas, agrupamento e recorte. `resolver.py:27,74,94-97` |
| `motivo` | Código do catálogo ou HE. | Coluna e pilulas de motivo. `catalogo/modulos.py:204-221`, `resolver.py:53,74,142-145` |
| `dia_fato` | Data ou nulo, `dias_do_fato`. | Competência e distinção entre fato datado e Pedido. `juizes.py:179-239`, `resolver.py:78-84` |
| `dia` | Data apresentada, inclusive abertura no Pedido. | Período, ordem e calendário. `resolver.py:78-84,123-131` |
| `abertura` | Data local da criação ou dia da HE. | Ordenação subsidiária e Esperando há. `resolver.py:53-54,73-75,123-131`, `app/docs/CORTES.md:2144-2148` |
| `competencia_mes`, `competencia_ano` | C14 em lote ou competência do retrato de HE. | Coluna Folha e invalidação por competência. `juizes.py:2653-2679,2720-2737`, `resolver_caso.py:427-430` |
| `folha_paga` | K10 para chamado. HE permanece no universo definido pela Gestão de HE. | Separação entre contador de entregues e casos vivos. `resolver.py:115-120`, `views_resolver.py:34-36` |
| `minutos_he` | Minutos inteiros da foto de HE, anulável. | Valor apresentado e testemunha da pendência. `app/ponto/services/gestao_he.py:397-435` |
| `estado_he` | Código retornado pelo leitor da decisão vigente. | Conferência da condição `sem_decisao`. `app/ponto/services/gestao_he.py:69-107,428-435` |
| `resposta_pergunta_id` | PK da última pergunta respondida que pertence ao chamado pela regra do fio. | Leitura em lote da Resposta. `resolver.py:147-167`, `services/fio.py:98-118` |
| `resposta_em` | Instante `respondida_em` dessa mesma pergunta. | Esperando há e ordenação da última resposta. `resolver.py:147-167`, `app/docs/CORTES.md:2145-2148` |
| `pergunta_exibida_id` | PK da pergunta escolhida pelo apresentador comum, quando aplicável. | Chegou e viu, pela leitura atual do aparelho. `resolver_caso.py:66-73,431-443` |
| `frase_calculada` | Frase derivada de fatos estruturados, com nulo reservado ao ramo que lê assunto/título na origem. | O que falta. `resolver_caso.py:83-93,151-169` |
| `versao_lista` | Carimbo da versão das autoridades usadas para produzir a linha. | Detecção de versão incompatível e reconstrução. `app/docs/PLANO-PADROES.md:11,28-34` |
| `lista_lavrada_em` | Instante da fotografia usada pelo escritor. | Frescor e diagnóstico da projeção. `app/folha/models.py:375-403` |

*Os nomes e a tipagem física das colunas são decisões propostas; implementação [nao verificado]. Nas referências abreviadas da tabela, `resolver.py`, `resolver_caso.py`, `verbos.py` e `services/fio.py` pertencem a `app/chamados/services/`; `juizes.py` e `views_resolver.py` pertencem a `app/chamados/`.*

### 2.2. Chave idempotente

| Tipo | Chave única |
|---|---|
| Chamado | `chamado_id` |
| HE | `empresa_id + competencia_ano + competencia_mes + colaborador_id + dia` |

A unidade chamada decorre de `casos_de_chamado`. A unidade HE decorre do laço por recorte de empresa e competência de `casos_de_he`. `app/chamados/services/resolver.py:49-75`.

Casos que exigem distinguir as chaves:

- Dois chamados da mesma pessoa e dia podem coexistir com uma HE. Existe teste com três casos nessa situação. `app/chamados/tests/test_resolver.py:445-455`.
- Um chamado pode possuir várias perguntas e vários dias. Continua sendo uma linha de chamado. `app/chamados/services/resolver.py:49-54,184-194`.
- A foto de HE pertence à empresa/competência de origem e o cadastro da pessoa pode mudar. A montagem atual conserva a empresa do recorte. Portanto, a mesma pessoa e dia podem aparecer em dois recortes ainda presentes. Ocorrências em produção [nao verificado]. `app/chamados/services/resolver.py:59-75`.
- A chave externa existente `heAAAA-MM-DD` pode colidir nesse último cenário. A projeção deve guardar a chave completa, preservando a compatibilidade da gaveta até a fatia que adotar o leitor novo. `app/chamados/views_resolver.py:203-214`.

**Definição técnica:** duas restrições de unicidade condicionadas ao tipo, verificações dos campos obrigatórios por tipo e referências sem cascata de escrita na projeção. O precedente de referência inteira que sobrevive à recriação da origem é `EventoCelula`. `app/escala/models.py:2006-2040`.

### 2.3. O que fica na leitura

| Informação | Tratamento |
|---|---|
| Nome e CPF | Consulta ao cadastro para apresentação e busca. `app/core/filtro.py:145-156,201-205` |
| Nome do posto e da praça | União pelas referências. `app/chamados/services/resolver.py:43-46` |
| Supervisor | `donos_dos_postos`, em lote e com cadastro atual. `app/colaboradores/services/estrutura.py:146-161` |
| Esperando há | Cálculo em dias com o relógio externo, o lado e as datas guardadas. `app/docs/CORTES.md:2145-2148` |
| Resposta livre | Busca na origem pela referência, preservando o juiz da resposta válida. `app/chamados/juizes.py:1779-1784` |
| Chegou e viu | Leitura em lote da pergunta escolhida pelo apresentador. `app/chamados/services/pergunta_no_aparelho.py:59-87` |
| Permissões | Aplicadas a cada leitura. A HE tem permissão própria. `app/chamados/views_resolver.py:38-41`, `app/chamados/views.py:846-860` |
| Outros casos, pilulas e total de pessoas | Agregação do recorte sobre as linhas. `app/chamados/services/resolver.py:94-97,133-145` |
| Período inicial | Janela da competência, calculada no momento da requisição conforme o corte da lista. `app/docs/CORTES.md:2149-2150` |

**Exclusões.** A tabela não recebe texto da resposta, CPF, CID, texto médico, documento, contexto integral do chamado, histórico de batidas ou JSON do miolo da gaveta. A emenda x_2, itens (1) e (2), limita o conteúdo à lista. `app/chamados/services/resolver_caso.py:96-169,286-355`, `bin/sombra_regras_pessoais.py:83-89`.

Há um cuidado adicional com `frase_do_caso`: o ramo residual devolve `assunto` ou `titulo`, que podem conter texto livre. Extrair da função comum o ramo estruturado e resolver o residual pela referência à origem durante a leitura. `app/chamados/services/resolver_caso.py:151-169`.

Mudanças de **pertencimento** pelo relógio, como janela da HE e vida das perguntas, exigem refazer os casos afetados na fatia 3. O envelhecimento de uma data apresentada é cálculo da leitura. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/chamados/services/verbos.py:48-56`, `app/chamados/services/raiox.py:10-43`.

### 2.4. Tabela dos avisos

Nome proposto `AvisoResolver`. Uma linha por aviso confirmado ou pendente, com confirmação independente do `EventoCelula`, conforme x_1, item (3).

| Campo proposto | Finalidade |
|---|---|
| `id`, `chave_evento` | Identificação e repetição idempotente do mesmo aviso. |
| `tipo_ato` | Código nominal da matriz de atos. |
| `escopo` | Pessoa, chamado, empresa/competência ou frota. |
| `colaborador_id`, `chamado_id`, `empresa_id`, `mes`, `ano`, `dia` | Referências suficientes para localizar as linhas afetadas. Nulos conforme escopo. |
| `criado_em` | Idade do aviso. |
| `estado_aviso` | Pendente, confirmado, falha ou registro de controle. |
| `tentativas`, `tentado_em`, `codigo_erro` | Retentativa e diagnóstico, com erro sanitizado. |
| `aviso_confirmado_em` | Baixa própria, depois da publicação. |
| `versao_lista`, `ultima_reconstrucao_em` | Registro de controle da fotografia completa, inclusive quando há zero casos. |

Molde dos campos e da baixa: `app/escala/models.py:2006-2040`, `app/chamados/reconciliador.py:1579-1603,1654-1741`. Tipagem e implementação propostas [nao verificado].

**Retenção proposta:** sete dias após confirmação, como o consumidor atual. Pendentes, falhas e o registro de controle permanecem até resolução. `app/chamados/reconciliador.py:1541-1603,1738-1741`.

**Falha do item (6):** o futuro escritor de aviso executa a inserção em savepoint próprio. Se falhar, desfaz esse ponto e tenta inserir um sinal durável de falha com escopo suficiente. A falha bloqueia o uso da projeção até reconstrução que cubra o escopo. A falha do próprio sinal também vai a `registrar_engolido`; a comparação periódica será a última cobertura prevista no aval. `app/core/observ.py:73-91`, `app/chamados/reconciliador.py:1703-1737`, x_1, item (6).

### 2.5. Índices

| Tabela e índice proposto | Consulta que o usa |
|---|---|
| Caso, unicidade condicional de `chamado_id` | Localizar e substituir chamado. |
| Caso, unicidade condicional da chave HE | Publicação idempotente da HE. |
| Caso, `(colaborador_id, dia)` | Reconstrução individual e agrupamento por pessoa. |
| Caso, `(lado, dia, colaborador_id)` | Recorte geral e paginação. |
| Caso, `(empresa_id, lado, dia)` | Filtro de empresa. |
| Caso, `(posto_id, dia)` e `(praca_id, dia)` | Recortes de localização e opções. |
| Caso, `(empresa_id, competencia_ano, competencia_mes)` | Invalidação de competência e recuperação de casos entregues. |
| Aviso, `(criado_em, id)` parcial para pendentes | Próximo lote e idade do mais antigo. |
| Aviso, `(colaborador_id, criado_em)` parcial para pendentes | Consumidor e reconciliação individual. |
| Aviso, `(empresa_id, ano, mes)` parcial para pendentes | Invalidação por competência. |
| Aviso, `aviso_confirmado_em` parcial para confirmados | Retenção. |
| Aviso, `estado_aviso` parcial para falhas | Fallback e diagnóstico. |

As consultas correspondem às operações existentes de recorte, agrupamento, competência e consumo. `app/chamados/services/resolver.py:87-145`, `app/chamados/juizes.py:2740-2785`, `app/chamados/reconciliador.py:1579-1603`.

Seletividade, planos de execução e necessidade de índices adicionais após os dados sintéticos [nao verificado]. A busca por nome e CPF conserva a semântica do filtro da casa. `app/core/filtro.py:201-205`.

## 3. O escritor único

**Módulo proposto:** `app/chamados/services/lista_resolver_lavrada.py`.

**Porta principal:** `lavrar_lista_resolver`, com operações por pessoa, caso e frota, delegando à mesma função de publicação das linhas. Molde de substituição individual e integral: `app/ponto/services/he_pendente_lavrado.py:238-311`.

### Fonte compartilhada

Extrair de `resolver.fila` a montagem canônica imediatamente anterior à separação dos entregues, preservando as chaves dos casos pagos e a classificação por verbo. A função continua sendo consumida pela leitura viva. `app/chamados/services/resolver.py:37-40,99-120`.

A classificação complementar utiliza `enriquecer_casos`, `competencias_dos_chamados` e o mesmo leitor da última resposta, aproveitados em lote. `app/chamados/services/resolver_caso.py:399-443`, `app/chamados/juizes.py:2718-2737`, `app/chamados/services/resolver.py:147-167`.

### Alcance

- **Pessoa:** recalcular todos os seus casos, comparar pelo identificador completo, inserir e atualizar os existentes, retirar os que saíram. `app/chamados/services/resolver.py:170-194`.
- **Caso de chamado:** identificar a pessoa e o alcance do pai e dos destinos das perguntas. A regra do crédito usa o universo dos chamados vivos. `app/chamados/services/raiox.py:65-80,153-176`.
- **Caso HE:** localizar a competência/empresa de origem e a pessoa. `app/chamados/services/resolver.py:57-75`.
- **Frota:** enumerar todo o universo canônico, reconciliar as chaves existentes e retirar as ausentes na mesma publicação. Molde de substituição de fotografia em `app/ponto/services/he_pendente_lavrado.py:238-259`.

Quando o caso termina, é arquivado ou deixa de ser acionável, sua linha é retirada. Se permanece vivo e passa a folha paga, permanece na tabela com classificação de entregue. `app/chamados/services/verbos.py:45-61`, `app/chamados/services/resolver.py:115-120`.

### Declaração na casa

- `ESCRITORES` registra os campos de estado e carimbo exclusivos dos novos modelos. `app/core/tests/test_contract_escritores_estado.py:15-39,203-219`.
- `FAMILIA_DE` e `PORTAS` incluem as duas entidades na família `chamado`, com a porta canônica do novo módulo. `app/core/portas.py:40-100`.
- `MATRIZ` associa o selo de exclusividade e a prova de idempotência ao contrato existente da família. `app/core/contratos_estruturais.py:90-105`, `app/core/tests/test_selo_contratos_estruturais.py:133-168`.

A projeção copia respostas de juízes já existentes. A operação de aviso e sua confirmação integram o mesmo contrato de escrita. `app/docs/PLANO-PADROES.md:10-11`.

### Concorrência e travas

**Decisão técnica:** uma trava advisory de publicação por schema, compartilhada entre reconstruções integrais e individuais. Adquirida antes de iniciar a fotografia. Uma segunda reconstrução informa ocupação e pode ser repetida quando a primeira terminar. Precedente de exclusividade por schema em `app/chamados/reconciliador.py:1548-1577`.

Ordem:

1. Nas portas originais, conservar as travas existentes. Onde aplicável, empresa precede colaboradores. O fluxo de perguntas respeita retrato HE, colaboradores em ordem de PK, disputa, chamado e pergunta. `app/ponto/portas/celula.py:1084-1093`, `app/chamados/models.py:3246-3350`.
2. A porta de fato insere o aviso dentro da própria transação.
3. O publicador adquire sua trava exclusiva e lê os fatos pela fotografia, mediante leitura comum. [nao verificado]
4. Publica os casos e confirma os avisos abrangidos na mesma transação.

Essa ordem mantém o consumidor fora da pilha que segura as travas dos fatos. `app/docs/PLANO-PADROES.md:10`, `app/chamados/reconciliador.py:1654-1741`.

Confirmar somente os IDs de avisos efetivamente presentes na fotografia. Avisos gravados por atos concorrentes permanecem pendentes. A repetição do mesmo aviso produz o mesmo conjunto de casos e campos de negócio. `app/escala/models.py:2006-2040`.

O teste dessa concorrência na nova projeção [nao verificado]. [nao verificado]

## 4. O comando de reconstruir

Nome proposto `reconstruir_lista_resolver`.

### Contrato operacional

- Simulação e comparação por padrão.
- Aplicação explícita.
- Escopo integral ou pessoa/competência para diagnóstico e reparo.
- Um relógio externo para toda a execução.
- Resultado agregado por tipo de caso e campo divergente.

Precedentes em `app/folha/management/commands/lavrar_retrato_folha.py:33-81` e `app/chamados/management/commands/medir_ramo_slot_celula.py:264-279`.

### Lote e tempo

Escolha inicial de **50 pessoas por lote de cálculo e escrita**, mantendo uma única fotografia do banco. É a unidade de paginação existente e permite medir e ajustar a memória sem alterar a regra. `app/chamados/views_resolver.py:156-169`.

O perfil x_7 fornecido registra:

| Parcela | Tempo informado |
|---|---:|
| Lados | 0,875 s |
| Casos | 0,999 s |
| Dia de cada caso | 22,345 s |
| Folha paga | 11,492 s |
| **Soma das quatro parcelas** | **35,711 s** |

Funções correspondentes `app/chamados/services/resolver.py:37,49,78,115`, `app/chamados/juizes.py:2740-2785`.

O x_7 registra 5.971 casos. O dia consome 19,405 s dentro do carregamento dos históricos. A folha paga consome 10,414 s na procura da pergunta viva mais recente. `app/ponto/turnos.py:3154`, `app/chamados/juizes.py:2786-2800`, x_7.

Usando os 556 colaboradores do x_3 como hipótese de escala, a divisão dá aproximadamente **3,21 s por lote de 50** e **321 s para 5.000 pessoas**, considerando somente essas quatro parcelas. A quantidade de pessoas do x_7, a linearidade, os ganhos da fatia 1 e o custo total do escritor [nao verificado].

A enumeração global de verbos e a obtenção do retrato de HE devem ser compartilhadas entre lotes, evitando repetir uma consulta de frota para cada grupo de 50. `app/chamados/services/resolver.p

[truncado em 20000 de 49147 caracteres]

## 27/12 02:04 · sessao b518e36c4417 · FOLHA-GESTAO-ETAPA-2 · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: construir lote A2.1 na copia | onde: app/folha/views_gestao.py:136

<<<BRIEF A2.1 — Colunas, leitura individual, filtros e PDF

BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)
PAPEL: construir
OBRA: FOLHA-GESTAO-ETAPA-2, parte A, fatia A2, lote 1 de 2.
APETITE: uma passada neste lote. Teto compartilhado de duas voltas da A2 depois da primeira leitura do verificador. (app/docs/CORTES.md:2214)

ARQUIVOS: app/folha/views_gestao.py, app/folha/views_retrato.py, app/folha/retrato_folha.py, app/templates/folha/_gestao_lista.html, app/templates/folha/_gestao_barra.html, app/templates/core/_barra_gestao.html, app/folha/tests/test_gestao_folha.py, app/folha/tests/test_retrato_pdf.py, app/folha/tests/test_smoke_gestao_folha.py

CASO-DE-ORIGEM:

- Abro a Folha, escolho Falta resolver, seleciono a quantidade de dias, abro um motivo e uma pessoa. Vejo sua escala em coluna própria e as quatro horas gravadas. Abro o Raio-X e o PDF do recorte. (app/docs/CORTES.md:2214)
- Impacto declarado no aval de 25/12: 581 colaboradores, 0 minutos, nenhuma competência com dinheiro alterado pela obra. Capacidade pretendida de 5.000 pessoas. (app/docs/CORTES.md:2214)
- A1 já entrega escala sob o posto, expansão individual, paginação de 50, filtros cumulativos, PDF integral e escolha das duas cascas. Falta a apresentação e as leituras da A2. (app/folha/views_gestao.py:31, app/folha/views_gestao.py:83, app/folha/views_gestao.py:166, app/templates/folha/_gestao_lista.html:35, app/templates/folha/gestao.html:1)
- x_1 manda no escopo. x_2, item (3), autoriza construir já em cópia. O pouso espera GAVETA, LISTA e registro do ESMERIL. Registro de x_2 na árvore [nao verificado]. [nao verificado]
- Rito de mão única, RED antes, verificador, mutantes, suite inteira pela sessão e opus final. (CLAUDE.md:163, CLAUDE.md:175) [nao verificado]

decisoes:

- **D1 — Padrão e autoridade.** CQRS com projecoes reconstruiveis e fonte unica. Toda porta da Folha continua perguntando a `_recorte_da_barra`. Juízes novos = 0. (app/docs/GLOSSARIO.md:11, app/docs/GLOSSARIO.md:25, app/folha/views_gestao.py:138)

- **D2 — Escala.** A1 já entrega o objeto `_escala` na projeção resumida. Transferir sua `descricao` para uma coluna Escala entre Posto e Motivo, com cabeçalho próprio. A fonte é a escala ativa mais recente, lida em lote por `_cadastro`. Ausência de escala fica identificável. Atualizar todos os `colspan` da tabela, inclusive grupo, vazio, detalhe e paginação. (app/folha/views_retrato.py:104, app/folha/views_retrato.py:122, app/folha/views_gestao.py:35, app/templates/folha/_gestao_lista.html:10)

- **D3 — Raio-X.** Expor `folha:retrato_raiox`, `/folha/exportar/retrato-raiox/`, pela mesma abertura de gaveta usada pelo Fechamento. Levar `qs_do_recorte` integral, inclusive saldo, período e demais filtros. A lente conserva a partição por tipo, o placar ontem x hoje, Aceite quando Colab estiver selecionado e a gaveta pessoal na competência. Excluir `aberto`, `pagina` e `pessoa` do recorte da lente. (app/folha/urls.py:41, app/folha/views_retrato.py:517, app/folha/views_retrato.py:545, app/folha/views_retrato.py:572, app/templates/folha/_retrato_barra.html:72)

- **D4 — Legenda.** Incluir `folha/_retrato_legenda.html` dentro da barra OOB da Folha, passando `legenda_dos_leds()`. As cores saem de `LED_DA_LINHA` e `HEX_DO_TOKEN`. Usar `NOMES_DA_GESTAO` para o vocabulário da Folha, preservando o chamador antigo. (app/folha/retrato_folha.py:350, app/folha/retrato_folha.py:1047, app/folha/retrato_folha.py:1334, app/templates/folha/_retrato_legenda.html:25, app/templates/folha/_gestao_parcial.html:2)

- **D5 — Dias, ajuste 2.** Acrescentar o quadro Dias de `quadros_barra_retrato` a `quadros_da_gestao`, reutilizando `_pilula`, `SALDOS`, `ROTULO_DO_SALDO` e `recortar`. Visibilidade quando `bloqueado` estiver em `grupos['f']` ou houver saldo válido em `grupos['saldo']`. O endereço continua `saldo`, aceito por `ler_grupos`. Faixas `1` (1 dia), `2a5` (2 a 5), `6mais` (6 ou mais) e `cadastro` (Cadastro). Cada número conta pessoas daquela faixa, cumulativamente com motivo, responsável e filtro universal. Entram e Rescisão ficam fora do saldo. A pílula acesa desliga o eixo pelo comportamento vigente. Preservar seleção direta da URL, inclusive combinações vazias. (app/folha/retrato_folha.py:312, app/folha/retrato_folha.py:465, app/folha/retrato_folha.py:714, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:930, app/folha/retrato_folha.py:1020, app/folha/retrato_folha.py:1099)

- **D6 — Período e dias.** Usar o `saldo` já devolvido por `no_periodo`. A faixa acompanha a quantidade de dias retidos dentro do período. Sem saldo selecionado, mudar o período conserva as pessoas e modifica seus dias. Cadastro conserva a faixa própria. Quem carece de dias para mostrar continua com Dias vazio. (app/folha/views_retrato.py:223, app/folha/views_retrato.py:237, app/folha/retrato_folha.py:1520, app/folha/retrato_folha.py:1558)

- **D7 — Horas da pessoa aberta.** No ramo de `_lista` que já confirmou a pessoa na página e chegou à linha 95, consultar uma vez `FechamentoMensal` por `colaborador_id`, `mes` e `ano`, trazendo somente os quatro campos requeridos:

  - Trabalhadas — `horas_trabalhadas`.
  - Noturnas — `horas_noturnas`.
  - Extras — `horas_extras`.
  - DSR — `horas_reflexo_dsr`.

  Mostrar em horas, com duas casas na apresentação, como a antiga. Zero gravado aparece como `0,00h`. Ausência do mensal aparece como traço. Ler a competência inteira mesmo com período de dias selecionado. A unicidade permite uma consulta direta. Toda pessoa visível, inclusive quem entra sem motivo diário, passa a poder abrir o detalhe para ler horas. Preservar o detalhe atual de motivos. (app/ponto/models.py:417, app/ponto/models.py:472, app/ponto/models.py:490, app/templates/ponto/_fech_linha.html:49, app/folha/views_gestao.py:37, app/folha/views_gestao.py:85)

- **D8 — PDF, ajuste 1.** Acrescentar indicação explícita `origem=gestao` apenas ao `pdf_href` da Folha. Em `retrato_pdf`, selecionar apresentação da Folha nessa origem. Usar `quadros_da_gestao`, `MOTIVOS_DA_GESTAO`, `NOMES_DA_GESTAO` e os leitores atuais.

  | Onde | Vocabulário da Folha |
  |---|---|
  | Eixo Tipo | Motivo |
  | Balde Bloqueados | Falta resolver |
  | Quadro e cabeçalho Depende de | Responsável |
  | Rótulo Colab | Colaborador |

  A BASE já escreve `Colaborador` no cabeçalho da pessoa. A palavra `Colab` vem do dono/LED. Preservar as cores e os textos dos fatos diários. Para `tipo=folga` isolado, identificar esse subconjunto pelo rótulo existente, sem ampliar para todos os tipos de Escala. Para `tipo=falta,ferias`, usar Ausência. O PDF aberto pelo Fechamento mantém o vocabulário atual. (app/folha/views_gestao.py:166, app/folha/views_retrato.py:437, app/folha/views_retrato.py:443, app/folha/views_retrato.py:462, app/folha/views_retrato.py:475, app/folha/retrato_folha.py:1034, app/folha/retrato_folha.py:1047)

- **D9 — Integridade do PDF.** Permanecem `_vis` integral, ordenação, pares diários, totalizações, registro auditável e nome canônico. A origem de apresentação fica fora dos critérios de seleção de pessoas. (app/folha/views_retrato.py:416, app/folha/views_retrato.py:429, app/folha/views_retrato.py:499)

- **D10 — Largura, ajuste 3.** Em `core/_barra_gestao.html:62`, acrescentar opção explícita de quebra da fileira externa, consumida apenas pela Folha. O comportamento padrão continua `nowrap`. A Folha usa o mesmo markup com `wrap`, quadros encolhíveis e Atalhos dentro da largura. A fileira de competência, PDF e Raio-X também admite quebra. Usar a largura integral já disponível nas duas cascas. (app/templates/core/_barra_gestao.html:62, app/templates/folha/_gestao_barra.html:2, app/templates/folha/gestao.html:7)

- **D11 — Espaço da tabela.** Escolha técnica de sete colunas: seta 44 px, Colaborador 25%, Posto 20%, Escala 15%, Motivo 12%, Responsável com o restante e Dias 64 px. Permitir quebra nos textos compridos. As quatro horas ficam no detalhe aberto, abaixo das colunas, em uma fileira que pode quebrar. A casca cheia dispõe nominalmente de cerca de 1.340 px em 1366 e 1.894 px em 1920, pela margem, borda e padding atuais. Verificar a geometria efetiva da tabela e de seu contêiner no navegador. Dimensões medidas [nao verificado]. (app/static/css/hasner-ponto.css:275, app/static/css/hasner-ponto.css:293, app/static/css/hasner-ponto.css:411, app/templates/folha/_gestao_lista.html:8)

- **D12 — Leis de apresentação.** Reutilizar componentes de filtro, LED, PDF e gaveta da casa. Rótulos curtos, números, estados e ações disponíveis. A ajuda vem dos mapas existentes em tooltip. Preservar mensagens necessárias de vazio, frescor, carregamento e erro. (app/docs/LEIS-UI.md:39, app/docs/LEIS-UI.md:56, app/docs/LEIS-UI.md:68, app/docs/LEIS-UI.md:77, app/docs/LEIS-UI.md:95)

- **D13 — Custo.** A escala já vem nas duas consultas de cadastro. Legenda e quadro Dias operam em memória. O Raio-X roda ao ser aberto. A leitura do mensal acrescenta exatamente uma consulta dirigida à pessoa aberta. Preservar a paginação anterior à projeção. (app/folha/views_retrato.py:104, app/folha/views_gestao.py:83, app/folha/retrato_folha.py:1348, app/folha/views_retrato.py:545)

  Conta estática, com retrato não vazio:

  `Q = 5 + 2C + S + P`

  `C` = pares empresa/competência examinados pelo frescor de todas as empresas visíveis, `S` = consulta da empresa específica quando aplicável, `P` = operações da preferência.

  | Estado | BASE com 1 | BASE com 50 | A2.1 com 1 | A2.1 com 50 |
  |---|---:|---:|---:|---:|
  | Tela fechada | Q | Q | Q | Q |
  | Motivo/lista aberta | Q | Q | Q | Q |
  | Uma pessoa aberta | Q | Q | Q+1 | Q+1 |

  Com duas empresas visíveis, quatro pares examinados, empresa explícita e preferência estabelecida, exemplo de subtotal `15 → 15` e `15 → 16` com pessoa aberta. Para Todas, `14 → 14` e `14 → 15`. Autenticação, permissões e processadores de contexto entram na medição SQL real. (app/folha/views_retrato.py:154, app/folha/views_retrato.py:164, app/folha/views_retrato.py:201, app/folha/retrato_folha.py:1634, app/colaboradores/models.py:212)

- **D14 — Exclusões operacionais.** Nenhuma ação de Recalcular, Reavaliar vazios, cobrança ou fechar/reabrir competência é necessária para estas leituras. Os dois primeiros comandos pertencem às portas da tela anterior. (app/ponto/views.py:1254, app/ponto/views.py:1411, app/docs/CORTES.md:2214)

RED — escrever antes do código. Usar `BaseGestao`, data fixa, respostas reais das portas e dados de teste. (app/folha/tests/test_gestao_folha.py:40)

- **R1 — Coluna Escala (D2).** Pessoa com dois vínculos ativos de datas distintas, outro inativo e posto preenchido. Abrir motivo. Cabeçalho Escala próprio e descrição do ativo mais recente na célula correspondente. Outra pessoa sem escala mostra ausência. BASE: escala dentro de Posto. Mutantes: escolher vínculo antigo ou consultar escala por pessoa. (app/folha/views_retrato.py:107, app/templates/folha/_gestao_lista.html:35)

- **R2 — Raio-X (D3).** Retrato misto de empresas, tipos, donos e dias, com mais de uma página. Escolher empresa, período, saldo e responsável. Clicar no Raio-X da primeira e da segunda página. Mesmo recorte integral, grupos, pessoas, placar e competência da lente antiga. Conferir atualização do endereço depois de busca HTMX e Aceite quando Colab ativo. BASE: botão ausente. Mutante: usar os IDs da página ou omitir `saldo` do endereço. (app/folha/views_gestao.py:143, app/folha/views_retrato.py:565, app/folha/tests/test_retrato_raiox.py:169)

- **R3 — Legenda (D4).** Cadastro com os estados publicados em `LED_DA_LINHA`. Abrir Folha e trocar filtro. Legenda visível, pares cor/rótulo provenientes da autoridade e Colaborador na apresentação da Folha. BASE: legenda ausente. Mutante: copiar a tabela de cores no template ou omitir a legenda da resposta parcial. (app/folha/retrato_folha.py:1348, app/templates/folha/_gestao_barra.html:9)

- **R4 — Dias (D5, D6).** Cadastrar bloqueados com 1, 4 e 7 dias, um Cadastro sem dias, um bloqueado sem dias conhecidos, um apto e uma rescisão. Abrir Folha sem escolha: quadro ausente. Clicar Falta resolver: quatro faixas presentes. Clicar cada faixa: IDs e número da pílula concordam com `recortar`. Combinar com motivo e responsável. BASE: quadro ausente. Mutantes: contar datas em vez de pessoas, incluir Entram ou classificar ausência de dia como um dia. (app/folha/retrato_folha.py:465, app/folha/retrato_folha.py:954, app/folha/retrato_folha.py:1099)

- **R5 — Saldo no endereço (D5, D6).** Pessoa com sete datas gravadas, quatro dentro da janela selecionada. Abrir `?saldo=2a5` com o período, sem `f`. Quadro presente, faixa acesa e pessoa visível. Desligar retira somente saldo. Repetir com Cadastro, faixa válida vazia e `saldo` inválido. BASE: endereço filtra sem oferecer a pílula. Mutantes: condicionar quadro exclusivamente a `bloqueado`, usar dias fora da janela ou apagar filtros restantes. (app/folha/retrato_folha.py:714, app/folha/retrato_folha.py:1567)

- **R6 — Horas gravadas (D7).** Pessoa A com 160h trabalhadas, 12h noturnas, 8h extras e 2h DSR. Pessoa B com valores diferentes. Cadastrar mensal de A em outra competência com outros valores. Abrir motivo: nenhum total individual no HTML. Abrir A: exatamente os quatro valores do mensal escolhido. Alterar período: horas do mês permanecem. Abrir B: somente seus valores. Usar valores gravados distintos de qualquer resultado de apuração. BASE: quatro campos ausentes. Mutantes: consultar outro mês, trocar pessoa, recalcular ou somar dias escolhidos. (app/ponto/models.py:417, app/ponto/models.py:490, app/folha/views_gestao.py:95)

- **R7 — Zero, ausência e pertencimento (D7).** Um apto com quatro zeros gravados, uma rescisão com mensal e outra pessoa sem mensal. Expandir cada linha: zeros, valores da rescisão e traços, respectivamente. Pedir ID fora da empresa, motivo ou página: 404. BASE: apto sem motivo carece de seta e não há leitura das horas. Mutantes: trocar ausência por zero ou consultar fechamento antes da verificação de pertencimento. (app/folha/views_gestao.py:37, app/folha/views_gestao.py:88, app/folha/views_gestao.py:101)

- **R8 — Vocabulário e origem do PDF (D8, D9).** Pelo botão efetivamente renderizado na Folha, abrir PDF de `f=bloqueado&dono=colab&tipo=falta,ferias`, com pessoas correspondentes. Conferir no papel Falta resolver, Responsável, Colaborador e Motivo: Ausência. Repetir com `tipo=folga` isolado. Pelo botão do Fechamento, conferir a apresentação antiga e os mesmos IDs. Sem filtro, ambos contêm Entram e Rescisão. Segunda página e pessoa aberta conservam o mesmo recorte auditado. BASE: link sem origem e ambos os PDFs usam vocabulário antigo. Mutantes: aplicar vocabulário novo globalmente, ampliar tipo isolado ou exportar só a página. (app/folha/tests/test_gestao_folha.py:260, app/folha/tests/test_retrato_pdf.py:108, app/folha/views_retrato.py:503)

- **R9 — Custo ampliado (D13).** Estender R13/R14 da A1 com pessoas reais, escalas diferentes e mensais existentes. `CaptureQueriesContext` com uma e 50 pessoas, empresa específica e Todas, cheio, parcial e pessoa aberta. Exigir igualdade do SQL sem pessoa aberta contra a BASE e acréscimo de exatamente uma leitura mensal dirigida ao ID aberto. Instrumentar caminhos de classificar, lavrar, recalcular e montar TXT para rejeitar chamada nessas requisições. Comparar estados gravados antes/depois. BASE: falta consulta dos quatro campos no estado aberto. Mutantes: carregar mensais de toda a página, consultar escala individualmente ou chamar Raio-X na abertura inicial. (app/folha/tests/test_gestao_folha.py:727, app/folha/tests/test_gestao_folha.py:747)

- **R10 — Navegador e ajuste 3 (D10–D12).** Ampliar a sonda R15 nas duas cascas reais, em 1366 e 1920. Testar também 500 px para Atalhos. Usar nomes, postos e escalas longos, todos os quadros visíveis, pessoa aberta e paginação. Exigir acesso às sete colunas, legenda, filtros, PDF e Raio-X, sem rolagem lateral do documento nem da tabela nas larguras exigidas. A 500 px medir os limites do quadro Atalhos e de seus botões. Preservar cliques, histórico, gavetas e console limpo da A1. BASE: coluna, legenda, Raio-X e Dias ausentes, fileira externa `nowrap`. Mutantes: retirar quebra, aumentar largura mínima da tabela ou esconder Escala para caber. (app/templates/core/_barra_gestao.html:62, app/folha/tests/test_smoke_gestao_folha.py:298, app/folha/tests/test_smoke_gestao_folha.py:588)

leitores:

- `app/folha/views_retrato.py:89` e `app/folha/views_retrato.py:132` — cadastro, universo e recorte compartilhado.
- `app/folha/views_gestao.py:60` — projeção paginada e seleção individual.
- `app/folha/retrato_folha.py:552`, `app/folha/retrato_folha.py:749`, `app/folha/retrato_folha.py:1520` — saldo, combinação de filtros e período.
- `app/folha/views_retrato.py:517` — Raio-X existente.
- `app/folha/retrato_folha.py:1334` — legenda existente.
- `app/folha/views_retrato.py:375` — PDF existente.
- `app/templates/ponto/_fech_linha.html:49` — referência das quatro horas.
- `app/ponto/models.py:417`, `app/ponto/models.py:472` — campos do mensal gravado.

escritores:

- `app/folha/management/commands/lavrar_retrato_folha.py:77` — retrato.
- `app/ponto/services/fechamento.py:1233`, `app/ponto/services/fechamento.py:1265`, `app/ponto/services/fechamento.py:1382`, `app/ponto/services/fechamento.py:1403` — horas e DSR do mensal.
- `app/folha/views_retrato.py:499` — trilha existente do PDF.
- `app/colaboradores/models.py:212` — preferência de empresa já existente.
- Escritores novos = 0. (app/docs/CORTES.md:2214)

leis lidas:

- Aval da etapa 2 e escopo A2. (app/docs/CORTES.md:2214)
- Registro dos três ajustes. (app/docs/BACKLOG.md:3058)
- L1, L2, L4–L10 de UI — autoridade, ação disponível, feedback, filtro único, ajuda, diálogo, PDF e ícones. (app/docs/LEIS-UI.md:12, app/docs/LEIS-UI.md:23, app/docs/LEIS-UI.md:39, app/docs/LEIS-UI.md:56, app/docs/LEIS-UI.md:68, app/docs/LEIS-UI.md:77, app/docs/LEIS-UI.md:87, app/docs/LEIS-UI.md:95, app/docs/LEIS-UI.md:120)
- L-001, L-002, L-026, L-095 — origem, testemunha leitora, competência e dinheiro gravado. (app/docs/LEIS.md:59, app/docs/LEIS.md:60, app/docs/LEIS.md:77, app/docs/LEIS.md:115)
- L-117, L-121 e L-123 — lei por corte, projeções e padrão nomeado. (app/docs/LEIS.md:140, app/docs/LEIS.md:144, app/docs/LEIS.md:146)
- DINHEIRO itens 1–3 e rito das duas cascas. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20, .claude/skills/dinheiro-e-exportacao/SKILL.md:36, .claude/skills/dinheiro-e-exportacao/SKILL.md:46, .claude/skills/front-ui/SKILL.md:14)
- A regra escrita resolve apresentação, fonte, ausência de mensal, saldo e custos. Larguras, fragmentos e encaixe são decisões técnicas. (CLAUDE.md:203)

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; ponto/; motor; migration; regra nova de motivo, dono, dia, universo ou de quem entra no TXT; a parte B; alterar a geração do TXT neste lote; alterar o Fechamento, Exportar ou menu; cálculo ao abrir a tela; nenhum except novo que engula erro, nenhum fallback; rodar suite; py_compile e compileall; commit. [nao verificado]

ENTREGA: primeira linha do r.md `RESUMO: verde|achado | proximo: <passo> | onde: arquivo:linha`. Uma linha por decisão com arquivo:linha e teste que prova. Conta de consultas da BASE e da entrega com 1 e 50 pessoas, fechada, motivo aberto e pessoa aberta. Medida de tempo das mesmas requisições. Por que cada RED falha na BASE e o mutante de cada regra. Geometria nas quatro combinações de casca/largura e a prova de Atalhos a 500 px. Linha LEI-AKITA com juízes novos = 0. (CLAUDE.md:63, CLAUDE.md:175, app/docs/CORTES.md:2214)

BRIEF>>>

<<<BRIEF A2.2 — Gerar TXT na gaveta

BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)
PAPEL: construir
OBRA: FOLHA-GESTAO-ETAPA-2, parte A, fatia A2, lote 2 de 2.
APETITE: uma passada, dentro do teto compartilhado da A2. (app/docs/CORTES.md:2214)

ARQUIVOS: app/folha/views_gestao.py, app/folha/views.py, app/template

[truncado em 20000 de 43632 caracteres]

## 27/12 02:02 · sessao a4facc0046e7 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir R1–R11 | onde: app/core/tests/smoke_feriado_chromium.js:67

### Decisões

- **P-1:** leitura do documento principal por `Runtime.evaluate` ao terminar a observação. Nó ausente devolve `None`. Provas R9, R10 e R11. `app/core/tests/smoke_feriado_chromium.js:67`
- **P-2:** espera pelo primeiro veredito final preservada, inclusive após navegação. Provas R3, R7 e R10. `app/core/tests/smoke_feriado_chromium.js:87`
- **P-3:** as três sondas receberam `data-smoke-pendente`, com retirada na conclusão. Prova do protocolo em R2. `app/core/tests/test_smoke_chromium_fio_geofence.py:58`, `app/core/tests/test_circulo_de_bater_geometria.py:78`, `app/folha/tests/test_raiz_disputa_col476.py:42`
- **P-4:** mantidos os 4 s de relógio. A aceleração por orçamento virtual exigiria provar a entrega dos erros tardios e a leitura após navegação também no caminho de expiração virtual. R6 atualmente exige quatro segundos reais. Essa equivalência permanece [nao verificado]. `app/core/tests/test_smoke_veredito_encerra.py:187`

### Censo de P-1

| Leitor | Dependência |
|---|---|
| `app/core/tests/test_smoke_chromium_fio_geofence.py:156` | Exige veredito presente no cenário saudável. |
| `app/core/tests/test_smoke_chromium_fio_geofence.py:187` | Aceita explicitamente `None` como prova de que a página foi embora. |
| `app/chamados/tests/test_bo_rotulo_encerrado.py:269` | Propaga `None`, posteriormente rejeitado nas linhas 410 e 466. |
| `app/core/tests/navegador_com_portas.py:146` | Encaminha a leitura pela porta compartilhada. |
| `app/folha/tests/test_smoke_gestao_folha.py:147` | Trata ausência como texto vazio para comparação com o endereço esperado. |

O fio de geofence é o único leitor encontrado que aceita expressamente a ausência como prova positiva de navegação. `app/core/tests/test_smoke_chromium_fio_geofence.py:187`

### Quedas de x_4

- **cura_porta:** a BASE publicou o veredito guardado da página anterior. A correção está em `app/core/tests/smoke_feriado_chromium.js:67`.
- **cura_telas e cura_outras:** nenhuma queda registrada. `x_4_o_recorte.txt:2–3`
- **RED e quatro rodadas de mutantes:** quedas esperadas, com `certo=sim` no recorte. As causas individuais das falhas sem traceback fornecido permanecem [nao verificado]. `x_4_o_recorte.txt:4–8`

### RED novos

Motivos previstos por leitura do código. Execução [nao verificado].

| Teste | Por que falha na BASE | [nao verificado]
|---|---|
| R9 — `test_smoke_veredito_encerra.py:198` | Devolve `OK` do documento anterior quando deveria devolver `None`, preservando o erro de console. |
| R10 — `test_smoke_veredito_encerra.py:204` | O novo documento contém `NOVO` enquanto ainda carrega. A BASE conserva `OK`. Inclui os casos de navegação anterior ao primeiro veredito. |
| R11 — `test_smoke_veredito_encerra.py:214` | O dublê também emite um binding do iframe. A BASE aceita `IFRAME`; a leitura principal deve continuar devolvendo `OK`. |

### Mutantes para o Code

| Regra | Trecho correto → mutante | Teste que deve morrer | [nao verificado]
|---|---|---|
| P-1 | `leVereditoFinal().catch(falha)` → `publica(ultima)` | R9, R10, R11 |
| P-2 | `if (!ultima.pronto \|\| assentando) return;` → `if (assentando) return;` | R3, R10 |
| P-3 | `no.hasAttribute('data-smoke-pendente') \|\| no.textContent === 'PENDENTE'` → `no.textContent === 'PENDENTE'` | R2 |
| P-4 | `Number(observacaoMs)` → `0` | R6 |

Referências dos mutantes em `app/core/tests/smoke_feriado_chromium.js:88`, `:92` e `:269`. Mordidas [nao verificado].

### Entrega

- Seis arquivos autorizados alterados.
- AST dos cinco arquivos Python e `git diff --check` passaram.
- Nenhum `__pycache__` encontrado.
- Sintaxe JavaScript [nao verificado]. Node indisponível no PATH.
- R1–R8, R9–R11, mutantes e navegador real aguardam certificação pelo Code e opus. [nao verificado]

## 27/12 02:00 · sessao 981038a8785e · - · - · origem=Ronald (tmux)

Censo nominal e referências enviados ao coordenador.

Achados adicionais para a fatia 3:

- Alterações do cadastro empresarial podem modificar competência e ingresso de HE na fila. `app/colaboradores/services/estrutura.py:20-24`; `app/colaboradores/admin.py:7-19`; `app/ponto/janelas.py:49-74`.
- Chegada e exibição da pergunta no aparelho alimentam a coluna de apresentação prevista pelo lote 1. Podem ser lidas pelas referências originais. `app/chamados/services/pergunta_no_aparelho.py:28-87`; `app/chamados/services/resolver_caso.py:399-443`.
- A frase do caso pode conter assunto ou título livre. A projeção deve preservar as restrições de conteúdo do aval. `app/chamados/services/resolver_caso.py:151-169`.
- A lista fechada de tabelas fotografadas pela E4B deverá acompanhar a instalação dos avisos na fatia 3. `app/chamados/services/foto_e4b.py:18-29`; `app/chamados/tests/test_e4b_c4v7_memoria.py:434-441`.

Execução dos testes, cobertura de chamadas dinâmicas e comportamento em produção [nao verificado]. [nao verificado]

## 27/12 01:59 · sessao f76f27af58d5 · - · - · origem=Ronald (tmux)

Seção 7 entregue ao coordenador, com as 31 portas atualizadas e o efeito correspondente na projeção.

Foram encontrados atos adicionais:

- **Cadastro da empresa:** alteração do limite de HE, da situação ativa e do corte da competência. `app/colaboradores/admin.py:7-19`, `app/colaboradores/views.py:633-635`, `app/ponto/janelas.py:48-75`.
- **Chegada e exibição da pergunta no aparelho:** dois fatos independentes, com escritor próprio. Sua adoção pela lista do lote 2 permanece [nao verificado]. `app/chamados/services/pergunta_no_aparelho.py:28-85`, `app/chamados/services/resolver_caso.py:440-443`.
- **Cadastro de feriados gerais:** criação, edição, importação e exclusão, além da marca de feriado do posto. `app/core/views_config.py:41-88,144-201`, `app/core/signals.py:15-44`.
- **Cadastro de tipos de ausência:** alteração do efeito e da apresentação, com invalidação do catálogo. `app/ponto/services/ausencia.py:2027-2053`, `app/ponto/models.py:567-610,1281-1284`.

A transferência entre empresas foi identificada como subporta do ato 23, alcançando as competências e os retratos da empresa anterior e da nova. `app/colaboradores/views.py:1614,1635-1651`, `app/chamados/juizes.py:2669-2679`.

Nenhum arquivo alterado.

## 27/12 01:59 · sessao f354eb46b719 · - · - · origem=Ronald (tmux)

### 1. Precedentes

- **RetratoFolha** declara fonte, escritor e reconstrução. Usa `montar_linhas`, que chama `fora_da_folha`, com um relógio por rodada. A chave é empresa, mês e ano. Guarda dados de classificação e busca o nome no cadastro. O comando usa `--apply`, oferece simulação e é idempotente. O modelo não possui campo explícito de versão do juiz. `app/folha/models.py:317-403`, `app/folha/management/commands/lavrar_retrato_folha.py:2-25,33-81`, `app/folha/retrato_folha.py:1380,1417`.
- **EventoCelula** declara escritor `emitir_evento_celula`, consumidor e fontes do aviso. Aceita eventos repetidos, guarda identificadores inteiros, confirmação, tentativas e três índices parciais. A ausência de unicidade do pendente evita perder um fato novo durante seu processamento. O consumidor tem exclusividade por schema, limite de cinco tentativas, retenção de sete dias para processados e prazo de 45 segundos. `app/escala/models.py:2006-2040`, `app/ponto/portas/celula.py:1726-1737`, `app/chamados/reconciliador.py:1541-1603,1654-1741`.
- **HE** usa `MetricaSnapshot`, cuja fonte é `dia['he_fora_da_janela']`, produzido pelo montador e juiz existentes. O escritor `lavrar` substitui a foto da competência e a relavra individual substitui ou retira a pessoa, conservando o carimbo do lote. Há trava mesmo antes da primeira foto. Nem o modelo nem esse escritor possuem campo explícito de versão do juiz. A reconstrução da Resolver deve ler o retrato, pois `apurar_lote` pode revogar decisões e, portanto, alteraria fatos. `app/inteligencia/models.py:81-108`, `app/ponto/services/he_pendente_lavrado.py:2-29,186-259,268-346`.
- **Versão obrigatória**. A regra das projeções exige fonte, versão e comando. O precedente de versionamento real é `versao_para`, por dia e empresa. A nova tabela precisa carimbar a versão do conjunto de autoridades que refletem a lista, com reconstrução a cada mudança de juiz. `app/docs/PLANO-PADROES.md:11,28-34`, `app/ponto/services/cartorio.py:288-306`.

### 3–4. Escritor, comando e concorrência

Decisão técnica proposta: `chamados/services/lista_resolver_lavrada.py` possui a única escrita das linhas e a confirmação dos avisos. Extrair de `resolver.fila` o universo canônico anterior à separação de folhas pagas, preservando a chamada das mesmas funções. Atualmente `fila` retorna os pagos somente em contagens, insuficientes para reconstrução caso a caso. `app/chamados/services/resolver.py:99-120,170-193`.

Registrar `ESCRITORES` por campos exclusivos e acrescentar selo por entidade, pois o contrato atual casa nomes de campo e não distingue a entidade. Declarar escritor e idempotência na MATRIZ. `app/core/tests/test_contract_escritores_estado.py:12-39`, `app/core/contratos_estruturais.py:90-105`.

Usar uma trava advisory exclusiva por schema, adquirida antes da fotografia, compartilhada entre reconstruções e publicações individuais. Portas de fatos apenas inserem avisos. O escritor lê fontes mediante SELECT comum e toma travas próprias da projeção depois da leitura. A ordem existente, quando aplicável às portas reais, é retrato HE → colaboradores por PK → disputas → chamados → perguntas, com empresa precedendo colaboradores nas portas pertinentes. `app/chamados/reconciliador.py:1548-1577`, `app/chamados/models.py:3246-3350`, `app/ponto/portas/celula.py:1084-1093`.

Para `reconstruir_lista_resolver`, escolher inicialmente lotes de 50 pessoas dentro de uma fotografia comum da frota e uma transação de publicação. Executar comparação integral antes do commit, contar diferenças por campo e tipo, confirmar somente avisos explicitamente presentes na fotografia. Em queda anterior ao commit, desfazer todas as escritas e retomar pela repetição idempotente. Essa escolha evita retomar parcialmente com fotografias de momentos diferentes. Precedente da fotografia `REPEATABLE READ` e relógio único em `app/chamados/management/commands/medir_ramo_slot_celula.py:264-279`.

O x_7 soma 35,711 segundos em quatro passos, para 5.971 chamados. Usando os 556 colaboradores de x_3 apenas como hipótese de escala, seriam aproximadamente 3,21 segundos por lote de 50 e 321 segundos por 5.000 pessoas. O tempo de cada lote, da escrita, da HE, do enriquecimento e do comando completo permanece [nao verificado].

O comando exige declaração em `FORA_DE_PIPELINE`, sem agenda nesta fatia. O selo B6.1 enumera todos os comandos e proíbe ausência ou duplicidade de casa. `app/config/crons.py:843-860,1533-1536`, `app/chamados/tests/test_contract_crons.py:230-255`.

### 8. Arquivos e cruzamentos

- Codex constrói `app/chamados/models.py`, migration, escritor, adaptação do leitor canônico, comando, testes e máscara de dados pessoais.
- Opus altera `app/config/crons.py` e qualquer caminho com segmento `models/`. O arquivo `models.py` pode ser construído pelo Codex. `CLAUDE.md:331-334`, `bin/codex_pergunta.sh:319-329,963`.
- DIA altera a autoridade consumida e exige reconstrução, sem demandar edição de `ponto/` pela fatia 2. `app/docs/BACKLOG.md:1946`, `app/docs/PLANO-PADROES.md:28-34`.
- FOLHA-GESTAO e PILHA têm suas sequências próprias. `app/docs/BACKLOG.md:3059,826`.
- CAMPO divide `app/colaboradores/services/estrutura.py` e a largura de `painel_campo.html` com a LISTA. A fatia 2 pode apenas chamar os leitores de cadastro e evitar esse conflito. `app/docs/CORTES.md:2362`, `app/docs/BACKLOG.md:3063`.
- O rito coordena por arquivo comum. O estado efetivo dos pousos e os diffs de outras cópias estão [nao verificado]. `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

## 27/12 01:53 · sessao 3fd28755139f · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | fila 0 | commit f8b6067f230d7a75a3b0a7025a6d61e9d5c34571 | proximo: conferir provas da prévia e seguir leitura final no opus | onde: app/docs/CORTES.md:2432

**1. Guarda**

- O fio e o modal chamam o juiz compartilhado com os parâmetros originais. A Resolver passa `estado_primeiro=True`. Ambos chegam a `_avisar`, que consulta o universo do titular antes de qualquer push. `app/chamados/views.py:765,1056`, `app/chamados/views_resolver.py:294`, `app/chamados/services/fio.py:1120-1135,1157-1170`.
- A exclusão abrange exatamente os seis módulos internos, independentemente de status, janela ou arquivamento. Nos comuns, permanecem o título `💬 Resposta do DP`, os primeiros 80 caracteres e os destinos anteriores. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/services/fio.py:1124-1132`.

**2. Intervalo após o commit** [nao verificado]

- Interno que virou comum antes da consulta recebe o aviso. Comum que virou interno tem ambos os envios suprimidos. Excluído ou transferido para outro titular também fica sem aviso. `app/chamados/services/fio.py:1122,1157`, `app/chamados/services/janela_colab.py:49-53`.
- Existe uma janela entre a consulta e os envios, cuja guarda já existe com a mesma forma na main, conforme x_3. Ocorrência efetiva de reclassificação em produção: [nao verificado].

**3. Preservação das duas fatias**

- Permanecem as guardas de resposta web/app, leitura unitária, leitura em lote, GET do app e contagem dos não lidos. A prioridade das perguntas pendentes também permanece. `app/chamados/views.py:1151,1238,1255`, `app/api/views.py:981,1032`, `app/chamados/services/pergunta_no_app.py:146-162`.
- A gaveta conserva os envelopes parcial e final, a transição antes da nota e o rollback na recusa. O fio conserva a nota anterior à transição e seu aviso mesmo quando a transição é recusada. `app/chamados/services/fio.py:851-870,1139-1173`, `app/chamados/views_resolver.py:283-306`.
- Nenhuma perda identificada na resolução apresentada por x_3 e x_4. Identidade integral entre os commits históricos: [nao verificado]. [nao verificado]

**4. Contatos com a main**

- Os auxiliares de `acoes_chamado.py` mantêm as assinaturas esperadas pela gaveta. A guarda adicional da resposta livre no detalhe também foi preservada. `app/chamados/services/acoes_chamado.py:27-56,286,342-372`, `app/chamados/services/fio.py:911-926,1142-1154`.
- A restrição de correção em `models.py` incide sobre `reabrir_por_colab`. A correção administrativa continua pela porta própria. `app/chamados/models.py:2716-2738,2786,2811`, `app/chamados/services/fio.py:1041-1046`.
- As ações administrativas do detalhe conservam o acesso do gestor. A Resolver mantém a exigência de `ver_saude_sistema` e a permissão contextual do chamado. `app/chamados/views.py:386-391`, `app/chamados/views_resolver.py:38-41`, `app/chamados/services/fio.py:1110-1113,1144-1147`.

**5. Outros avisos**

- Recusar pergunta envia uma mensagem genérica para responder novamente, após o commit da Resolver. A pergunta interna continua respondível por autorização expressa do aval. `app/chamados/services/validacao.py:1105-1122`, `app/docs/CORTES.md:2263-2264`.
- Corrigir resposta grava a trilha e chama a validação. Nenhum envio do texto da correção identificado nesse percurso. `app/chamados/services/acoes_disputa.py:451-490`.
- Cobrar usa o texto próprio de cobrança, expressamente preservado pelo aval do sigilo. `app/chamados/views_cobrar.py:52-65`, `app/docs/CORTES.md:2263`.

**6. Prova dos testes** [nao verificado]

- Há teste pela porta real do fio para os seis módulos internos e os comuns, conferindo persistência, status, ausência de ambos os pushes nos internos e argumentos exatos nos comuns. `app/chamados/tests/test_chamado_interno_fatia2.py:328-351`.
- A gaveta tem testes pela porta real para envio após commit, recusa e rollback. A prova específica do interno pela gaveta e do defeito plantado em p23/previa: [nao verificado]. `app/chamados/tests/test_resolver_decide.py:131-199`.

**Caronas**

- LARGURA não interfere no juiz da junção. Preserva o identificador da tela e troca a classe visual. `app/templates/chamados/resolver.html:6`, `app/static/css/hasner-ui.css:1345-1346`.
- REGISTRO apresenta os dois avais no estado informado, em ambos os documentos. `app/docs/CORTES.json:3980,3996`, `app/docs/CORTES.md:2016,2095`.
- ROTEIRO atual exige o conjunto dos chamados, a pergunta correta, a batida efetivamente gravada e a saída dos casos resolvidos. A coleção guarda o HTML decodificado. Sem o histórico Git na cópia, eventual afrouxamento em relação ao roteiro anterior e os resultados de p23 ficam [nao verificado]. `app/core/tests/test_smoke_resolver.py:293-297,378-402,419-440`.

Nenhum bloqueio novo demonstrado na junção. Os dois pontos de HE seguem sob o aceite de Ronald. `app/docs/CORTES.md:2428-2430`.

## 27/12 01:51 · sessao 20edc031bcdb · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code executar os 16 testes | onde: app/ponto/tests/test_resolver_passa_na_frente.py:205

- **B-1:** Acrescentada a função real `mensagem_recusa_admin` ao módulo falso. Diff de uma linha, com todas as cobranças preservadas.
- **B-2:** Nenhum outro dublê precisa de ajuste. As recusas exercitadas ocorrem antes do lançamento da ausência (`veredito_celula.py:530,544`). O dublê de aviso continua suficiente (`test_resolver_passa_na_frente.py:565`).
- **B-3:** Nenhuma ocorrência adicional encontrada na busca estática. Execução [nao verificado].
- **Mutante:** Remover a linha 205 restaura a causa do `ImportError` no `setUp`, linha 225.

Suite não executada. Aprovação dos 16 testes [nao verificado]. [nao verificado]

## 27/12 01:50 · sessao 2a3f4bb1da68 · RELATO-ENXUTO-1212-1305 · leitura · origem=Code

RESUMO: achado | proximo: adaptar leitores antes de mover o diario | onde: bin/gerar_inventario.py:376

## 1. O que mudou desde 12/12

| Sitio | Situacao hoje |
|---|---|
| `rc_sem_colher` | Continua lendo o RELATO inteiro. O universo de RCs tem janela de 24 h pelo mtime. [bin/rc_sem_colher.py:238-260,891-907] |
| `colher_rc` | Continua lendo marcas historicas para evitar colheita repetida. Nao tem limite de idade do RC. [bin/colher_rc.py:38-44,94-133] |
| Disjuntor B3 | Continua fotografando o arquivo inteiro duas vezes por tentativa, com ate tres tentativas. Decide pelo topo e pela elegibilidade da resposta. [bin/disjuntor.py:1229-1356] |
| Disjuntor DESPACHO | Continua procurando a excecao no arquivo inteiro, sem prazo de expiracao. [bin/disjuntor.py:4152-4185] |
| Stop e handoff | Continuam usando o bloco do topo, delimitado pela primeira `## ` ou segundo `# RELATO`. [bin/hook_stop_fila1.py:518-590] [bin/handoff_sessao.sh:94-135] |
| Prova de ato | Stop, commit e publicador continuam verificando exclusivamente o RELATO vivo nas respectivas portas. [bin/hook_stop_fila1.py:1830-1862] [bin/relato_prova_no_commit.sh:8-12] [bin/relato.sh:69-76] | [nao verificado]
| `relato.sh` e raspador | Continuam publicando apenas o RELATO vivo. O commit e feito no repositorio publico. [bin/relato.sh:226-262] [bin/raspar_publico.py:23-40] | [nao verificado]
| Selos de registro | A Fatia 2 continua exigindo o registro no vivo. A dieta anterior ja provocou uma regressao desse contrato. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261] [app/docs/BACKLOG.md:1957] |
| Selo de data | **Mudou.** Reconhece tres formatos de titulo, inclui rascunhos e limita a referencia temporal pela hora atual. A fiscalizacao continua exclusiva do vivo. [bin/tests/test_hora_da_secao_nao_e_futura.sh:7-12,33-115] |
| `gerar_cortes` | Preserva os marcadores SEUS-CORTES, le e regrava o arquivo inteiro. [bin/gerar_cortes.py:114-152] |
| `deploy_agendado` | Continua regravando o arquivo inteiro e enviando o vivo ao gist. [bin/deploy_agendado.sh:31-46,68-77] | [nao verificado]
| `disco_estado` | Continua lendo integralmente e editando o topo sob a trava do vigia. [bin/disco_estado.py:413-446] |
| `esteira_vigia` | Continua com a trava do diretorio, temporario unico e substituicao atomica. [app/core/esteira_vigia.py:819-936] |
| `gerar_estado` | Continua lendo a trilha do disjuntor e a fotografia do disco. [bin/gerar_estado.py:276-280,302-310] |
| `alarme_sessao_ociosa` | **Retirado**, inclusive seu cron e selos, pela LIMPEZA-2. [app/docs/LAPIDES.md:1012-1018] |
| `fabricante.sh` | **Retirado** pela LIMPEZA-1. Saem do censo suas duas portas de escrita. [app/docs/LAPIDES.md:1008-1010] |

### Leitor ausente do censo anterior

**`gerar_inventario.py`** abre o RELATO inteiro e resolve referencias `RELATO.md:N` da GRADE por numero de linha e identidade da obra. Mover linhas pode invalidar referencias, inclusive a registros que permaneçam no vivo. A data exata de introducao desse leitor desde 12/12 e [nao verificado]. [bin/gerar_inventario.py:376-430,442-466]

Existem referencias desse tipo em `app/docs/GRADE-MESTRA.json:70,743`. Parte delas aparentemente ja esta desatualizada. O numero de referencias validas que uma rotacao efetivamente quebraria e [nao verificado].

O integrador tambem merece entrada explicita no censo de escritores. Possui quatro chamadas ao escritor do vigia, duas sem data na mensagem. [app/core/integrador_lote.py:649,743,757,768]

Outros escritores novos e a leitura direta pelos executaveis externos `verordem`, `vercode`, `verpouso` e `vercota` ficam [nao verificado].

## 2. Commit a cada linha [nao verificado]

| Periodo | Commits que tocam RELATO | Total | Proporcao | [nao verificado]
|---|---:|---:|---:|
| 12 a 20/12, dias informados | 50 | 555 | 9,0% |
| 21 e 22/12 | 604 | 742 | 81,4% |
| 23 a 26/12 | 35 | 153 | 22,9% |
| Total informado | 689 | 1.450 | 47,5% |

[x_3_medida.txt:5-34]

A frequencia caiu substancialmente nos ultimos quatro dias, para 8,75 commits/dia. Entretanto, os picos de 249 e 355 demonstram que a frequencia elevada voltou durante dezembro. [x_3_medida.txt:14-19] [nao verificado]

**O item (3) ainda nao pode ser declarado cumprido.** O dado mede commits que tocaram o RELATO. A quantidade de commits exclusivamente de docs, a autoria e o agrupamento efetivo de linhas por marco sao [nao verificado]. [nao verificado]

A saida ja existe pela L-106, que manda incorporar docs ao commit do marco. O timer continua fechando lotes do espelho publico. Minha recomendacao e usar esses dois caminhos existentes, sem introduzir commit automatico privado adicional. [app/docs/LEIS.md:134] [bin/relato.sh:243-262] [nao verificado]

## 3. Entrada de obra

### (1) Ja faz?

Parcialmente. A skill e a L-109 ja mandam arquivar o RELATO com mais de tres dias. O destino previsto hoje por elas e `RELATO-ARQUIVO.md`. [‎.claude/skills/relato-e-pendentes/SKILL.md:18] [app/docs/LEIS.md:137]

O destino diario do aval e a compatibilidade dos leitores ainda precisam de execucao. [bin/rc_sem_colher.py:891-907] [bin/gerar_inventario.py:376-401] [x_1_aval.txt:1]

### (2) Quanto afeta?

| Medida | 12/12 | 27/12 |
|---|---:|---:|
| RELATO vivo | 3.304.725 B | 6.547.675 B |
| Linhas | 10.531 | 24.802 |

O vivo praticamente dobrou em bytes e cresceu 135,5% em linhas. Existem 19.667 linhas antes da primeira secao, equivalentes a 79,3% do arquivo. Para chegar abaixo de 200 KB, precisam sair mais de 96,9% dos bytes atuais. [x_2_censo_1212.md, medida inicial] [x_3_medida.txt:3-4,36]

A copia tem 24.625 linhas no vivo, portanto a medida de producao e a copia sao fotografias distintas. [app/docs/RELATO.md:24625] [x_3_medida.txt:4]

Impacto em colaboradores e minutos por competencia [nao verificado]. A medida disponivel caracteriza custo de instrumento. [x_3_medida.txt:1-38]

**Custo das leituras integrais**, usando os 6.547.675 bytes de x_3.

| Leitor | Leituras/minuto | Custo logico |
|---|---:|---:|
| Juiz RC durante espera | Ate aproximadamente 12 | 78,57 MB/min |
| Disjuntor B3 | Conforme eventos | 13,10 MB/tentativa dupla |
| Prova do publicador | 0,2 | 1,31 MB/min | [nao verificado]
| Raspador | 0,2 | 1,31 MB/min |
| Disco | 0,2 | 1,31 MB/min |
| Inventario | Ate 0,2 | 1,31 MB/min |

[bin/rc_sem_colher.py:2-9,891-907] [bin/disjuntor.py:1302-1356,4025-4038] [bin/hasner-relato.timer:4-8] [bin/relato.sh:69-76,175-176,226-231] [bin/disco_estado.py:413-446] [bin/gerar_inventario.py:698-718]

As quatro leituras periodicas representam aproximadamente **5,66 GB/dia de bytes logicos**, supondo 288 rodadas completas. O tempo efetivo de processamento, cache e I/O fisico e [nao verificado].

Stop, commit, colheita, cortes, deploy e escritores da esteira acrescentam leituras por evento. A frequencia efetiva desses eventos por minuto e [nao verificado]. [bin/hook_stop_fila1.py:1830-1839] [bin/relato_prova_no_commit.sh:8-12] [bin/colher_rc.py:142-168] [bin/gerar_cortes.py:114-152] [bin/deploy_agendado.sh:31-46] [app/core/esteira_vigia.py:865-936] [nao verificado]

### (3) Cabe na saida existente?

**A limpeza parcial, sim.** A sessao pode aplicar manualmente a regra dos tres dias, preservando os registros necessarios e provando a conservacao das linhas. [‎.claude/skills/relato-e-pendentes/SKILL.md:18]

O cumprimento integral do aval exige resolver os leitores historicos. O precedente registrado da Fatia 2 demonstra que uma rotacao indiscriminada ja quebrou a bateria. [app/docs/BACKLOG.md:1957]

### (4) Depende de obra viva?

Ha sobreposicoes registradas que precisam de encaixe pela ENTRADA-DE-OBRA.

- `SELO-LE-O-RELATO-ROTACIONADO`, nos registros historicos. [app/docs/BACKLOG.md:1957]
- `PUBLICADOR-NUMA-PASSADA`, em `relato.sh`, disco e raspador. [app/docs/BACKLOG.md:3392] [nao verificado]
- `B3-SOLTA-LE-SO-A-SESSAO-ATUAL`, no juiz B3. [app/docs/BACKLOG.md:3390]

O estado efetivo das worktrees dessas obras e [nao verificado]. Se estiverem unificando os mesmos sitios, a mudanca entra como fatia da dona, conforme `CLAUDE.md:273-276`.

DIETA, SELO-SO e PETREA ja apresentam efeito no codigo da copia. [bin/codex_pergunta.sh:970-971,338-358] [bin/suite_impacto.py:289-306]

## 4. Comparacao das saidas

### (a) Apenas mover

| Leitor | Janela suficiente no vivo | Quebra ao mover |
|---|---|---|
| RC | Hoje e ontem, conservando todas as marcas pertinentes ao RC vivo | Falso `RC SEM COLHER` ou perda de `RC SEM PROXIMA`. [bin/rc_sem_colher.py:238-260,487-601] |
| Colheita | Sem janela fixa | Recolhe RC antigo ou aceita tipo de marca conflitante. [bin/colher_rc.py:38-44,94-133] |
| DESPACHO | Sem janela fixa | Perde excecao valida de despacho. [bin/disjuntor.py:4152-4185] |
| B3 | Ate consumir a resposta elegivel, independentemente dos dias | Obra continua travada. [bin/disjuntor.py:1229-1299] |
| Prova de ato | Sem janela fixa | Atos arquivados escapam da fiscalizacao. Separar ato e PROVA pode causar recusa indevida. [bin/relato_afirma_com_prova.py:30-50,81-118] |
| Registro Fatia 2 | Ate cumprir a obrigacao do registro | Selo perde a prova do pedido. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261] |
| Data | Desde 24/10/2026 | Titulos movidos deixam de ser fiscalizados. [bin/tests/test_hora_da_secao_nao_e_futura.sh:33-115] |
| Inventario | Sem janela fixa; depende tambem da posicao | Referencias numericas deixam de resolver a evidencia. [bin/gerar_inventario.py:376-401] |
| Publicador e gist | Todo o historico que hoje publicam | Dias retirados somem do espelho atualizado. [bin/relato.sh:226-262] [bin/deploy_agendado.sh:46] | [nao verificado]

A quantidade de bytes que precisaria permanecer para satisfazer todas essas restricoes simultaneamente e [nao verificado].

### (b) Adaptar leitores, depois mover

**Recomendo (b).** O inventario indexado por linha, a colheita sem prazo e os selos de registro impedem estabelecer uma janela universal segura para (a). [bin/gerar_inventario.py:376-401] [bin/colher_rc.py:94-133] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261-329]

O menor desenho e aproveitar os leitores, escritores e publicador existentes, mantendo a rotacao como ato manual do marco. O juiz de RC deve continuar limitado ao universo de 24 h. A leitura dos demais registros historicos segue a necessidade particular de cada consumidor. [bin/rc_sem_colher.py:238-260] [app/docs/LEIS.md:134,137] [nao verificado]

## 5. Pedido de construtor

**OBRA RELATO-ENXUTO-1212-1305**

Apetite proposto de duas fatias, no maximo duas voltas por fatia. Teto total de 400 linhas de codigo alteradas, 500 de testes e 40 de alteracoes de conduta. Contagem da movimentacao documental registrada separadamente. Se exceder o teto, aplicar o rito de `CLAUDE.md:277-282`. [nao verificado]

### ARQUIVOS

- RC e colheita — `bin/rc_sem_colher.py`, `bin/colher_rc.py`.
- B3 e Stop — `bin/disjuntor.py`, `bin/hook_stop_fila1.py`.
- Prova e publicacao — `bin/relato_afirma_com_prova.py`, `bin/relato_prova_no_commit.sh`, `bin/relato.sh`, `bin/deploy_agendado.sh`.
- Inventario — `bin/gerar_inventario.py`, `app/docs/GRADE-MESTRA.json` e sua projecao existente.
- Registro e selos — `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py` e testes existentes abaixo.
- Conduta e movimentacao — `.claude/skills/relato-e-pendentes/SKILL.md`, `app/docs/LEIS.md`, `app/docs/RELATO.md`, `app/docs/relato/AAAA-MM-DD.md`.

### Decisoes e REDs

1. **RC e colheita.** Ler as marcas nos dias pertinentes, preservando identificacao, idempotencia e `superado`. A colheita contempla tambem os RCs antigos que aceita.

   **RED:** RC de ontem colhido antes da meia-noite, marca exclusivamente no arquivo de ontem. Hoje o juiz acusaria novamente o RC e a colheita perderia a marca. [bin/rc_sem_colher.py:487-601,891-907] [bin/colher_rc.py:94-133]

2. **B3 e DESPACHO.** Preservar o julgamento do topo, a fotografia, a ordem temporal e a prova historica ainda elegivel.

   **RED:** despacho valido somente no dia arquivado e resposta B3 ainda elegivel deslocada. Hoje ambos desaparecem das respectivas leituras. Resposta consumida ou anterior a reprovacao continua sem liberar. [bin/disjuntor.py:1229-1356,4152-4185]

3. **Prova, registro e data.** Estender os checadores existentes aos dias arquivados. Preservar os pares ato/PROVA, a prova dos pedidos e a data original dos registros.

   **RED:** ato sem PROVA, pedido valido da Fatia 2 e titulo futuro, cada um exclusivamente no arquivo diario. Hoje ficam fora das entradas fiscalizadas. [bin/relato_prova_no_commit.sh:8-12] [bin/hook_stop_fila1.py:1830-1862] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261] [bin/tests/test_hora_da_secao_nao_e_futura.sh:33-115]

4. **Inventario.** Adaptar a resolucao das referencias da GRADE aos caminhos diarios. Atualizar as referencias efetivamente deslocadas preservando identidade e prova.

   **RED:** referencia valida a uma linha com ID e evidencia, deslocada para outro arquivo. Hoje o resolvedor consulta somente BACKLOG e RELATO vivo. [bin/gerar_inventario.py:376-430]

5. **Publicacao.** Incluir os dias na publicacao pelo raspador existente e preservar o acesso ao historico pelo espelho. Conferir a cobertura do gist.

   **RED:** arquivo diario omitido e arquivo diario com dado que exige raspagem. Hoje ambos ficam fora da lista explicita do publicador. [bin/relato.sh:226-262] [bin/raspar_publico.py:23-40] [bin/deploy_agendado.sh:46] [nao verificado]

6. **Virada documental.** Manter as ancoras, o topo vigente e o diario corrente. Mover registros respondidos e dias anteriores com data comprovada. Listar uma vez as pendencias antigas ainda vigentes, preservando as travas. Fechar o lote pelo marco.

   **RED de aceite:** comparar o multiconjunto de linhas originais antes/depois, incluindo repetidas e brancas. Hoje o vivo excede 6,5 MB na medida de producao. [x_1_aval.txt:1] [x_3_medida.txt:3]

### `leitores:`

- RC e colheita — `bin/rc_sem_colher.py:891-907`, `bin/colher_rc.py:94-133`.
- B3, DESPACHO e topo — `bin/disjuntor.py:1229-1356,4152-4185`, `bin/hook_stop_fila1.py:518-590`.
- Provas — `bin/hook_stop_fila1.py:1830-1862`, `bin/relato_prova_no_commit.sh:8-12`, `bin/relato.sh:69-76`.
- Registros e datas — `bin/tests/test_relato_guarda_pedido_de_patch.sh:261-329`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-115`.
- Inventario — `bin/gerar_inventario.py:376-430`.
- Publicacao — `bin/relato.sh:226-262`, `bin/raspar_publico.py:23-40`.

### `escritores:`

- Sessao — `.claude/skills/relato-e-pendentes/SKILL.md:15-18`.
- Vigia e delegados — `app/core/esteira_vigia.py:819-936`, `app/core/integrador_lote.py:649,743,757,768`.
- Disjuntor — `bin/disjuntor.py:309-357,2217-2322`.
- Colheita — `bin/colher_rc.py:142-168`.
- Disco — `bin/disco_estado.py:413-446`.
- Cortes e deploy agendado — `bin/gerar_cortes.py:114-152`, `bin/deploy_agendado.sh:31-46`.
- Publicador — `bin/relato.sh:243-262`.

As travas divergentes exigem que a movimentacao manual ocorra com escritores quiescentes e fotografia conferida imediatamente antes da aplicacao. [app/core/esteira_vigia.py:843-866] [bin/colher_rc.py:146-168]

### Petrea

O censo de 12/12 esta superado quanto a quem constroi.

- **Petrea permitida ao Codex**, com Opus final e APROVA-DIFF — `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, a skill em `.claude/`, `test_rc_sem_colher.sh`, `test_relato_prova_no_stop.sh`, `test_disjuntor.sh` e `test_b3_solta_sozinho.sh`. [bin/codex_pergunta.sh:323-358,406-416] [bin/tests/test_rc_sem_colher.sh:82] [bin/tests/test_relato_prova_no_stop.sh:12]
- **Residuo exclusivo do Opus construtor** — `bin/raspar_publico.py` e `bin/tests/test_relato_publica_claude_md.sh`, caso precisem ser alterados. [bin/codex_pergunta.sh:351-358] [bin/tests/test_relato_publica_claude_md.sh:3-15]

A classificacao final dos selos considera seu texto na base e no diff. [bin/codex_pergunta.sh:406-416]

### PROIBIDO

Apagar historico, inventar data, afrouxar juiz ou selo, mexer em PROMPTS/BACKLOG, criar cron, hook, instrumento ou lei nova. [x_1_aval.txt:1] [CLAUDE.md:197-208]

### PRONTO

- Leitores compativeis pousados antes da movimentacao.
- Conservacao integral das linhas e das evidencias, com reversao pelo lote identificado.
- RELATO abaixo de 200 KB.
- Medida comparavel de commits exclusivamente de docs por dia antes e depois. [nao verificado]
- Juiz de RC observado por 24 h com zero falso positivo.

[x_1_aval.txt:1]

**Veredito:** recomenda-se a adaptacao dos leitores **(b)**. A dieta manual pode antecipar parte do beneficio, desde que preserve os registros exigidos. O aceite integral permanece [nao verificado]. [bin/gerar_inventario.py:376-401] [app/docs/BACKLOG.md:1957]

## 27/12 01:48 · sessao 4ef61af6ba01 · - · - · origem=Ronald (tmux)

- **Mudança confirmada desde 12/12:** `fabricante.sh` foi retirado na LIMPEZA-1, cujo pouso está registrado. As duas chamadas antigas deixam o censo. [app/docs/RELATO.md:8672,8678,10388,10432] [nao verificado]
- **Leitor novo:** `gerar_inventario.py` abre o RELATO inteiro, resolve referências por número de linha e confirma o ID da obra. A rotação desloca inclusive linhas retidas e pode perder evidências de estado e rito. Não existe janela de dias que preserve esse contrato. É chamado pelo timer com `--grade-publicada`, uma leitura por execução que chega à derivação. [bin/gerar_inventario.py:376–430,442–466,698–716] [bin/relato.sh:175–176] Exemplo de referência na Grade: [app/docs/GRADE-MESTRA.json:743]. Perda efetiva adicional à obsolescência já existente das referências [nao verificado]. [nao verificado]
- **Escritores restantes:** cortes, deploy agendado, disco e esteira conservam os contratos do censo, inclusive travas divergentes. Cada operação lê o arquivo integral. Cortes e deploy regravam fora da trava comum. Disco faz uma leitura/rodada do timer. Esteira e integrador fazem leituras por evento, com timers de cinco minutos. [bin/gerar_cortes.py:114–152] [bin/deploy_agendado.sh:31–46,68–77] [bin/disco_estado.py:413–446,461–474] [app/core/esteira_vigia.py:108–113,839–936,1576–1646] [app/core/integrador_lote.py:649,743,757,768] [bin/hasner-esteira.timer:7] [bin/hasner-integrador.timer:6] [nao verificado]
- **Mudança da pétrea:** `FECHADA` tem doze itens e selos de `bin/tests/` que nomeiam qualquer deles na base ou na worktree. Somente `deploy.sh`, `raspar_publico.py` e selos que num dos textos nomeiam exclusivamente residuais seguem fechados ao Codex. O restante da pétrea, incluindo CLAUDE.md e .claude/ da raiz, aceita Codex construtor, com mão única e APROVA-DIFF final. [bin/codex_pergunta.sh:323–358,406–416,963] [nao verificado]
- **Selos pétreos pertinentes:** RC, Stop/prova, B3 e parei. [bin/tests/test_rc_sem_colher.sh:3,82,96] [bin/tests/test_relato_prova_no_stop.sh:12] [bin/tests/test_disjuntor_b3cx.sh:2] [bin/tests/test_b3_solta_sozinho.sh:13,25] [bin/tests/test_parei_estaciona_so_a_obra.sh:6,175]. `test_relato_publica_claude_md.sh` nomeia exclusivamente raspador e fica com Opus. [bin/tests/test_relato_publica_claude_md.sh:3,9,15]

## 27/12 01:48 · sessao 6163682d2230 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutante e suíte | onde: app/chamados/tests/test_resolver_lista_autoridades.py:382

- **Q-1:** busca antecipada dos IDs das disputas, com filtro pelas duas colunas da tabela de perguntas. Preservados `q_vivas`, ordenação, `select_related` e `prefetch_related`. O leitor de competências também usa os IDs das disputas. `app/chamados/juizes.py:2680`, `app/chamados/juizes.py:2724`.
- **Q-2:** vínculos válidos desde 10/10/2026, incluindo as pessoas criadas nos testes de custo. O cenário noturno reutiliza o vínculo existente. `app/chamados/tests/test_resolver_lista_autoridades.py:28`.

### Conferência das 14 montagens por leitura

A porta continua sendo `ChamadoColaborador.criar`. Os vínculos atendem ao predicado de `motivo_do_veto`, com horários distintos de início e fim. `app/chamados/models.py:1157`, `app/ponto/services/furos_vetados.py:30`, `app/escala/regua_defesa.py:16`.

| Teste | Por que a montagem atende à porta | [nao verificado]
|---|---|
| `test_1_1` | Vínculo diurno e célula com DNA correspondente. Batida X posterior à abertura. `app/chamados/tests/test_resolver_lista_autoridades.py:95` |
| `test_1_2` | Régua noturna instalada antes da abertura, reutilizando o vínculo. Batidas e retratação preservadas. `app/chamados/tests/test_resolver_lista_autoridades.py:104` |
| `test_1_3` | Vínculo vigente nos três dias e destinos compatíveis com as datas das perguntas. `app/chamados/tests/test_resolver_lista_autoridades.py:142` |
| `test_1_8` | Vínculo cobrindo novembro e dezembro. `app/chamados/tests/test_resolver_lista_autoridades.py:215` |
| `test_1_9` | Vínculos vigentes, carimbo de identidade e ausência preservados. `app/chamados/tests/test_resolver_lista_autoridades.py:226` |
| `test_1_10` | Régua válida, duas perguntas distintas e resposta permitida pelas opções. `app/chamados/tests/test_resolver_lista_autoridades.py:246` |
| `test_1_11` | Régua válida antes da emissão e dos registros de aparelho. `app/chamados/tests/test_resolver_lista_autoridades.py:260` |
| `test_blocos_do_mes` | Vínculos cobrindo outubro e dezembro para todas as pessoas. `app/chamados/tests/test_resolver_lista_autoridades.py:279` |
| `test_frase_de_uma_ponta` | Vínculo vigente nos dois dias, com batida posterior à emissão. `app/chamados/tests/test_resolver_lista_autoridades.py:303` |
| `test_avulso_so_para_frase` | Ambas as pessoas possuem escala e respostas válidas. `app/chamados/tests/test_resolver_lista_autoridades.py:316` |
| `test_historico_com_corte` | Vínculos vigentes em 23/12, mantendo os instantes das batidas e do corte. `app/chamados/tests/test_resolver_lista_autoridades.py:333` |
| `test_recorte_vivas` | Régua válida para a pergunta datada e emissão pela porta antes de simular a legada. `app/chamados/tests/test_resolver_lista_autoridades.py:357` |
| `test_custo_da_pagina` | Cada uma das 50 pessoas recebe vínculo cobrindo os dois meses. `app/chamados/tests/test_resolver_lista_autoridades.py:420` |
| `test_custo_motivos_mistos` | Vínculos com postos das respectivas empresas e vigência nos dias utilizados. `app/chamados/tests/test_resolver_lista_autoridades.py:467` |

Confirmação em execução dos 14 testes [nao verificado]. [nao verificado]

### Conta de consultas

- A busca de candidatas passa de duas para três consultas quando há perguntas, incluindo o prefetch. `app/chamados/tests/test_resolver_lista_autoridades.py:408`.
- Com 1 ou 50 pessoas em um mês, `F + 1 + B`. Em dois meses, até `F + 1 + 2B`. `F` representa as consultas fixas anteriores e `B`, as consultas por bloco. `app/chamados/tests/test_resolver_lista_autoridades.py:456`.
- Mantidos os limites do teste de motivos mistos, com cobrança de exatamente uma busca de disputas por página. `app/chamados/tests/test_resolver_lista_autoridades.py:499`.

### RED e mutante

O RED compara a consulta antiga com a nova em conteúdo e ordem, incluindo os quatro tipos de relacionamento e o chamado sem disputa. Na BASE, a condição SQL contém `disputa.chamado_id`. `app/chamados/tests/test_resolver_lista_autoridades.py:382`.

**Mutante Q-1:** substituir `Q(disputa_id__in=disputas)` por `Q(disputa__chamado_id__in=ids)`. As asserções da condição SQL devem derrubá-lo. `app/chamados/tests/test_resolver_lista_autoridades.py:405`, `app/chamados/tests/test_resolver_lista_autoridades.py:417`.

AST dos dois arquivos e `git diff --check` concluídos sem erros. Suíte, RED executado, mutante e desempenho em produção [nao verificado]. [nao verificado]

## 27/12 01:47 · sessao 8ce6346a5c35 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes, suite inteira e opus final | onde: app/escala/models.py:55,1052

### Decisões

- **V-1** — Corrigido o desconto da pausa na soma nominal dos dias próprios. Testes em `app/escala/tests/test_carga_do_tipo.py:36,211`. Cura em `app/escala/models.py:1052`.
- **V-2** — Folgas insuficientes exigem motivo mesmo com horas indeterminadas. Testes de julgamento, criação, edição, filtro e contador em `app/escala/tests/test_carga_do_tipo.py:90,218,237` e `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939`.
- **V-3** — Fonte documental incluída no inventário. `bin/sombra_regras_pessoais.py:100`. Teste em `app/core/tests/test_carga_semanal.py:470`.
- **V-4** — Retirado `TypeError` da captura de exceções. Teste em `app/escala/tests/test_carga_do_tipo.py:141`. Cura em `app/escala/models.py:1056`.
- **V-5** — Acrescentada cobertura noturna de 40h00 por duração e 35h00 por janela, ambas com duas folgas. `app/escala/tests/test_carga_do_tipo.py:62`.

### REDs e mutantes

| Regra | Mordida esperada na BASE |
|---|---|
| V-1 | O sábado de 4h perde 60 min, e o de 5h perde 60 min em vez de 15. O caso do laudo soma 42h e salva sem motivo. `app/escala/tests/test_carga_do_tipo.py:36,211` |
| V-2 | Criação e edição passam sem motivo. Na lista normal, o contador de afetados fica zerado. No filtro, o tipo desaparece. `app/escala/tests/test_carga_do_tipo.py:218,237`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939` |
| V-3 | A fonte sintética permanece legível e falha na expressão de texto mascarado. `app/core/tests/test_carga_semanal.py:477` |
| V-4 | O `TypeError` interno plantado é capturado e convertido em horário inválido. `app/escala/tests/test_carga_do_tipo.py:141` |

Defeitos a plantar:

- **V-1** — Trocar `intervalo = min(intervalo, piso_intervalo_art71(bruto))` por `intervalo = intervalo`. `app/escala/models.py:1055`.
- **V-2** — Trocar `JulgamentoCarga(True, True, texto, medivel=False)` por `JulgamentoCarga(False, False, texto, medivel=False)`. `app/escala/models.py:64`.
- **V-3** — Trocar `('fonte', 'motivo')` por `('motivo',)`. `bin/sombra_regras_pessoais.py:100`.
- **V-4** — Trocar `except (ValueError, AttributeError, IndexError, OverflowError)` por `except (ValueError, TypeError, AttributeError, IndexError, OverflowError)`. `app/escala/models.py:1056`.

V-5 é cobertura prevista para passar na BASE. Resultado efetivo dos REDs, mutantes e testes [nao verificado]. [nao verificado]

### V-4 — Exceções

| Exceção | Valor de cadastro que a produz |
|---|---|
| `ValueError` | HPD com `hi='hora:00'`. `app/escala/models.py:270` |
| `AttributeError` | HPD `{'0': 'ilegível'}`. `app/escala/models.py:392` |
| `IndexError` | HPD com `hi='07'`. `app/escala/models.py:277` |
| `OverflowError` | HPD com `hi='2147483648:00'`. `app/escala/models.py:277` |

`TypeError` foi retirado porque os horários HPD passam por conversão textual, a duração é um campo inteiro e o escritor a converte antes da soma. `app/escala/models.py:166,270`, `app/escala/services/cadastro_tipo.py:249`. Os valores ilegíveis estão cobertos em `app/escala/tests/test_carga_do_tipo.py:115,127`.

### V-3 — Execução do RED

O selo de host menciona exclusivamente `bin/deploy.sh` entre os itens da LISTA FECHADA, o que proíbe sua alteração nesta volta. `bin/tests/test_inventario_pessoal_no_commit.sh:7`, `bin/codex_pergunta.sh:352-357`.

O teste alternativo lê o inventário real. O Code precisa disponibilizar o `bin/` da cópia em `/sombra_bin` quando executar o teste em container. Sem o arquivo, o caso é marcado como skip. `app/core/tests/test_carga_semanal.py:470-475`.

### V-2 — Leitores e trilha

- **Lista e contador** — Exibem a insuficiência de folgas, a impossibilidade de medir horas e o número de ativos afetados no posto. `app/escala/views.py:178-192,276`.
- **Prévia do wizard** — Exibe as duas informações e a exigência de motivo. `app/escala/views_wizard.py:252`, `app/templates/escala/_wizard_preview.html:5-7`.
- **Vínculo** — Exibe o aviso de escala fora da regra e permite prosseguir. `app/colaboradores/services/vinculo.py:93,183,420`.
- **Trilha** — Grava `minutos=None`, uma folga conhecida, duas exigidas, teto aplicável, autor, data, motivo e texto do julgamento. `app/escala/services/cadastro_tipo.py:390-404`.

**Entrega:** cinco arquivos autorizados alterados. Conferência estática realizada. Certificação do comportamento, REDs, mutantes e suite inteira permanece com o Code e o opus verificador [nao verificado]. [nao verificado]

## 27/12 01:47 · sessao 8f5ddc1cbba2 · - · - · origem=Ronald (tmux)

- **Saiu do censo:** `alarme_sessao_ociosa.py`, cron a cada 20 minutos e selos, pela LIMPEZA-2. Também saiu `fabricante.sh`, pela LIMPEZA-1. [app/docs/LAPIDES.md:1008–1018]
- **Novo leitor:** `gerar_inventario.py` abre o RELATO inteiro e resolve referências numéricas da GRADE por posição e ID. A janela de dias é indeterminada, pois mover linhas desloca índices. É chamado pelo publicador com `--grade-publicada`, portanto pode ler a cada execução de cinco minutos. [bin/gerar_inventario.py:134–138,376–401,460–487,703–718] [bin/relato.sh:175–176] [nao verificado]
- **RC:** mantém leitura integral e janela de 24 horas do mtime. Hoje e ontem bastam para marcas realmente atribuídas a RCs vivos. A identidade atual não distingue datas. O `colher_rc` aceita RC regular sem expiração e precisa de marcas antigas para preservar idempotência. [bin/rc_sem_colher.py:155,190–215,238–260,487–529,576–601,891–907] [bin/colher_rc.py:38–44,94–133]
- **Disjuntor:** mantém a fotografia B3 integral dupla, com até três tentativas, e despacho integral sem TTL. Perguntas abertas e respostas elegíveis do B3 precisam continuar no topo até seu efeito. [bin/disjuntor.py:1229–1299,1302–1356,1375–1406,4152–4185]
- **Custo:** por leitura integral, 6.547.675 bytes (x_3). O juiz de RC pode fazer até 60 leituras em cinco minutos, aproximadamente 392,86 MB em bytes lógicos. O B3 lê 13,10 MB por tentativa completa. Frequência efetiva de Stop, B3 e colheita [nao verificado]. [bin/rc_sem_colher.py:2–9] [bin/disjuntor.py:4025–4038,1302–1356]
- **Topo/handoff:** continuam com faixa, janela e bloco delimitado pela primeira `## ` ou segundo `# RELATO`. [bin/hook_stop_fila1.py:518–590,1732–1777] [bin/handoff_sessao.sh:94–135]

## 27/12 01:47 · sessao 308974ed04cb · - · - · origem=Ronald (tmux)

- **Prova de ato:** permanece restrita ao RELATO vivo nas três portas. Stop verifica antes de liberar o turno, commit verifica o índice e publicador verifica também `RELATORIOS-PLANO.md`. Não existe prazo de expiração que permita arquivar atos sem perder fiscalização. Preservar cada afirmação e sua `PROVA:` na linha ou nas seis seguintes. [bin/hook_stop_fila1.py:1830–1862] [bin/relato_prova_no_commit.sh:8–12] [bin/relato.sh:69–76] [bin/relato_afirma_com_prova.py:30–50] [nao verificado]
- **Publicação:** continua exclusivamente pelo vivo. O timer existente produz até um commit público a cada cinco minutos, após `cd "$DEST"`. O selo de privacidade cobre os arquivos rastreados no público, mas não acusa dias omitidos. [bin/relato.sh:23] [bin/relato.sh:226–262] [bin/hasner-relato.timer:4–8] [bin/tests/test_publicacao_sem_nome.sh:63–80] [nao verificado]
- **Registros:** Fatia2 continua exigindo os quatro tokens no vivo, sem prazo de expiração. Preservar o pedido aberto integralmente até pousar. A guarda AST ainda verifica o vivo e declara essa obrigação expressamente. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60–61] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246–261] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261–329]
- **Data:** mudou desde o censo. Agora reconhece três formatos de título, rascunho sem commit, interpretação de minuto com `x`, falha de blame e autoria limitada ao relógio atual. Julga desde 24/10/2026. A rotação perde títulos e pode fazer o blame atribuir autoria nova às linhas movidas. Nenhuma janela móvel garante cobertura integral. [bin/tests/test_hora_da_secao_nao_e_futura.sh:7–12] [bin/tests/test_hora_da_secao_nao_e_futura.sh:33–115] [nao verificado]
- **SELO-SO:** já opera. Na volta intermediária, o diff ou ignorados em `bin/`, `.claude/`, `app/docs/` ou `CLAUDE.md` acionam bateria de host. Pré-Opus e pouso fazem a inteira. Esta obra acionaria a bateria por tocar `app/docs/`. [bin/suite_impacto.py:200–217] [bin/suite_impacto.py:289–306] [bin/volta_intermediaria.sh:70–84] [CLAUDE.md:150–155] [nao verificado]
- **Custo:** normal, a prova e o raspador leem integralmente o vivo a cada ciclo. Só essas duas leituras custam 13.095.350 bytes por cinco minutos, ou 2.619.070 bytes/minuto, tomando a medida de x_3. Stop, commit e selos acrescentam leituras conforme execução, frequência real [nao verificado]. [x_3_medida.txt:3] [bin/relato.sh:69–76] [bin/relato.sh:226–231] [bin/raspar_publico.py:23–40] [nao verificado]

## 27/12 01:41 · sessao 529d9b1ddedd · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs e mutantes, seguido do opus verificador | onde: app/ponto/services/ausencia.py:79

Construção concluída com 76 linhas de produto adicionadas. Verificação sintática por AST e `git diff --check` concluídas. Suíte, REDs e mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação e teste | [nao verificado]
|---|---|
| D-1 | A exceção transporta a ausência escolhida pelo juiz. R3. `app/ponto/services/ausencia.py:72,635,674,729,854` |
| D-2 | Um formatador apresenta número, tipo vigente, período, situação, documento e ação disponível. R1, R2 e R8. `app/ponto/services/ausencia.py:79` |
| D-3 | A apresentação considera as permissões do leitor. R4, R6 e R7. `app/ponto/services/ausencia.py:84` |
| D-4 | Os três lotes identificam as recusas individualmente, até cinco detalhes, com os contadores originais. R5. `app/ponto/views.py:2387,2430,2459,2495` |
| D-5 | A duplicidade pela constraint informa tipo e data, sem número inventado. R9. `app/ponto/services/ausencia.py:86,783` |
| D-6 | As recusas sem ausência vetante ou duplicidade identificada conservam seu motivo. `app/ponto/services/ausencia.py:82`, `app/ponto/precedencia.py:601,628` |
| D-7 | Alterações de texto nas portas existentes. `app/ponto/views.py:2615,3058`, `app/core/views_ia.py:1021` |

## Mensagens e leitores

Exemplo ilustrativo da frase emitida pelo formatador, com os fatos do teste R1 e número demonstrativo 5209. `app/ponto/services/ausencia.py:79`, `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46`

> Já existe a ausência nº 5209 desta pessoa: Atestado clínico, de 10/08/2026 a 14/08/2026, situação Aguardando decisão do DP, com documento. Dois lançamentos não ficam no mesmo dia. Abra a nº 5209 na tela de Ausências: corrija as datas dela, ou rejeite a que estiver repetida.

| Porta | Texto emitido |
|---|---|
| Criar e reabrir | Frase acima. `app/ponto/views.py:2615` |
| Editar | `Nao salvou:` seguido da frase. `app/ponto/views.py:3058` |
| Resolver dia | `Nao foi possivel resolver -- DD/MM: ausencia:` seguido da frase. `app/ponto/views.py:3658`, `app/ponto/services/veredito_celula.py:631` |
| Copiloto, prévia | `Nao da para lancar assim:` seguido da frase. `app/core/views_ia.py:960` |
| Copiloto, confirmação | `Nao lancou:` seguido da frase. `app/core/views_ia.py:1023` |
| Constraint | `Já existe uma ausência desta pessoa do tipo Atestado em 10/08/2026. Confira na tela de Ausências.` `app/ponto/services/ausencia.py:86` |
| API do colaborador | `Ja existe <tipo> em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` HTTP 409. `app/api/views.py:1818` |

A criação, edição e decisão exigem `editar_ausencias`. O Resolver exige `regularizar_batida`. Essas permissões atendem também à supervisão. A lista exige `ver_ausencias`; sem acesso a ela, a orientação é pedir ao DP para corrigir. `app/ponto/views.py:2076,2080,2515,3591`, `app/colaboradores/mixins.py:322,355`

O colaborador utiliza a API e o PWA, ambos com o texto original da exceção. `app/api/views.py:1818`, `app/ponto/views.py:2731`

A precedência transporta a linha vetante pela exceção até a porta de ausência. Os consumidores diretos de precedência fora dos arquivos autorizados conservam `str(e)`. `app/ponto/precedencia.py:553`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/declarar_dia.py:130`

A escolha entre **rejeitar** e **cancelar** segue as ações existentes no painel para ausência aberta e aprovada, respectivamente. `app/templates/ponto/partials/painel_ausencia.html:320,344`, `app/templates/ponto/ausencias.html:124`

## RED-CERTO

Os motivos de falha abaixo foram estabelecidos por leitura da BASE. A execução permanece [nao verificado].

| RED | Motivo da falha na BASE | Mutante a plantar |
|---|---|---|
| R1 | Faltam número, situação, documento e rótulo vigente. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46` | `msg=mensagem_recusa_admin(e, request.user)` → `msg=str(e)` |
| R2 | Editar apresenta apenas dia e mês. `app/ponto/tests/test_aus_salvar_erro.py:59` | `mensagem_recusa_admin(e, request.user)` → `str(e)` na edição |
| R3 | A linha vetante perde sua identidade no texto. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:57` | `ausencia=_veta` → `ausencia=conflito`, escolhendo a falta absolvida |
| R3, precedência | A exceção não transporta a linha. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:63` | `ausencia=_e.ausencia` → `ausencia=None` |
| Reabertura | A recusa perde os fatos da ausência viva. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:71` | Retirar `ausencia=_veta_r` |
| R4 | Resolver herda a mensagem incompleta. `app/ponto/tests/test_veredito_view.py:61` | `mensagem_recusa_admin(e, autor)` → `str(e)` |
| R5 | O lote atribui a recusa de anexo com desconto a todos os bloqueados. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:77` | Trocar `{motivo}` pelo texto genérico anterior, ou remover o limite de cinco |
| Outros lotes | Exibem somente a primeira recusa. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:98` | `_resumo_recusas_lote(recusadas)` → `recusadas[0]` |
| R6 | A prévia informa apenas tipo e data inicial, e a confirmação herda a exceção antiga. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:111` | Restaurar a frase antiga na prévia ou `msg=str(e)` na confirmação |
| R6, permissão | Faltam fatos e orientação adequada ao usuário sem acesso à lista. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:121` | `if not edita:` → `if False:` |
| R7 | A API já responde corretamente na BASE. A afirmação sobre a voz administrativa do mesmo veto produz o RED. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:132` | Alterar `Procure o DP para corrigir.` no texto original da exceção |
| R8 | A BASE omite o período aberto e o documento referenciado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:143` | Retirar a condição de período aberto ou reduzir `doc` a `a.documento` |
| R9 | A constraint orienta genericamente a procurar o DP. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:154` | Retirar `duplicidade=(tipo, data)` |

O teste existente de edição conserva a falta sobreposta e a verificação do campo culpado, exigindo o novo formato de identificação. `app/ponto/tests/test_aus_salvar_erro.py:45,83`

LEI-AKITA: origem=app/ponto/services/ausencia.py:79, testemunha=app/ponto/turnos.py:2946 e app/ponto/precedencia.py:136, RED=app/ponto/tests/test_recusa_diz_o_que_fazer.py:46, quem-mais-le=admin, supervisão, calendário, copiloto, API, PWA e consumidores internos, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

## 27/12 01:40 · sessao b73f4a43ee72 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar R15 e confirmar erro de console no cancelamento HTMX | onde: app/templates/folha/gestao.html:7

O HTMX registra `htmx:sendAbort` como erro de console ao cancelar o primeiro pedido. A asserção de console limpo foi mantida. Confirmação no navegador [nao verificado]. (`app/core/tests/vendor/htmx-1.9.10.min.js:1`)

### R15 — asserções e mutantes a plantar

| Item | Asserção | Defeito proposto, antes → depois |
|---|---|---|
| a | `app/folha/tests/test_smoke_gestao_folha.py:311` | `app/folha/views_gestao.py:69` — `get('aberto', '')` → `get('aberto', 'hora_extra')` |
| b | `app/folha/tests/test_smoke_gestao_folha.py:320` | `app/folha/views_gestao.py:169` — `lista['canonica']` → `rec['url'] + recorte` |
| c | `app/folha/tests/test_smoke_gestao_folha.py:321` | `app/folha/views_gestao.py:108` — `pagina=numero` → `pagina=1` |
| d | `app/folha/tests/test_smoke_gestao_folha.py:421` | `app/templates/folha/_gestao_lista.html:40` — `if l.aberta` → `if l.aberta or pessoa_aberta` |
| e | `app/folha/tests/test_smoke_gestao_folha.py:464` | `app/folha/views_retrato.py:237` — `no_periodo(_universo, ...)` → `no_periodo(_universo)` |
| f | `app/folha/tests/test_smoke_gestao_folha.py:484` | `app/folha/views_gestao.py:163` — devolver os quadros → devolver `[]` quando `HX-History-Restore-Request` for `true` |
| g | `app/folha/tests/test_smoke_gestao_folha.py:499` | `app/templates/folha/gestao.html:7` — `hx-sync="this:replace"` → `hx-sync="this:drop"` |
| h | `app/folha/tests/test_smoke_gestao_folha.py:298` | `app/templates/folha/_gestao_barra.html:1` — acrescentar `style="min-width:2200px"` à barra |
| i | `app/folha/tests/test_smoke_gestao_folha.py:629` | `app/templates/folha/gestao.html:32` — acrescentar `console.error('mutante R15')` ao script |

Execução dos nove mutantes [nao verificado].

### Teste antigo [nao verificado]

- Preservados o clique na pílula e a conferência do endereço. (`app/folha/tests/test_smoke_gestao_folha.py:559`)
- Fixture adaptada ao pedido HTMX, com os cabeçalhos reais da resposta e rejeição de rotas desconhecidas. (`app/folha/tests/test_smoke_gestao_folha.py:30`)
- Preservadas integralmente as expectativas de pessoas, números, geometria, gavetas, TXT, abas, paginação do Histórico e troca de empresa. (`app/folha/tests/test_smoke_gestao_folha.py:578`)

### Entrega

Somente [test_smoke_gestao_folha.py](folha/tests/test_smoke_gestao_folha.py) alterado. O R15 prevê uma abertura por combinação de casca e largura, com conferência de `response.templates`. (`app/folha/tests/test_smoke_gestao_folha.py:622`, `app/folha/tests/test_smoke_gestao_folha.py:638`)

A adaptação ao `file://` conserva a pilha nativa do histórico e transporta o endereço canônico pelo fragmento da URL. (`app/folha/tests/test_smoke_gestao_folha.py:66`)

Conferência estática Python e `git diff --check` concluídas. Navegador, suíte e RED-CERTO [nao verificado], devidos à sessão. [nao verificado]

## 27/12 01:39 · sessao 732473785069 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit 8b0f7d932306cd4f75c1407b63c41b3888a27139 | proximo: primeira volta dos quatro bloqueios, suite inteira, bateria e prova 12/01 na sombra | onde: app/escala/models.py:61,1043; app/escala/services/cadastro_tipo.py:378; bin/sombra_regras_pessoais.py:100

Primeira leitura dos dois lotes. A cópia disponibilizada contém o código, mas veio sem metadados Git. A identidade do commit e a comparação integral com a base permanecem [nao verificado]. [nao verificado]

## 1. Vigências e migration

**Conforme por leitura.** As três vigências são semeadas pela migration, com limites inclusivos. A régua consulta o cadastro pela data solicitada. `app/core/migrations/0018_carga_semanal.py:13-27` · `app/core/regua_cct.py:303-341`.

| Data | Regra geral | Posto com vigência particular |
|---|---|---|
| 15/12/2026 | 44h, 1 folga | Carga particular, 1 folga |
| 16/12/2026 | 42h, 2 folgas | Carga particular, 2 folgas |
| 15/12/2027 | 42h, 2 folgas | Carga particular, 2 folgas |
| 16/12/2027 | 40h, 2 folgas | Carga particular, 2 folgas |

Fonte da tabela: `app/core/migrations/0018_carga_semanal.py:13-17` · `app/core/regua_cct.py:320-336`.

A regra geral é comum às empresas do mesmo tenant. A resolução particular utiliza o posto do vínculo do dia, independentemente do regime convencional da empresa. `app/core/regua_cct.py:378-432`.

- A primeira aplicação cria a tabela e semeia as fases. Uma nova execução da semeadura encontra as sementes existentes. A reversão dos dados identifica as sementes pela autoria, fonte, motivo e início. `app/core/migrations/0018_carga_semanal.py:20-43`.
- Existem testes para semeadura repetida, preservação de linha particular na reversão dos dados e reversão do esquema. `app/core/tests/test_carga_semanal.py:397-411,468-485`.
- A aplicação efetiva nas três empresas e o comportamento diante de uma vigência geral previamente cadastrada com outra fonte estão [nao verificado].

## 2. Soma e trava

Os três casos de origem estão corretos pelo algoritmo.

| Cadastro | Resultado | Decisão na vigência de 42h |
|---|---|---|
| 6x1 de 7h20 | 44h, 1 folga | Exige motivo |
| 5x2 de 8h24 | 42h, 2 folgas | Salva |
| 5x2 de 8h48 | 44h, 2 folgas | Exige motivo |

`app/escala/models.py:1003-1061,1080-1108` · `app/escala/tests/test_carga_do_tipo.py:136-150`.

A soma reutiliza os marcos, as pausas e a geometria do turno. A jornada que cruza meia-noite é calculada em minutos com a volta de 24 horas. `app/escala/models.py:342-407,764-770,1034-1051`.

Os ciclos de plantão consideram todas as fases possíveis em 31 dias. O 12x36 de 11h resulta em 176h e cabe nos tetos de 42h e 40h. O de 12h resulta em 192h e excede em 6h o teto mensal da fase de 42h. O 24x48 admite onze plantões. `app/escala/models.py:64-70,1052-1055` · `app/escala/tests/test_carga_do_tipo.py:87-113`.

### Bloqueio 1 — Dia declarado sem pausa perde uma hora na soma

A tela permite declarar um dia com horário próprio e marcar **sem pausa**. O formulário serializa apenas entrada e saída desse dia. `app/templates/escala/wizard_tipo_escala.html:302,328,444-466`.

Caso reproduzível pela porta:

- 5x2, quatro dias das 07h às 17h45, com duração global de pausa de 60 minutos.
- Sexta-feira das 07h às 11h, marcada sem pausa.
- Carga declarada de 43h, com duas folgas.

A soma atual aplica também os 60 minutos à sexta-feira, chega a 42h e libera a gravação sem motivo. O erro nasce na seleção de `pausas=None` para todo dia quando o tipo está em modo duração. `app/escala/models.py:1034-1051` · `app/ponto/juiz_batida.py:151-155` · `app/escala/services/cadastro_tipo.py:388-396`.

O cadastro de jornada curta sem desconto de almoço possui precedente explícito no próprio teste do wizard. `app/escala/tests/test_wizard_intervalo.py:1-11`.

### Bloqueio 2 — Uma folga conhecida deixa de ser julgada quando as horas são indeterminadas

O wizard permite criar 6x1 com calendário de folgas, sem dia fixo e com horários diferentes por dia. `app/templates/escala/wizard_tipo_escala.html:121-148,365-378` · `app/escala/services/cadastro_tipo.py:159-167`.

Nesse caso, `carga_nominal()` devolve minutos indeterminados e **uma folga**. O julgamento retorna antecipadamente com `fora=False` e `exige_motivo=False`. A criação passa sem motivo, apesar de a insuficiência de folgas ser conhecida. `app/escala/models.py:61-65,1056-1060` · `app/escala/services/cadastro_tipo.py:388-396`.

O filtro também deixa de sinalizar esse tipo. `app/escala/views.py:180,276`.

**Sobre a trilha:** a trava fica na porta da tela, compara as fotografias normalizadas e grava autor, instante, tipo, valores anteriores e posteriores, números aplicáveis e motivo. A execução é atômica e a trilha é estrita. `app/escala/services/cadastro_tipo.py:373-404` · `app/core/observ.py:94-153` · `app/core/models.py:371`.

**Sobre o ciclo:** está correto conservar `tipo_ciclo` na fotografia. A edição pelo wizard mantém o ciclo existente e a criação envia ou herda o ciclo. `app/escala/views_wizard.py:53-56` · `app/escala/services/cadastro_tipo.py:155-184`.

## 3. Outras portas e processos automáticos

As quatro portas examinadas continuam sem exigência de motivo:

- Copiar tipo. `app/escala/services/cadastro_tipo.py:484-505`.
- Aceitar folga pelo chamado. `app/chamados/services/limbo_folgas.py:84`.
- Django admin. `app/escala/admin.py:27-28` · `app/escala/services/cadastro_tipo.py:469-479`.
- Derivação automática. `app/escala/services/cadastro_tipo.py:513-537`.

O `clean()` conserva a validação de cadastro existente. A nova trava fica condicionada ao autor informado pela view. `app/escala/models.py:408-412` · `app/escala/services/cadastro_tipo.py:386-404`.

O fluxo de vínculo ganhou uma consulta e um aviso. As demais portas examinadas continuam realizando suas escritas anteriores. `app/colaboradores/services/vinculo.py:91-93,183,420`.

## 4. Filtro, contagem e vínculo

**Conforme na estrutura, sujeito aos bloqueios 1 e 2.**

- A lista utiliza `carga_nominal()` e resolve as vigências em lote. `app/escala/views.py:169-192`.
- A lista normal conserva afastados e desligados cujo vínculo cobre o dia. O filtro de carga restringe o universo aos ativos. `app/escala/views.py:195-228`.
- O contador distingue ativos vinculados ao tipo dos ativos efetivamente fora da regra do posto. Há teste com dois ativos, dos quais apenas um está irregular. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:902-939`.
- O aviso ao vincular usa o posto de destino e a data de início. A operação prossegue. `app/colaboradores/services/vinculo.py:91-93,183,326-327,420`.
- A consulta de carga é feita uma vez por lote, e existe teste de orçamento de consultas com crescimento da frota. `app/core/regua_cct.py:303-319` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:785-843`.

A igualdade com uma sonda contemporânea, executada pela mesma soma, permanece [nao verificado].

## 5. Dinheiro

**Nenhuma alteração financeira direta identificada por leitura.**

A fábrica chama `regua_para(..., incluir_carga=False)` e continua injetando os parâmetros convencionais anteriores. Os três campos de carga semanal ficam fora da construção do motor. `app/core/regua_cct.py:480-540`.

O leitor direto da folha continua consumindo exclusivamente `feriado_12x36_em_dobra`. Inclusive o ramo histórico das competências guardadas utiliza essa mesma chave. `app/folha/export.py:363-397,1192-1197`.

Os consumidores indiretos examinados continuam passando pela fábrica convencional. `app/ponto/services/fechamento.py:988,1072` · `app/ponto/services/espelho.py:1172` · `app/ponto/calculador/alimentacao.py:479`.

A referência de 2640 minutos do banco de horas permanece. `app/ponto/motor_calculo_v2.py:3631,3895`.

A consulta de carga utiliza memória local à chamada. A tabela fraca de fontes convencionais continua associada ao motor construído. `app/core/regua_cct.py:303-336,540-558`.

O diff fornecido em `x_3_o_codigo.diff` não inclui o motor. A verificação independente dessa igualdade com a base permanece [nao verificado].

A neutralidade de horas, HE, adicional, DSR, rubricas e TXT nas competências 11, 12 e 01 permanece [nao verificado]. A prova obrigatória de 12 e 01 segue como próximo portão.

## 6. Concorrência

O cadastro de vigências serializa gravações pelo alcance com trava transacional consultiva. As restrições de exclusão do PostgreSQL protegem contra sobreposição, inclusive fora da porta. `app/core/services/carga_semanal.py:35-41,84-98,107` · `app/core/models.py:228-246`.

### Bloqueio 3 — Edição aberta pode sobrescrever alteração de outra pessoa

A trava de linha relê o tipo antes de salvar, mas o formulário envia todos os horários que estavam na tela quando ela foi aberta. `app/escala/services/cadastro_tipo.py:378-385` · `app/escala/views_wizard.py:21-79`.

Caminho concreto:

1. A e B abrem um tipo regular de 42h.
2. A altera a saída, reduzindo a carga para 40h, e salva.
3. B altera apenas o nome e envia o formulário antigo.
4. O serviço reaplica o horário de 42h enviado por B. Como permanece dentro do teto, grava sem conflito e desfaz a alteração de A.

`app/templates/escala/wizard_tipo_escala.html:78-108` · `app/escala/services/cadastro_tipo.py:225-230,378-396`.

A serialização da escrita garante a sequência das operações. Falta detectar que a fotografia apresentada ao segundo usuário ficou desatualizada.

## 7. Telas e permissão

A leitura e a escrita do cadastro exigem autenticação e a ação `gerir_usuarios`. Essa ação está prevista nos setores DP e TI, e o superusuário ativo também passa. `app/core/views_config.py:17,474-487` · `app/colaboradores/mixins.py:322-332,364-381`.

O POST sem permissão é recusado pela view e a própria porta reconfere a autorização. Existe teste específico. `app/core/services/carga_semanal.py:24-32` · `app/core/tests/test_carga_semanal.py:339-352`.

Os textos de vigência, folgas, fonte documental e ausência de efeito financeiro são claros. O campo posto nasce com `Posto.objects.none()` e recebe o queryset na instanciação do formulário. `app/core/views_config.py:455-471` · `app/templates/core/config/carga_semanal_form.html:7-37`.

## 8. Dado pessoal

### Bloqueio 4 — A fonte documental precisa entrar no inventário

O caminho produtivo está completo:

1. O usuário digita livremente a fonte documental. `app/core/views_config.py:466`.
2. O serviço exige somente que o texto esteja preenchido e o grava. `app/core/services/carga_semanal.py:66-78,97`.
3. O campo é armazenado como `TextField`. `app/core/models.py:201`.
4. A fonte aparece na lista de vigências. `app/templates/core/config/carga_semanal.html:28`.
5. O inventário mascara somente `CargaSemanal.motivo`. O padrão nominal deixa `fonte` escapar. `bin/sombra_regras_pessoais.py:100,164-167`.
6. A máscara percorre os campos explicitamente inventariados. `bin/sombra_mascara_pessoal.py:44-65`.

A fonte pode conter nome de signatário, representante do órgão público, responsável pelo contrato, CPF, telefone ou identificação de empregado mencionada em documento. A presença efetiva desses dados está [nao verificado].

O RED precisa incluir texto pessoal sintético na fonte e verificar sua máscara. A presença de `LogAuditoria.valor_antes` e `valor_depois` no inventário protege as respectivas fotografias, mas a coluna original continua descoberta. `bin/sombra_regras_pessoais.py:147-150`.

## 9. Segunda regra e órfãos

A nova soma nominal tem seus leitores concentrados em `TipoEscala.carga_nominal()`. A trava, o preview, o catálogo e o aviso de vínculo utilizam essa autoridade. `app/escala/models.py:1003` · `app/escala/services/cadastro_tipo.py:388` · `app/escala/views_wizard.py:252` · `app/escala/views.py:172` · `app/colaboradores/services/vinculo.py:93`.

A resolução singular de vigências delega à resolução em lote. `app/core/regua_cct.py:339-341`.

As funções substituídas do preview, `tipo_em_memoria` e `_hora_ou_none`, foram retiradas no diff apresentado. Não identifiquei chamado restante por busca na cópia. A certificação integral de órfãos está [nao verificado].

## 10. Testes [nao verificado]

O código contém casos para as quatro fronteiras, posto, folgas gerais, sobreposição, autoria, rollback, igualdade no teto, horas excedentes, ciclos especiais, edição de nome, mudança de grade, filtro e aviso. `app/core/tests/test_carga_semanal.py:80-179,211-352` · `app/escala/tests/test_carga_do_tipo.py:32-359`.

O placar fornecido registra a morte dos mutantes de ciclo e dias normalizados, assim como os três do último conserto. Registra também o recorte de 1.526 testes aprovado, com 14 falhas esperadas. A execução independente permanece [nao verificado]. [nao verificado]

**O último conserto altera uma decisão:** a inclusão do segundo par na fotografia permite exigir motivo quando esse marco muda em tipo irregular. Ele não altera a soma, que continua lendo `pausas_do_dia()`. O segundo par escalar participa da soma, mas o segundo par dentro do HPD ainda não possui leitor nessa função. `app/escala/services/cadastro_tipo.py:330-362` · `app/escala/models.py:342-369,1928-1938`.

**Fila 1.** A grade HPD do formulário gera apenas `hi`, `hf`, `hii` e `hfi`. O segundo par por dia pode chegar pelo JSON, mas a validação e a soma atuais ignoram seus minutos. A necessidade de incorporar esse segundo par por dia ao produto permanece [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:444-466` · `app/escala/models.py:746-754`.

Os ajustes dos testes antigos apresentados preservam suas expectativas centrais e adaptam os novos campos, dependências ou motivo obrigatório. A certificação de ausência de afrouxamento em todo o diff permanece [nao verificado]. [nao verificado]

Faltam RED específicos pelos quatro caminhos bloqueadores. Também não encontrei caso novo dedicado à soma nominal noturna no conjunto `app/escala/tests/test_carga_do_tipo.py:26-121`.

## 11. Mão única e desfazer

A obra é mão única por incluir migration e mudança na régua convencional. `CLAUDE.md:163-178`.

O revert do código pode retirar os leitores e as telas, deixando a tabela, as linhas inseridas e os eventos de auditoria no banco. A reversão completa da migration remove a tabela, inclusive linhas posteriormente digitadas pelo DP. A distinção decorre das operações `CreateModel` e `RunPython` e está materializada no teste de reversão do esquema. `app/core/migrations/0018_carga_semanal.py:42-99` · `app/core/tests/test_carga_semanal.py:468-485`.

Assim, o recuo preservador das linhas digitadas pelo DP depende de manter a tabela e suas informações. A prova operacional desse recuo em banco migrado permanece [nao verificado].

## 12. Hora ilegível

O tratamento amplo está localizado no cálculo dos marcos, pausas e jornada bruta. Os erros de conversão devolvem carga indeterminada e mensagem em português. `app/escala/models.py:1034-1050`.

Na fotografia, uma hora HPD ilegível permanece com o valor cru. Quando corrigida, a comparação identifica a mudança e, se o resultado estiver fora da regra, exige motivo. O teste verifica a hora inválida anterior e os minutos posteriores gravados. `app/escala/services/cadastro_tipo.py:342-362,392-404` · `app/escala/tests/test_carga_do_tipo.py:190-200`.

Valores crus que passam à trilha incluem strings ilegíveis de marcos reconhecidos e estruturas inválidas preexistentes do HPD. Campos adicionais de um dia válido são descartados da fotografia. `app/escala/services/cadastro_tipo.py:342-362`.

**Fila 2.** A lista de exceções inclui `AttributeError` e `TypeError`, que também poderiam decorrer de defeito interno dos métodos chamados. Um caminho produtivo concreto que demonstre erro de programação ocultado por esse tratamento está [nao verificado].

## Próximo

Primeira volta para os quatro bloqueios acima. Depois dela, permanecem os seguintes portões:

- Suite inteira, bateria e prova de neutralidade financeira nas competências 12 e 01. [nao verificado] [nao verificado]
- Entrega das duas medidas da competência 12, incluindo minutos de HE afetados pela pausa por duração nas competências 11, 12 e 01. [nao verificado]
- Igualdade entre o filtro e a sonda pela função real. [nao verificado]
- Leitura final pelo opus com `APROVA-DIFF`. `CLAUDE.md:177-178` · `.claude/skills/codex-e-agentes/SKILL.md:28-32`.

O teto do aval permanece de duas voltas após esta primeira leitura. `x_1_aval.txt:11`.

## 27/12 01:30 · sessao 776220f2d56e · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e medir consultas | onde: app/chamados/tests/test_resolver_lista_autoridades.py:346

Cura escrita nos três arquivos autorizados. Validação sintática por AST e `git diff --check` concluída. REDs, mutantes, suíte e tempo em produção [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| T-1 | Recorte `q_vivas()` comum à lista, competência e gaveta. `app/chamados/juizes.py:2680` | `test_recorte_vivas_exclui_morta_e_conserva_legada_sem_dia` |
| T-2 | Um carregador mensal compartilhado. Preservada a ordem de julgamento da folha paga. `app/chamados/juizes.py:2779`, `:2805` | `test_blocos_do_mes_recebem_so_as_pessoas_e_dias_das_perguntas` |
| T-3 | Consulta de presença somente quando ambas as pontas são cobradas, reaproveitando o histórico julgado. `app/chamados/services/resolver_caso.py:366`, `:421` | `test_1_2`, `test_frase_de_uma_ponta_nao_pede_historico_de_batidas` |
| T-4 | Cobrança de consultas com 1 e 50 pessoas, em um e dois meses. `app/chamados/tests/test_resolver_lista_autoridades.py:346` | `test_custo_da_pagina_e_so_leitura` |
| T-5 | Cargas locais à consulta e teste de operações SQL somente de leitura. `app/chamados/services/resolver_caso.py:410`, `app/chamados/tests/test_resolver_lista_autoridades.py:388` | `test_custo_da_pagina_e_so_leitura` |

### Conta de consultas

Limites exigidos pelo teste em `app/chamados/tests/test_resolver_lista_autoridades.py:346`.

| Período | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Um mês | F + B | F + B |
| Dois meses | ≤ F + 2B | ≤ F + 2B |

F representa as consultas fixas da página e B as consultas da carga de um bloco. Valores absolutos [nao verificado].

**Exceção tratada:** uma batida posterior a `agora` pode faltar no histórico com corte. A última batida apurável é conferida coletivamente, e somente as pessoas que precisam passam pelo juiz avulso. `app/chamados/services/resolver_caso.py:380`, `app/ponto/turnos.py:3032`.

Perguntas legadas sem dia conservam o julgamento avulso. O limite de consultas para legadas materializadas que exigem testemunhas [nao verificado]. `app/chamados/juizes.py:2702`, `:808`.

### REDs e mutantes

Todos no arquivo `app/chamados/tests/test_resolver_lista_autoridades.py`. Motivos previstos pelo código, execução [nao verificado].

| RED | Linha | Por que falha na BASE | Mutante |
|---|---:|---|---|
| A | 243 | Uma carga reúne os três meses. | Restaurar bloco único ou carregar todas as pessoas em cada mês. |
| B | 267 | A frase de uma ponta provoca leitura avulsa de batidas. | Remover a guarda das duas pontas selecionadas. |
| C | 68 | O enriquecedor relê o histórico avulso. | Ignorar o mapa carregado ou usar a data civil da batida. |
| C, histórico ausente | 280 | O avulso recebe também quem cobra uma única ponta. | Enviar todas as pessoas ao avulso. |
| C, histórico com corte | 297 | O avulso recebe ambas as pessoas. | Suprimir a conferência da batida posterior ao corte. |
| D | 321 | A pergunta morta chega ao C6. | Retirar `q_vivas()` ou suprimir o julgamento da legada sem dia. |
| Custo | 346 | Dois meses produzem uma única carga. | Restaurar bloco único ou carregar por pessoa. |

A meta de aproximadamente 1,5 s permanece pendente de medição. [nao verificado]

_7307 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
