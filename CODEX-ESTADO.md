# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 08:03** · publicado em **27/12/2026 08:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 08:03 · sessao 4bf4e9b7bb22 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:134

## Entrega B1

Construção entregue na cópia, sobre o HEAD conferido `c3c727e95a904ca64059f86c3196efcdc801af0e`. A migration cria duas tabelas e o escritor publica individualmente pela fonte comum. (`app/chamados/migrations/0063_lista_resolver.py:8`, `app/chamados/services/lista_resolver_lavrada.py:134`)

A validação estática confirmou a sintaxe dos 11 arquivos e a correspondência entre modelos, campos, restrições e índices da migration. Execução PostgreSQL, REDs, mutantes e suíte [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | `CasoResolverLavrado` com referências escalares, sem FK física. `app/chamados/models.py:5625-5652` |
| D-2 | Unicidades condicionais e restrições de domínio e nulabilidade. `app/chamados/models.py:5656-5683` |
| D-3 | Seis índices de recorte dos casos, além das unicidades. `app/chamados/models.py:5685-5692` |
| D-4 | `AvisoResolver`, UUID por ocorrência e enumeração dos 41 atos. `app/chamados/models.py:5695-5765` |
| D-5 | Controle singleton com UUID zero, inicialmente incompleto. `app/chamados/services/lista_resolver_lavrada.py:126-131` |
| D-6 | Índices parciais e retenção contratual de sete dias após confirmação. `app/chamados/models.py:5695-5701,5800-5815` |
| D-7 | Montagem comum anterior à redução dos entregues a contadores. `app/chamados/services/resolver.py:121-168` |
| D-8 | Universo integral, empresas visíveis e HE no dia local recebido. `app/chamados/services/lista_resolver_lavrada.py:69-76` |
| D-9 | Referência e instante da resposta vencedora pela composta. `app/chamados/services/resolver.py:198-219` |
| D-10 | Pergunta padrão e identificação do ramo da frase no apresentador compartilhado. `app/chamados/services/resolver_caso.py:151-180,428-441` |
| D-11 | Fechamento dos alcances atuais e anteriores, seguido da substituição individual. `app/chamados/services/lista_resolver_lavrada.py:38-66,111-123` |
| D-12 | Trava advisory de sessão por schema, transação própria em `REPEATABLE READ` e liberação em `finally`. `app/chamados/services/lista_resolver_lavrada.py:25-35,134-154` |
| D-13 | `VERSAO_LISTA = 1`, `ESCRITORES`, `FAMILIA_DE`, `PORTAS` e referências às provas na matriz. `app/chamados/services/lista_resolver_lavrada.py:18,100-101`, `app/core/tests/test_contract_escritores_estado.py:15-35`, `app/core/portas.py:73,248-250`, `app/core/contratos_estruturais.py:501-509` |
| D-14 | Inventário explícito das referências, carimbos, códigos e frase calculada na máscara. `bin/sombra_regras_pessoais.py:168-186` |

## Migration

### CasoResolverLavrado

Colunas criadas em `app/chamados/migrations/0063_lista_resolver.py:11-36`.

| Grupo | Colunas |
|---|---|
| Identidade | `id`, `tipo`, `chamado_id`, `colaborador_id`, `empresa_id` |
| Localização | `posto_id`, `praca_id` |
| Classificação | `verbo`, `lado`, `motivo` |
| Tempo | `dia_fato`, `dia`, `abertura`, `competencia_mes`, `competencia_ano` |
| Folha e HE | `folha_paga`, `minutos_he`, `estado_he` |
| Perguntas | `resposta_pergunta_id`, `resposta_em`, `pergunta_exibida_id` |
| Frase | `frase_calculada`, `frase_origem`, `frase_ausencia_id` |
| Fotografia | `versao_lista`, `lista_lavrada_em` |

**Restrições**

| Nome | Impede | Onde |
|---|---|---|
| `resolver_chamado_unico` | Duplicação do chamado original | Migration:40-41 |
| `resolver_he_unica` | Duplicação da HE no mesmo recorte completo | Migration:42-43 |
| `resolver_donos` | Identidades inválidas de pessoa e empresa | Migration:44-45 |
| `resolver_competencia` | Competência parcial ou mês inválido | Migration:46-49 |
| `resolver_tipo_campos` | Mistura de tipos, verbos, lados e campos obrigatórios | Migration:50-59 |
| `resolver_resposta_par` | Referência de resposta sem instante ou vice-versa | Migration:60-62 |
| `resolver_frase_ramo` | Coexistência de frase calculada com ramo de leitura da origem | Migration:63-67 |

**Índices** em `app/chamados/migrations/0063_lista_resolver.py:70-75`.

- Pessoa/dia.
- Lado/dia/pessoa.
- Empresa/lado/dia.
- Posto/dia.
- Praça/dia.
- Empresa/ano/mês da competência.

### AvisoResolver

Colunas criadas em `app/chamados/migrations/0063_lista_resolver.py:82-144`.

| Grupo | Colunas |
|---|---|
| Evento | `id`, `chave_evento`, `tipo_ato`, `escopo` |
| Referências | `chamado_id`, `pergunta_id`, `colaborador_id`, `empresa_id`, `posto_id`, `praca_id` |
| Recorte | `dia`, `competencia_mes`, `competencia_ano` |
| Processamento | `criado_em`, `aviso_estado`, `aviso_tentativas`, `aviso_tentado_em`, `aviso_erro`, `aviso_confirmado_em` |
| Controle | `versao_controle`, `reconstrucao_integral_em` |

**Restrições**

| Nome | Impede | Onde |
|---|---|---|
| Unicidade de `chave_evento` | Duplicação da ocorrência | Migration:83 |
| `aviso_resolver_identidade` | Segundo controle, ato fora de 1–41 e mistura entre controle e evento | Migration:148-161 |
| `aviso_resolver_comp` | Competência parcial ou inválida | Migration:162-165 |
| `aviso_resolver_escopo` | Escopo sem referências obrigatórias | Migration:166-173 |
| `aviso_resolver_confirmacao` | Confirmação sem instante ou instante sem confirmação | Migration:174-177 |
| `aviso_resolver_erro` | Código de erro fora do vocabulário fechado | Migration:178-180 |

Índices parciais de pendentes por criação/PK, pessoa/criação, empresa/competência, confirmados por confirmação e falhas por estado. (`app/chamados/migrations/0063_lista_resolver.py:183-191`)

## RED-CERTO

As razões abaixo foram obtidas por leitura da BASE e do código construído. A mordida efetiva no PostgreSQL e a execução dos mutantes estão [nao verificado].

| RED | Por que cai na BASE | Mutante a plantar | Teste novo | [nao verificado]
|---|---|---|---|
| R-1 | Pago reduzido a contador. `resolver.py:139-143` na BASE | Descartar entregues antes da publicação | `test_lista_resolver_lavrada.py:49` |
| R-2 | Chave HE apresentada contém só o dia. `resolver.py:77-79` | Retirar empresa, mês ou ano da chave condicional, individualmente | `test_lista_resolver_lavrada.py:65` |
| R-3 | Inexistência das novas restrições na BASE | Remover cada unicidade ou restrição correspondente separadamente | `test_lista_resolver_lavrada.py:92` |
| R-4 | Inexistência da projeção separando dia e competência. `resolver.py:82-89` | Derivar competência pelo dia apresentado | `test_lista_resolver_lavrada.py:116` |
| R-5 | `com_resposta` perde a PK vencedora. `resolver.py:195-205` na BASE | Eleger pela coluna crua `respondida_em` ou retirar o desempate por PK | `test_lista_resolver_lavrada.py:127` |
| R-6 | Enriquecimento perde a pergunta escolhida. `resolver_caso.py:407-433` na BASE | Escolher a primeira pergunta cronológica | `test_lista_resolver_lavrada.py:144` |
| R-7 | Inexistência da forma persistível da frase. `resolver_caso.py:151-169` | Ignorar presença de batida ou aceitar batida de outra pessoa | `test_lista_resolver_lavrada.py:157` |
| R-8 | Frases e resposta carregam textos livres na apresentação. `resolver_caso.py:151-169`, `resolver.py:195-204` na BASE | Persistir cada um dos quatro textos protegidos | `test_lista_resolver_lavrada.py:171` |
| R-9 | Escritor individual inexistente na BASE | Retirar a exclusão dos casos excedentes ou a identidade anterior do alcance | `test_lista_resolver_lavrada.py:195` |
| R-10 | Publicação por caso inexistente na BASE | Limitar o universo da partição ao chamado solicitado | `test_lista_resolver_lavrada.py:220` |
| R-11 | Controle e avisos inexistentes na BASE | Marcar controle completo na operação individual ou liberar segunda identidade de controle | `test_lista_resolver_lavrada.py:240` |
| R-12 | Entidades e prova da porta inexistentes na BASE | Enriquecer todos os casos na GET ou retirar entidade de `FAMILIA_DE` | `test_lista_resolver_lavrada.py:265`, `test_porta_chamado_e3.py:122` |

Duas provas complementares foram escritas.

- HE efetivamente lavrada que sai após decisão vigente. O mutante é ignorar a decisão na seleção. `app/chamados/tests/test_lista_resolver_lavrada.py:81`.
- Duas aplicações com a mesma fotografia conservam linhas, PKs e controle. O mutante é substituir por inserções que alteram a identidade física. `app/chamados/tests/test_porta_chamado_e3.py:103-118`.

### Trechos literais da cura

**Identidade dos entregues, R-1**

Antes (`resolver.py:141-142`, BASE)

```python
entregues = Counter(c['lado'] for c in casos if c['chamado'].pk in pagos)
vivos = [c for c in casos if c['chamado'].pk not in pagos] + no_recorte(he, entradas, empresa)
```

Depois (`app/chamados/services/resolver.py:146-149`)

```python
for c in casos:
    c['verbo'] = verbos[c['chamado'].pk]
    c['folha_paga'] = c['chamado'].pk in pagos
```

**Identidade HE, R-2 e R-3**

Antes, a chave de apresentação.

```python
chave=f'he{dia.isoformat()}'
```

Depois (`app/chamados/services/lista_resolver_lavrada.py:105-108`)

```python
return 'he', linha.empresa_id, linha.competencia_ano, linha.competencia_mes, linha.colaborador_id, linha.dia
```

**Dia e competência, R-4**

Depois, a origem da competência e do dia é preservada separadamente. (`app/chamados/services/lista_resolver_lavrada.py:89-90`)

```python
dia_fato=caso.get('dia_do_fato'), dia=caso['dia'], abertura=caso['abertura'],
competencia_mes=comp.mes if comp else None, competencia_ano=comp.ano if comp else None,
```

**Última resposta, R-5**

Antes (`resolver.py:195`, BASE)

```python
c['resposta_em'] = resposta[0][0] if resposta else None
```

Depois (`app/chamados/services/resolver.py:218-219`)

```python
c['resposta_em'] = resposta[0][0] if resposta else None
c['resposta_pergunta_id'] = resposta[0][1] if resposta else None
```

**Pergunta exibida e frase, R-6 a R-8**

Depois (`app/chamados/services/resolver_caso.py:156-158,428`)

```python
referencias.update({'frase_origem': origem, 'frase_ausencia_id': ausencia_id,
                    'frase_calculada': frase if origem is None else None})
```

```python
referencias = {'pergunta_exibida_id': aberta.pk if aberta else None}
```

**Substituição e alcance, R-9 e R-10**

Depois (`app/chamados/services/lista_resolver_lavrada.py:117-123,150-152`)

```python
linha.pk = antigas.pop(chave_caso(linha), None)
```

```python
CasoResolverLavrado.objects.filter(pk__in=antigas.values()).delete()
```

```python
pessoas = _alcances(colaborador_id, chamado_id)
casos = fonte_lista_resolver(agora=agora, pessoas=pessoas)
```

**Controle incompleto, R-11**

Depois (`app/chamados/services/lista_resolver_lavrada.py:129-131`)

```python
controle.versao_controle = VERSAO_LISTA
controle.aviso_estado = 'controle_incompleto'
controle.save(force_insert=True)
```

**Escritor único, R-12**

Depois (`app/core/portas.py:249-250`)

```python
'CasoResolverLavrado': ('chamados/services/lista_resolver_lavrada.py',),
'AvisoResolver': ('chamados/services/lista_resolver_lavrada.py',),
```

## Sigilo

| Possível entrada de texto livre | Proteção na publicação |
|---|---|
| Assunto ou título | Ramo `assunto`, com frase calculada nula |
| Resposta do colaborador | Somente PK e instante |
| Rótulo de ausência | Ramo `ausencia`, com referência validada |
| `hora_tentativa` | Ramo `excecao`, com frase calculada nula |
| Mensagem de erro do aviso | Campo restrito a códigos fechados |

Autoridades e armazenamento em `app/chamados/services/resolver_caso.py:151-180`, `app/chamados/services/lista_resolver_lavrada.py:79-102`, `app/chamados/models.py:5797-5799`. Prova por marcadores em `app/chamados/tests/test_lista_resolver_lavrada.py:171-193`.

## Contagem do diff

Contagem estática da cópia, após conferir HEAD e caminhos modificados.

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/chamados/models.py` | 191 | 0 |
| `app/chamados/migrations/0063_lista_resolver.py` | 195 | 0 |
| `app/chamados/services/resolver.py` | 29 | 7 |
| `app/chamados/services/resolver_caso.py` | 24 | 11 |
| `app/chamados/services/lista_resolver_lavrada.py` | 154 | 0 |
| `app/chamados/tests/test_lista_resolver_lavrada.py` | 280 | 0 |
| `app/chamados/tests/test_porta_chamado_e3.py` | 31 | 1 |
| `app/core/portas.py` | 4 | 0 |
| `app/core/contratos_estruturais.py` | 4 | 1 |
| `app/core/tests/test_contract_escritores_estado.py` | 21 | 0 |
| `bin/sombra_regras_pessoais.py` | 20 | 0 |
| **Total** | **953** | **20** |

Código e declarações somam 642 adições. Testes comportamentais somam 311 adições, 11 acima da estimativa superior do apetite. [nao verificado]

## Pendências de verificação

- Motivo efetivo de cada RED, mutantes mortos, suíte inteira e censo estrutural executado [nao verificado]. [nao verificado]
- DDL e restrições no PostgreSQL, concorrência real, máscara em sombra e desempenho [nao verificado].
- Igualdade caso a caso com a frota de produção [nao verificado].
- Reconstrução integral, comparação e isolamento do cache de catálogo pertencem ao B2, conforme o dossiê fornecido.

**CASO-DE-ORIGEM** — a prova reúne dois chamados acionáveis e um entregue, conserva suas identidades e verifica a HE por recorte. (`app/chamados/tests/test_lista_resolver_lavrada.py:49-90`)

LEI-AKITA: origem=app/chamados/services/resolver.py:121, testemunha=app/chamados/services/resolver_caso.py:151 e app/chamados/services/resolver.py:198, RED=app/chamados/tests/test_lista_resolver_lavrada.py:49, quem-mais-le=app/chamados/views_resolver.py:251-270, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:59 · sessao 78d452fa1337 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/templates/chamados/resolver.html:7

### Decisões implementadas

- **E-1.** Símbolo dentro de `#espera-resolver`, com aviso textual imediato e `aria-hidden` no complemento visual. `app/templates/chamados/resolver.html:55`
- **E-2.** SVG inline, `currentColor`, `title` e tokens da casa. `app/templates/chamados/resolver.html:9,56`
- **E-3.** Atraso de 300 ms e esmaecimento por CSS. `app/templates/chamados/resolver.html:14`
- **E-4.** Centro da interseção visível, recalculado na rolagem e no redimensionamento. Centro da janela para lista vazia ou fora da área visível. `app/templates/chamados/partials/_js_resolver.html:23`
- **E-5.** Movimento reduzido desliga a rotação. `app/templates/chamados/resolver.html:20`
- **E-6.** Encerramento pelo indicador existente, inclusive em erro. `app/templates/chamados/partials/_js_resolver.html:44,185,192`
- **E-7.** Abrangência das navegações explícitas pelo ciclo existente. `app/templates/chamados/partials/_js_resolver.html:128,199,216`
- **T-1.** Horários posicionais passam a ser exibidos como “sem horário previsto”, preservando as marcações. `app/chamados/services/resolver.py:279`, `app/templates/chamados/partials/_resolver_pessoa.html:116`
- **T-2.** Quantidade de batidas obtida pela autoridade do chamado. `app/chamados/services/resolver_caso.py:176`, `app/chamados/services/acoes_chamado.py:294`

### REDs escritos

Motivos esperados de falha na BASE, por leitura estática.

| RED | Motivo |
|---|---|
| R1 | Ausência do símbolo, atraso e posicionamento. `app/core/tests/test_smoke_resolver_espera.py:63` |
| R2 | Ausência do componente visual com atraso verificável. `app/core/tests/test_smoke_resolver_espera.py:84` |
| R3 | Ausência do símbolo durante as duas falhas retidas. `app/core/tests/test_smoke_resolver_espera.py:101` |
| R4 | Ausência do símbolo nas demais navegações. `app/core/tests/test_smoke_resolver_espera.py:117` |
| R5 | Rótulos posicionais aparecem no campo previsto, inclusive em HE. `app/chamados/tests/test_resolver.py:539`, `app/chamados/tests/test_resolver_decide.py:621` |
| R6 | Botão singular para chamado com oito batidas distintas. `app/chamados/tests/test_resolver_decide.py:81`, `app/core/tests/test_smoke_resolver_espera.py:148` |

### Mutantes para o certificador

**1. Tirar o desligamento** — `app/templates/chamados/partials/_js_resolver.html:44`

Antes:

```js
indicador.hidden = !ativo;
```

Depois:

```js
if (ativo) indicador.hidden = false;
```

Cai R3, pela permanência do indicador após erro.

**2. Zerar o atraso** — `app/templates/chamados/resolver.html:14`

Antes:

```css
animation:resolver-espera-aparecer 0s .3s forwards;
```

Depois:

```css
animation:resolver-espera-aparecer 0s 0s forwards;
```

Caem R1 e R2, pela quebra da condição de atraso de 300 ms.

**3. Centralizar na tabela inteira** — `app/templates/chamados/partials/_js_resolver.html:33`

Antes:

```js
simbolo.style.top = (x1 < x2 && y1 < y2 && caixa.querySelector('[data-pessoa]') ?
  (y1 + y2) / 2 : innerHeight / 2) - origem.top + 'px';
```

Depois:

```js
const tabela = caixa.querySelector('table').getBoundingClientRect();
simbolo.style.top = (tabela.top + tabela.bottom) / 2 - origem.top + 'px';
```

Cai R1, pela geometria incorreta.

**4. Retirar o recálculo na rolagem** — `app/templates/chamados/partials/_js_resolver.html:36`

Antes:

```js
window.addEventListener('scroll', posicionarEspera, true);
```

Depois: remover essa linha.

Cai R1, pelo centro incorreto depois de rolar e cortar a caixa pela janela.

**5. Contar ocorrências repetidas** — `app/chamados/services/resolver_caso.py:176`

Antes:

```python
quantidade = len(acoes_chamado._batidas_do_chamado(chamado))
```

Depois:

```python
quantidade = 1 + len((chamado.contexto_json or {}).get('ocorrencias') or [])
```

Cai R6, pela quantidade incorreta.

**6. Exibir o rótulo posicional** — `app/chamados/services/resolver.py:283`

Antes:

```python
'previsto': c['hora_prevista'] if _tem_hora(c['hora_prevista']) else '',
```

Depois:

```python
'previsto': c['hora_prevista'],
```

Cai R5, inclusive na prova de HE.

### Diff e verificações

- Código: **45 adições, 4 remoções**, total de 49 linhas de diff.
- Testes: **220 adições**. [nao verificado]
- Oito arquivos alterados, incluindo o smoke novo. Dentro dos tetos e da lista autorizada.
- `git diff --check` passou. AST dos cinco arquivos Python passou. [nao verificado]
- BASE confirmada em `c3c727e95a904ca64059f86c3196efcdc801af0e`.

### Quem mais lê

- Relógio: a gaveta e o enriquecimento das pontas de HE. `app/templates/chamados/partials/_resolver_pessoa.html:114`, `app/chamados/services/resolver_he.py:69`.
- Rótulo GPS: os formulários da gaveta e os testes de decisão. `app/templates/chamados/partials/_resolver_pessoa.html:147`, `app/chamados/tests/test_resolver_decide.py:519`. O texto do fio legado tem escritor próprio em `app/templates/chamados/partials/modal_fio.html:559`.

A referência efetiva do predicado horário é `app/ponto/propositor.py:24`. A materialização possui conversor local em `app/chamados/services/materializacao.py:561`. Reutilizei `_tem_hora`.

### Pendente de certificação

REDs, mutantes, suite e navegador [nao verificado], por restrição expressa do brief. Verificação sintática JavaScript [nao verificado], por ausência de Node no ambiente. Registro da espera futura na etapa 3 da Central e na gaveta comum cabe à sessão, conforme aval x_1. [nao verificado]

**LEI-AKITA:** origem=app/templates/chamados/partials/_js_resolver.html:39, testemunha=app/ponto/propositor.py:24 e app/chamados/services/acoes_chamado.py:294, RED=R1–R6 acima, quem-mais-le=app/chamados/services/resolver_he.py:69 e app/templates/chamados/partials/_resolver_pessoa.html:114, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:55 · sessao 6698afa1be2b · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | commit c4e7fa5c207165b1d09b7e6c50d474cda22720c0 | proximo: devolver ao construtor | onde: app/templates/core/_copiloto.html:188

## Bloqueios

**B1 — A aba antiga continua mostrando a conversa de outra conta.**

- `restaurar()` copia o histórico para o DOM. A troca da marca no armazenamento não limpa as bolhas já desenhadas. `app/templates/core/_copiloto.html:166-181`
- Uma resposta atrasada continua aparecendo na aba antiga, mesmo quando `guardar()` recusa sua persistência. `app/templates/core/_copiloto.html:157-160,199-202`
- O teste verifica o armazenamento e a tela da conta nova, mas não verifica se a tela antiga ainda contém o segredo. `app/core/tests/test_copiloto_conversa_por_sessao.py:96-101`

**Bloqueia:** exposição de texto entre contas e descumprimento de C-4. `app/templates/core/_copiloto.html:166-181`

**Menor correção:** invalidar o painel antigo, limpar texto e campo de entrada, descartar respostas pendentes quando sua sessão perder validade.

**B2 — Uma pergunta pode transportar histórico de uma autorização anterior.**

- A comparação é entre duas marcas locais: a do HTML antigo e a do armazenamento. Nenhuma delas consulta a sessão atualmente autenticada. `app/templates/core/_copiloto.html:138-145,188-195`
- Se alguém perder `ver_ausencias`, conservar outra ação da IA e continuar na mesma página, ambas as marcas locais continuam iguais. O histórico anterior segue no POST. `app/core/context_processors_ia.py:34-38`, `app/templates/core/_copiloto.html:185-195`
- A troca de conta também pode ocorrer pelo Django Admin, cuja entrada está fora do template que descarta o histórico. A aba antiga usa o cookie CSRF disponível no momento do envio. `app/config/urls.py:24`, `app/templates/core/_copiloto.html:193-196`
- O servidor exige alguma permissão da IA, mas aceita o histórico recebido sem conferir sua origem, sua sessão ou suas permissões. `app/core/views_ia.py:69-85,879-889,931-933`

**Bloqueia:** C-5 depende de uma nova página já ter atualizado o armazenamento. O caminho de transporte permanece aberto. `app/templates/core/_copiloto.html:149-157,188-195`

**Menor correção:** transportar a marca junto do histórico e validá-la na porta do servidor pela mesma derivação usada no contexto. Exige ampliar os arquivos autorizados pelo contrato.

**B3 — Uma página desatualizada pode apagar a conversa da sessão atual.**

- A inicialização interpreta toda marca diferente como autorização para sobrescrever o guardado. `app/templates/core/_copiloto.html:149-152`
- Sequência possível pelo código: uma página de A demora a executar seu script, B entra e começa uma conversa, o script de A executa e substitui o histórico de B por uma lista vazia com a marca de A. `app/templates/core/_copiloto.html:138-152`
- O middleware de produção impede cache HTTP de HTML. O `pageshow` do PWA também pede recarga quando há restauração pelo BFCache. `app/core/middleware.py:202-212`, `app/config/settings/saas.py:72`, `app/static/pwa.js:431`
- O service worker usa rede primeiro na navegação, mas admite retorno de HTML do cache quando a rede falha. O ramo de GET não navegacional da raiz grava respostas no cache sem verificar seu conteúdo ou o usuário. `app/static/sw.js:30-49,67-79`. Existência efetiva de HTML administrativo nesse cache [nao verificado].

**Bloqueia:** regressão por perda da conversa atual e violação de C-5. `app/templates/core/_copiloto.html:149-152`

**Menor correção:** confirmar a atualidade do documento antes de inicializar ou substituir o histórico.

**B4 — Logout e casca do colaborador deixam o texto anterior no navegador.**

- O logout encerra a sessão e redireciona para o login. A limpeza está exclusivamente no componente do copiloto. `app/core/views.py:82-87`, `app/templates/core/_copiloto.html:149-152`
- `login.html` é servido diretamente. A casca `base_app.html` também fica fora do grafo de inclusão do copiloto. `app/core/views.py:79`, `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-40`
- Há caminhos reais que selecionam essa casca, inclusive a ciência de comunicados no aplicativo. `app/comunicados/views.py:40-54,72-77`, `app/templates/comunicados/ciencia.html:1`
- O dashboard convencional do colaborador herda `base.html` e alcança a limpeza. Portanto, esse caminho específico está coberto. `app/core/views.py:273-274`, `app/templates/core/dashboard_colaborador_v2.html:1`, `app/templates/base.html:418`

**Bloqueia:** C-4 exige descartar o texto inclusive quando a conta seguinte não pode usar a IA. A limpeza depende da casca visitada. `app/templates/core/_copiloto.html:149-152`

**Menor correção:** executar a invalidação nas transições de sessão e nas duas cascas.

**B5 — Falha transitória do armazenamento pode deixar a conversa sem persistência até recarregar.**

- Ausência da chave, conteúdo incompatível e erro de leitura produzem o mesmo `null`. Se a inicialização não conseguir gravar o objeto vazio, as gravações seguintes são recusadas por `guardar()`. `app/templates/core/_copiloto.html:139-160`
- Mesmo após o armazenamento voltar a funcionar, a página continua sem conseguir recriar a chave. Antes, a ausência da chave inicializava um array vazio. `x_4_diff.patch` e `app/templates/core/_copiloto.html:157-160`
- A inicialização acrescenta um `catch` vazio, apesar da proibição expressa do contrato de introduzir tratamento que engula erro. `app/templates/core/_copiloto.html:149-152`

**Bloqueia:** regressão na recuperação da persistência e descumprimento do contrato. `app/templates/core/_copiloto.html:149-160`

**Menor correção:** distinguir falha de armazenamento de marca incompatível, permitindo recuperação segura após validar a sessão atual.

## Fila

**F1 — A perda de continuidade precisa ficar explícita para o usuário.**

- O histórico legado, as conversas de sessões encerradas, as conversas anteriores a mudanças de permissões e o estado de painel aberto são descartados. `app/templates/core/_copiloto.html:138-152`
- A mudança está prevista no contrato fornecido. Orientação ao usuário no manual ou na interface [nao verificado].

**Destino:** documentação do copiloto.

**F2 — Continua aberta a autorização por domínio das ferramentas da IA.**

- Basta possuir uma ação da união das permissões da IA para entrar na rota. `app/core/ia_acoes.py:64-69`, `app/core/views_ia.py:885-889`
- A mensageria recebe o cliente, a pergunta e o histórico, sem a identidade ou a lista de permissões do administrador. `app/core/views_ia.py:931-933`

**Destino:** IA-DOMINIO-POR-FERRAMENTA, já registrada em `app/docs/BACKLOG.md:832`.

## Conferências do contrato

**Marca — C-1**

- HMAC-SHA256 truncado a 32 caracteres hexadecimais, incluindo sessão, usuário e permissões ordenadas. Superusuário recebe o conjunto efetivo `['*']`. `app/core/context_processors_ia.py:34-38`
- A derivação é determinística para os mesmos insumos e não publica diretamente a chave da sessão. A qualidade e a estabilidade do segredo em produção [nao verificado].
- A marca pode ser copiada e reaproveitada como valor local. Ela também volta ao valor anterior se o mesmo conjunto de permissões for restabelecido na mesma sessão. `app/core/context_processors_ia.py:38`, `app/templates/core/_copiloto.html:142`
- Não há evidência de apagamento por mera alteração da ordem das permissões. `app/core/context_processors_ia.py:37`

**Censo — C-3**

| Chave | Escritores e leitores |
|---|---|
| `hxIaFio` | `gravar`, `guardar`, `limpar`, inicialização, `ler`, `restaurar`, `enviar`. `app/templates/core/_copiloto.html:138-188` |
| `hxIaAberto` | Inicialização, encerramento, abertura, restauração do estado aberto e X. `app/templates/core/_copiloto.html:149-152,162-163,205-220` |
| Testes | Leitura, plantio de legado e conferência de ambas as chaves. `app/core/tests/test_copiloto_conversa_por_sessao.py:34,86-106` |

A busca pelos dois nomes na cópia inteira, incluindo `app/static`, não encontrou outro consumidor de produto. O formato novo é consistente entre os consumidores encontrados. `app/templates/core/_copiloto.html:138-220`

**Pautas, ausência de sessão e armazenamento**

- O fechamento de Pautas sem botão da IA permanece ligado antes da inicialização do histórico. `app/templates/core/_copiloto.html:130-135`
- Usuário anônimo ou inativo recebe marca vazia. A ausência de sessão é tratada por `getattr`. `app/colaboradores/mixins.py:327-330`, `app/core/context_processors_ia.py:32-39`
- JSON inválido e itens malformados são recusados. Bloqueio de armazenamento e cota cheia não interrompem diretamente o desenho das bolhas ou o envio da pergunta. Subsiste B5. `app/templates/core/_copiloto.html:139-160,170-202`

**Consultas — C-2**

- A marca reutiliza `get_all_permissions()` após o predicado `tem_acao`. Superusuário dispensa essa leitura; anônimo e usuário sem acesso dispensam a derivação. `app/colaboradores/mixins.py:322-332`, `app/core/context_processors_ia.py:32-38`
- O teste compara as consultas para usuário autorizado, superusuário e usuário sem IA. `app/core/tests/test_copiloto_conversa_por_sessao.py:116-128`
- Nenhuma consulta adicional identificada pelo código. Medição independente de todas as páginas [nao verificado].

**Continuidade normal — C-6**

- Permanecem o limite de 40 mensagens guardadas, seis enviadas, continuidade entre páginas com marca válida, encerramento pelo ícone e ocultação pelo X. `app/templates/core/_copiloto.html:157-166,188-220`

## Quem lê a conversa fora do navegador

1. O core saneia o histórico para seis turnos de até 400 caracteres e o encaminha à mensageria. `app/core/views_ia.py:65-85,931-933`
2. A mensageria usa turnos anteriores do administrador para resolver referências a pessoas e datas e selecionar ferramentas. `mensageria/nucleo/views.py:140-147`, `mensageria/nucleo/ferramentas.py:647-670`
3. O histórico integra o prompt enviado ao modelo da Anthropic. `mensageria/nucleo/copiloto.py:349-382,660-673`, `mensageria/nucleo/ia.py:79-88`
4. O diário registra pergunta e resposta. Uma resposta que incorpore fatos do histórico pode, consequentemente, chegar ao diário. `mensageria/nucleo/copiloto.py:637-640`, `mensageria/nucleo/diario.py:136-143`

Essas portas permanecem sem validação da nova marca. `app/core/views_ia.py:931-933`

## Provas x_7

- O teste novo executa o JavaScript efetivamente renderizado pela view, extraído do HTML autenticado. `app/core/tests/test_copiloto_conversa_por_sessao.py:24-29,54-71`
- O navegador é simulado. O `fetch` sempre responde com sucesso, o cookie está vazio e não existem eventos reais de navegação ou troca de sessão. `app/core/tests/test_copiloto_conversa_por_sessao.py:18-32`
- M1 e M3 devem cair na restauração incompatível; M2 na revogação; M4 no legado; M5 na sobrescrita tardia. Os testes correspondentes têm asserções coerentes com esses defeitos. `app/core/tests/test_copiloto_conversa_por_sessao.py:36-39,73-101`
- M6 verifica a chave literal no HTML; M7, o número de consultas; M8, a limpeza sem IA. `app/core/tests/test_copiloto_conversa_por_sessao.py:91-94,110-128`
- O anexo x_7 registra oito mutantes derrotados, RED da tela antiga, 294 testes dos recortes e 22.339 da suite inteira com sucesso. `x_7_provas.txt:2-14` [nao verificado]
- A asserção exata que derrubou cada mutante, os patches efetivamente plantados e a ligação independente da suite com o hash [nao verificado]. [nao verificado]

Faltam provas da invalidação do DOM antigo, do POST sob autorização alterada, de página executada fora de ordem e de recuperação do armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:18-39,96-101`

## Decisão sobre a obra dependente

**RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER continua bloqueada.** O caminho comum entre páginas novas foi curado, mas B1 e B2 ainda permitem exibir ou transportar número, período e situação provenientes da conversa anterior. `app/templates/core/_copiloto.html:166-202`, `app/core/views_ia.py:69-85,931-933`, `app/docs/BACKLOG.md:833`

## Mão dupla de x_3

As afirmações C-4 e C-5 excedem o que o código entrega. O leitor é centralizado, porém responde pela compatibilidade de dois valores locais, sem confirmar a autoridade vigente. `app/templates/core/_copiloto.html:139-152,188-195`

Não identifiquei segundo juiz de RBAC ou de ausência. A permissão continua delegada a `tem_acao`. `app/core/context_processors_ia.py:30-32`, `app/core/ia_acoes.py:66-69`

A sonda fornecida registra 21 pares compartilhados entre 2.481 e um par compartilhado entre os quatro que usaram o copiloto. Trocas efetivas de conta e exposições consumadas [nao verificado]. `x_5_medida.txt:1-6`

A cópia não contém metadados Git acessíveis. A comparação independente entre os dois commits e a contagem efetiva do diff [nao verificado]. O parecer usa o código disponível e os anexos fornecidos. [nao verificado]

## 27/12 07:55 · sessao 7e8e0832fca8 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: verde | proximo: registrar F2 e abrir construtor apos verificador verde da pagina unica | onde: app/docs/BACKLOG.md:3063

# Contrato — GESTAO-DE-CAMPO-PAGINA-UNICA-F2

Aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740.

## 1. Como é hoje

A cópia examinada contém a implementação da página única, inclusive a exigência de conta de gestão válida e a mudança da equipe para uma leitura compartilhada. A identificação criptográfica do commit `daa3a2ab756bae254e098eda36f0193a65c83cbf` não pôde ser conferida porque a cópia não contém `.git`. `app/core/views_painel_campo.py:83-123`, `app/core/views_supervisao_campo.py:40-98`. [nao verificado]

### A página

| Parte | Comportamento atual | Fonte |
|---|---|---|
| Casca | Página única, largura cheia, barra, aviso de gravação e quadros. | `app/templates/core/painel_campo.html:6-30` |
| Supervisores | Nome, postos, pessoas, conta, última atividade, Excluir e + Supervisor. | `app/templates/core/partials/_supervisores_quadros.html:27-53` |
| Postos do supervisor | Terceiro quadro, preenchido ao escolher um supervisor. Contém Tirar, Excluir e destino dos postos. | `app/templates/core/partials/_supervisores_quadros.html:54-62` |
| Postos | Todos, Sem supervisor, Com supervisor ou Com outro, busca, praça e Com gente. | `app/templates/core/partials/_supervisores_quadros.html:65-87` |
| Escolha do supervisor | Estado exclusivamente do JavaScript, `estado.escolhido`. | `app/templates/core/partials/_supervisores_script.html:8-26` |
| Seleção de postos | Individual ou por praça, limitada aos postos que o recorte apresenta. | `app/templates/core/partials/_supervisores_script.html:33-43,90-105,424-427` |
| + Supervisor | Escolhe conta livre de gestão e depois colaborador ativo. A ligação é gravada na porta existente. | `app/templates/core/partials/_supervisores_script.html:373-389` |

### A gaveta do supervisor

Hoje é a gaveta do **dia a dia**. Clicar na última atividade, inclusive quando consta «sem atividade», abre `painel_campo_dia`. O nome na linha escolhe o supervisor para o terceiro quadro. `app/templates/core/partials/_supervisores_linha.html:2-16`, `app/templates/core/partials/_supervisores_script.html:369-372`.

O dia a dia apresenta a conta, o dia, os atos por hora, os grupos, os registros efetuados pelo sistema e o PDF. Trocar o dia substitui o conteúdo inteiro da gaveta. No Histórico, preserva-se a volta para o dia e a busca da lista original. `app/templates/core/partials/_painel_campo_dia.html:1-36`.

### A gaveta do posto

A página abre a mesma gaveta utilizada no cadastro de Postos. Ela apresenta Equipe, Adicionar colaborador, Semana e Dados do posto. Permite trocar o supervisor conforme a permissão existente. A seleção de supervisores carrega somente quando se clica em trocar. `app/templates/colaboradores/partials/painel_posto.html:6-139`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:24-35,192-213`.

Ao colocar ou retirar colaboradores, o corpo da gaveta pode ser substituído. Quando fecha, o script avisa que os postos mudaram e a página relê seus quadros. `app/templates/colaboradores/partials/_gaveta_posto_script.html:141-187,240-265`.

### Rotas de leitura

As rotas abaixo são as existentes na cópia.

| Rota | Retorno e permissão |
|---|---|
| `/gestao-de-campo/` | Página HTML. Sessão e `gerir_usuarios`. Sem permissão, redireciona ao painel. `app/core/views_painel_campo.py:83-123` |
| `/gestao-de-campo/?aba=historico&parcial=1` | HTML do Histórico filtrado por dia e busca. Mesma permissão. `app/core/views_painel_campo.py:89-101` |
| `/gestao-de-campo/<tipo>/<pk>/` | HTML do dia a dia de pessoa ou conta de gestão. Sessão e `gerir_usuarios`. Alvo inexistente ou tipo inválido, 404. `app/core/views_painel_campo.py:126-162` |
| `/gestao-de-campo/<tipo>/<pk>/pdf/` | PDF do mesmo dia a dia. Mesma permissão e mesma função `_dia_de`. `app/core/views_painel_campo.py:165-186` |
| `/configuracoes/supervisao-campo/busca/` | HTML da busca dos colaboradores ativos ainda sem supervisão, até 30 por vez. Sessão e `gerir_usuarios`. `app/core/views_supervisao_campo.py:127-153` |
| `/configuracoes/supervisao-campo/supervisores/` | JSON com supervisores elegíveis e motivos dos inelegíveis. Sessão e `gerir_usuarios`, com 403 na falta da ação. `app/core/views_supervisao_campo.py:134-144` |
| `/colaboradores/postos/<pk>/painel/` | HTML da gaveta do posto. Sessão, `ver_postos` e `ver_cadastro`. O parâmetro `semana` devolve o parcial da semana. `app/colaboradores/views.py:706-731` |
| `/colaboradores/postos/<pk>/colabs/buscar/` | JSON com colaboradores elegíveis à busca, posto atual e indicação de mais resultados. Sessão, `ver_postos` e `ver_cadastro`. `app/colaboradores/views.py:734-758` |

### Rotas de gravação

As cinco portas de supervisão têm prefixo `/configuracoes/supervisao-campo/`, exigem POST, sessão, CSRF e `gerir_usuarios`. Todas passam por `gravar`, em transação atômica. Devolvem JSON `{aviso, ato}` ou HTTP 409 com `{erro}`. `app/core/urls.py:51-60`, `app/core/views_supervisao_campo.py:249-262`.

| Sufixo | Dados e função existente |
|---|---|
| `por/` | `supervisor`, `visto=posto:dono`. Chama `por_postos_supervisor`. `app/core/views_supervisao_campo.py:189-193` |
| `tirar/` | `visto=posto:dono`. Chama `tirar_posto_supervisor`. `app/core/views_supervisao_campo.py:196-199` |
| `desfazer/` | Identificador `ato`. Chama `desfazer_supervisao`. `app/core/views_supervisao_campo.py:202-204` |
| `ligar/` | `supervisor`, `conta`, `antes`. Liga, troca ou desliga a conta. `app/core/views_supervisao_campo.py:207-221` |
| `desligar/` | `supervisor`, `destino`, `conta`, todos os postos vistos. Exclui o supervisor e desliga a conta. `app/core/views_supervisao_campo.py:224-243` |

As portas da gaveta do posto também permanecem.

| Rota relativa a `/colaboradores/postos/<pk>/` | Retorno |
|---|---|
| `colabs/add/` | POST de colaboradores e seus postos anteriores. HTML atualizado ou 409 com `{erro, mudaram}`. |
| `colabs/remove/` | POST do colaborador. HTML atualizado ou recusa da operação. |

Ambas exigem as permissões de abertura da gaveta e `editar_postos`. `app/colaboradores/urls.py:40-44`, `app/colaboradores/views.py:761-867`.

Editar e desativar o posto são ações do cadastro, com `editar_postos`, pelas portas próprias. `app/colaboradores/views.py:903-963,1064-1084`.

### Aviso, recusa e arrastar

- O aviso e seu Desfazer ficam em um nó estável, que atravessa a releitura da página. `app/templates/core/painel_campo.html:10-14`, `app/templates/core/partials/_supervisores_script.html:140-149`.
- A gravação atual fecha qualquer gaveta aberta, trava a página, faz o POST e relê a página. Distingue falha de gravação e falha somente de releitura. `app/templates/core/partials/_supervisores_script.html:161-218`.
- A porta confere os donos que a tela mostrou. A mudança de um posto pode recusar o lote inteiro. O serviço trava postos e ligações, grava em lote e registra a trilha. `app/core/views_supervisao_campo.py:165-173`, `app/colaboradores/services/estrutura.py:194-245`.
- O arrastar atualmente admite três destinos: linha do supervisor, quadro dele e retorno para Postos. `app/templates/core/partials/_supervisores_script.html:442-492`.

### Endereços antigos

| Endereço | Destino atual e preservação em F2 |
|---|---|
| `?aba=postos` | Quadro Postos. |
| `?aba=supervisores` | Quadro Supervisores. |
| `?aba=historico` | Página com Histórico aberto na gaveta. |
| `?posto=...` ou `?q=...` | Busca de Postos, salvo `q` do Histórico. |
| `?praca=...&estado=...` | Praça e lado inicial, normalizados. |
| `?dia=...&app=1` | Dia solicitado e casca do app. |

Fontes: `app/core/views_painel_campo.py:26-45,89-120`, `app/templates/core/painel_campo.html:23-30`, `app/templates/core/partials/_supervisores_script.html:522-524`.

`/configuracoes/supervisao-campo/` redireciona para `?aba=supervisores`, preservando a casca. Os endereços de dia a dia e PDF continuam válidos. `app/core/views_supervisao_campo.py:101-106`, `app/core/urls.py:45-48`.

Não foi localizado endereço que identifique o supervisor escolhido. Esse estado nasce no navegador. Portanto, nesta cópia, não existe endereço do terceiro quadro que precise de uma conversão adicional. `app/templates/core/partials/_supervisores_script.html:8-26,369-372`.

---

## 2. O que muda, item por item

### (1) Dois quadros na página

**Arquivos:** `app/templates/core/partials/_supervisores_quadros.html:21-87`, `_supervisores_linha.html:2-16`, `_supervisores_script.html:20-136,360-438`.

- Retirar o quadro Postos do supervisor.
- O nome do supervisor e o nome dele em um posto passam a abrir sua gaveta.
- Postos passa a usar duas partições, Sem supervisor e Com supervisor. Todos, busca, praça e Com gente preservam o comportamento de F1.
- Quando houver postos marcados, oferecer os supervisores elegíveis que possam receber pelo menos um daqueles postos.
- Dar conta somente os marcados cujo dono difere do destinatário.
- Tirar conta somente os marcados que têm dono. Independe de haver um supervisor elegível para receber.
- Excluir na linha continua enviando todos os postos para Sem supervisor.
- Preservar + Supervisor, edição e confirmação da conta.

Reaproveitamento de `desenhar`, `preencher`, `praca`, `vistos`, `gravar`, `reler` e do diálogo da casa. `app/templates/core/partials/_supervisores_script.html:29-105,140-218,342-359`.

A regra de ação condicionada ao universo está em `app/docs/LEIS-UI.md:12-29,39-54`.

### (2) Gaveta do supervisor

**Nasce:** rota proposta `GET /gestao-de-campo/supervisor/<pk>/`, nome `core:painel_campo_supervisor`, declarada antes da rota genérica de dia a dia. `app/core/urls.py:45-47`.

A função proposta `supervisor` em `app/core/views_painel_campo.py` deverá reutilizar `postos_com_equipe`, `supervisores`, `ultima_atividade` e `_dia_de`. A nova rota se justifica porque nenhuma leitura atual entrega conjuntamente carga, motivo da conta, postos próprios, candidatos e dia a dia. As leituras existentes estão em `app/core/views_painel_campo.py:106-162`, `app/core/views_supervisao_campo.py:134-153`.

**Retorno:** HTML de um parcial `_supervisor_gaveta.html` com:

1. Nome, conta, motivo quando inelegível, postos e pessoas.
2. Postos próprios por praça, equipe, em turno agora, seleção e Tirar.
3. Dar postos.
4. Dia a dia existente e PDF.
5. Excluir e destino dos postos.

Permissão `gerir_usuarios`, sessão, `never_cache`, somente GET, 403 sem a ação e 404 quando a pessoa não integra mais o universo dos supervisores. Reutilizar a definição do universo de `app/core/views_supervisao_campo.py:69-98`, seguindo a proteção de `app/core/views_supervisao_campo.py:134-144`.

A gaveta é a de `app/templates/core/_drawer_generico.html:12-55`. A última atividade abre a mesma gaveta, posicionada no dia a dia. O Histórico mantém seu fluxo de dia a dia com Voltar ao Histórico. `app/templates/core/partials/_painel_campo_historico.html:34`, `_painel_campo_dia.html:5-12`.

### (3) Dar postos

**Arquivos:** novo `_supervisor_gaveta.html`, `_supervisores_script.html:29-136` e molde comum extraído de `_supervisores_quadros.html:80-86`.

Reutilizar a busca sem acento, o agrupamento por praça e as caixas atuais. Os candidatos se dividem em Sem supervisor e De outro. Os postos já pertencentes ao supervisor ficam na seção dos próprios.

A prévia é atualizada a cada seleção. Mostra a carga inteira resultante, incluindo os postos que não estão no recorte da busca. Para candidatos de outro supervisor, apresentar o dono visto antes da confirmação. A gravação usa `supervisao_campo_por`, com Desfazer pela porta atual. `app/templates/core/partials/_supervisores_script.html:16-105`, `app/core/views_supervisao_campo.py:189-204`.

### (4) Posto e volta

**Arquivo:** `app/templates/colaboradores/partials/_gaveta_posto_script.html:24-29,141-187,222-265`.

Ampliar `abrirPainelPosto` com contexto opcional de retorno. Quando vier da gaveta de A, inserir Voltar para A na gaveta existente. Preservar esse contexto quando o HTML do posto for substituído após gravar ou recusar.

Ao voltar, reler o supervisor. Se houve alteração de posto ou equipe, atualizar a página uma vez pelo mecanismo `postos:mudaram`. Consumir a alteração pendente nesse retorno para evitar outra releitura idêntica ao fechar.

Quem abriu diretamente pelo quadro Postos ou pelo cadastro continua com a abertura atual. Todas as portas de posto e seus contratos permanecem conforme `app/colaboradores/urls.py:37-44`.

### (5) Arrastar

**Arquivo:** `app/templates/core/partials/_supervisores_script.html:442-492`.

Reaproveitar `pego`, `ato`, o destaque `.solta-aqui` e o tratamento de arraste de posto, vários marcados ou praça.

Restringir `ato` ao destino linha de supervisor elegível. Os postos que já são dele saem do pedido. Os demais movimentos são realizados pelos botões da página ou da gaveta.

### (6) Recusa por mudança

**Arquivos:** `_supervisores_script.html:151-218,223-309`, `app/core/views_supervisao_campo.py:249-262`.

A resposta 409 atual contém a mensagem da porta. A gaveta deverá:

- Guardar a fotografia dos IDs, donos e nomes dos postos exibidos.
- Mostrar a recusa dentro da gaveta.
- Reler o estado oficial.
- Comparar fotografia antiga e nova.
- Informar os postos que mudaram.
- Conservar marcados somente os ainda ativos, com o mesmo dono e pertencentes ao recorte.

A mesma comparação vale para a seleção da página durante a releitura.

O motivo da inelegibilidade do supervisor vem de `motivos_para_receber_postos`, já utilizado pela linha e pelo escritor. Sem elegibilidade, a gaveta permite consultar, tirar e excluir conforme os direitos existentes, e a seção Dar não aparece. `app/colaboradores/services/estrutura.py:340-366`, `app/core/views_supervisao_campo.py:89-98`.

### (7) Uma conta só

A mudança fica nas leituras e na apresentação. Os cinco escritores e os serviços de supervisão permanecem intactos. `app/core/views_supervisao_campo.py:189-262`, `app/colaboradores/services/estrutura.py:166-318,340-451`.

A única porta nova proposta é a leitura da gaveta completa.

### Censo L-111

| Elemento atual | Destino em F2 e chamadores |
|---|---|
| Quadro `dele`, `data-titulo-dele`, `data-lista="dele"` | Retirar da página. Consumidos pelo script local e seus testes. `app/templates/core/partials/_supervisores_quadros.html:54-62`, `_supervisores_script.html:45-59`, `app/core/tests/test_smoke_supervisao_campo.py:1090-1099`. |
| `estado.escolhido`, `escolhida`, `escolher`, partição tripla de `repartir` | Retirar. Novo destinatário de Dar pertence à seleção de postos e o supervisor aberto pertence ao contexto da gaveta. `app/templates/core/partials/_supervisores_script.html:8-33,140-145,369-405`. |
| `tr.escolhido` e fundo azul da linha escolhida | Retirar CSS e aplicação da classe. `app/templates/core/partials/_supervisores_quadros.html:16`, `_supervisores_script.html:32`. |
| Destino de Excluir no terceiro quadro | Retirar da página e renderizar no pé da gaveta. `app/templates/core/partials/_supervisores_quadros.html:57-60`, `_supervisores_script.html:116-120,405-406`. |
| Arraste para quadro próprio ou de volta para Postos | Retirar os ramos de `ato`. Preservar `.solta-aqui`, ainda utilizada no destino linha. `app/templates/core/partials/_supervisores_script.html:452-492`. |
| Molde de posto e praça | Extrair para um parcial compartilhado pela página e gaveta. `app/templates/core/partials/_supervisores_quadros.html:80-86`. |
| `_supervisores_pessoas.html`, `quem_pode_ser`, rota `busca` | Preservar. São utilizados por + Supervisor. `app/templates/core/partials/_supervisores_quadros.html:29-43`, `app/core/views_supervisao_campo.py:127-153`. |
| `supervisao_campo_lista` | Preservar. É utilizada pela gaveta do posto. `app/templates/colaboradores/partials/painel_posto.html:10-11`. |
| Atualização da tabela cadastral no script do posto | Preservar. É utilizada pela página de cadastro dos postos. `app/templates/colaboradores/postos.html:61`, `_gaveta_posto_script.html:240-259`. |
| Ramo `data-tabela-postos="refaz"` mencionado em x_4 | Já não existe no script examinado. O ramo restante diferencia o cadastro e a Gestão de campo. `app/templates/colaboradores/partials/_gaveta_posto_script.html:240-265`. |

CSS de aplicação geral, gaveta comum e diálogo da casa continuam com chamadores. Reutilizar `hx-card`, `hx-table`, `hx-btn` e demais componentes existentes. `app/static/css/hasner-ui.css:467-526,712-790,1159`, `app/templates/core/_dialogo.html:153-195`.

Os ramos órfãos saem no mesmo pouso, com lápide e adaptação dos testes que os prendem. O censo deverá ser repetido sobre a árvore da construção antes da remoção. `app/docs/LEIS.md:139`, `app/docs/LAPIDES.md:266-268`.

---

## 3. Matriz de estados da gaveta

Matriz proposta para F2. As bases de cada comportamento estão indicadas abaixo. Sua execução ainda precisa ser provada.

| Ação | Conteúdo e marcações | Foco e página ao fechar |
|---|---|---|
| Abrir pelo nome | Gaveta completa, dia atual, próprios e candidatos desmarcados. | Cabeçalho do supervisor. Volta ao nome que abriu. |
| Abrir pela última atividade | Mesma gaveta, posicionada no dia a dia. | Seção do dia a dia. Volta ao botão de atividade. |
| Abrir pelo supervisor de um posto | Mesmo supervisor, mesmo estado inicial. | Cabeçalho. Volta ao supervisor naquele posto. |
| Marcar/desmarcar posto | Atualiza ações e prévia imediatamente. | A própria caixa continua focada. |
| Marcar/desmarcar praça | Afeta o recorte daquela praça. Seleção parcial fica indicada. | Caixa da praça. |
| Trocar Sem supervisor/De outro | Troca candidatos, elimina marcas que deixaram o recorte. Marcas de próprios independentes. | Controle do lado escolhido. |
| Buscar | Busca cumulativa com o lado. Abre praças dos achados e mantém somente marcas visíveis. | Campo de busca e posição de edição preservados. |
| Dar | Um POST, seguido de releitura. Os novos postos aparecem nos próprios e desaparecem dos candidatos. Marcas consumidas. | Aviso com Desfazer. Página atualizada. |
| Tirar | Um POST para os próprios marcados. Saem dos próprios e passam para Sem supervisor. | Aviso com Desfazer. Página atualizada. |
| Desfazer | Porta atual devolve os postos aos donos anteriores quando possível. | Aviso atualizado, totais relidos. |
| Recusa 409 | Mensagem da porta, nomes dos postos mudados e nova fotografia. Conserva só marcas válidas. | Aviso da recusa dentro da gaveta. Página atualizada. |
| Trocar o dia | Troca exclusivamente a seção de dia a dia, incluindo link PDF. Conserva filtros, marcas, prévia e aviso. | Campo do dia. Página continua mostrando a carga atual. |
| Ir ao posto | Mesmo corpo da gaveta passa a mostrar o posto, com Voltar ao supervisor. Guarda o estado da origem. | Cabeçalho/Voltar. |
| Pôr ou tirar gente no posto | Gaveta do posto segue a resposta atual. Voltar continua disponível depois da operação. | Controle ou aviso da operação. |
| Voltar ao supervisor | Nova leitura completa. Restaura filtros, dia, expansão e marcas ainda válidas. | Nome do posto de origem, se continuar na lista. Caso contrário, cabeçalho. |
| Excluir | Confirma com todos os postos próprios e o destino escolhido. Sucesso fecha a gaveta. Recusa conserva a gaveta e relê. | Quadro Supervisores, porque a linha pode desaparecer. Página sem o supervisor excluído. |
| Fechar no meio da carga | Invalida a abertura e descarta o contexto. | Gatilho original ou quadro correspondente, já existente. |
| Abrir B depois de fechar A | Contexto exclusivamente de B, com sua própria leitura. Nenhuma marca, volta ou resposta de A. | Cabeçalho de B. |
| Fechar durante POST | A operação em andamento conserva seu acompanhamento. O resultado atualiza a página quando chegar. | Foco não é tomado de uma gaveta posteriormente aberta. |

Fontes da matriz:

- A renderização das listas e a recuperação de foco já existem em `app/templates/core/partials/_supervisores_script.html:33-105,223-309`.
- Aviso, trava durante POST e releitura mais recente estão em `app/templates/core/partials/_supervi

[truncado em 20000 de 43873 caracteres]

## 27/12 07:55 · sessao a089af2d98bc · RETRATO-PDF-CORTA-POR-QUE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda de contagem e fechar o caso de origem na sombra, depois abrir o construtor | onde: app/folha/views_retrato.py:482-494

## 1. Conferência do aval

**O aval V2 resolve a divergência D1.** A persistência da emissão auditável é parte da porta utilizada por quatro dos cinco PDFs. A Inteligência tem geração própria, sem essa persistência. `app/relatorios/pdf_base.py:95,164-186` · `app/inteligencia/views.py:640-645`

Há quatro achados que precisam entrar no contrato de construção:

- O PDF do retrato também tem consumidores de teste que exigem diretamente uma célula `str` para Colaborador. A conversão para `Paragraph` exige adaptar a leitura desses dois testes, preservando suas asserções. `app/folha/tests/test_retrato_pdf.py:378-388` · `app/folha/tests/test_gestao_folha.py:733-739`
- A HE não tem largura fixa na base. Sua largura efetiva depende dos dados apresentados. `app/ponto/views.py:855-865`
- A porta do retrato pode atualizar a preferência de empresa da interface. A geração da prova deve ocorrer pela porta da sombra, que também admite o registro auditável. `app/folha/views_retrato.py:151-162,505-519`
- A imagem da sombra precisa considerar também o nome do emissor impresso no rodapé, pois a máscara conserva o `username` de usuários não colaboradores. `bin/sombra_mascara.py:65-78` · `app/relatorios/pdf_base.py:151-156`

A referência de reabertura correta é `app/docs/BACKLOG.md:2213`, onde a obra está arquivada como FEITA. A referência `app/docs/CORTES.md:936` do x_2 aponta para PISTA-PESO-1812-1905.

Conferi a compatibilidade do V2 com escopo literal, RED primeiro, caso de origem, mão única, dossiê, mutantes e pouso. Nenhuma pergunta de lei encontrada. `CLAUDE.md:23-49,162-178` · `.claude/skills/fila-e-dossie/SKILL.md:32-34` · `app/docs/CORTES.md:882,890`

A cópia disponibilizada está no diretório do hash solicitado, sem metadados Git para certificar independentemente o commit. A execução dos testes, a competência do caso de origem e as contagens da produção permanecem [nao verificado]. [nao verificado]

## 2. Censo

Encontrei **14 arquivos de produção com 27 instanciações de `Table`**. Algumas instanciações atendem várias tabelas ou portas. O inventário abaixo contempla também as tabelas auxiliares, mesmo sem texto de cadastro. `app/folha/views_retrato.py:493` · `app/folha/validacao_pdf.py:121,137` · `app/folha/pdf_export.py:219,246,266` · `app/ponto/views.py:865` · `app/folha/retidos_pdf.py:71,106` · `app/escala/proposta_pdf.py:109,139,153` · `app/escala/services/cadastro_realidade.py:1502` · `app/core/relatorio_pdf.py:86` · `app/relatorios/services.py:356` · `app/relatorios/pdf_chamados.py:72,91` · `app/relatorios/pdf_espelho.py:405,427,493,505,715` · `app/relatorios/views.py:1465` · `app/relatorios/furos_pdf.py:70,114` · `app/inteligencia/views.py:577,593`

**Convenções dimensionais**

- H = Helvetica. B = Helvetica-Bold. P = Paragraph. Os corpos e paddings estão em pontos tipográficos. As larguras de coluna estão em mm.
- D = padding padrão do ReportLab, esperado em 6/6 pt na horizontal e 3/3 pt na vertical. A fonte padrão esperada é Helvetica. Os defaults internos da biblioteca são [nao verificado] na cópia. A versão declarada é ReportLab 4.5.0. `app/requirements.txt:28`
- A largura nominal é a da folha menos as margens declaradas. Considerando o padding padrão esperado do frame, a largura disponível para a tabela é mais 4,23 mm menor. Esse padding será confirmado no ambiente de teste. [nao verificado] [nao verificado]

### 2.1. Os cinco PDFs que ENTRAM

| Tabela e porta | Colunas e larguras atuais em mm | Fonte e margem interna | Largura útil nominal | Texto de cadastro e situação atual |
|---|---|---|---:|---|
| Retrato — `folha:retrato_pdf`. `app/folha/urls.py:37` · `app/folha/views_retrato.py:493` | Depende de/Responsável 26; Colaborador 68; Posto 48; Escala 38; Por quê 60; Dias que seguram 24. **264** | H7, cabeçalho B7; P7/9 para escala e motivos detalhados; D | 281 | Nome e posto crus, motivo agregado sem detalhe cru. Escala e motivos detalhados já quebram. `app/folha/views_retrato.py:458-501` |
| Férias — `gerar_pdf_ferias_gestao_bytes`. `app/ferias/urls.py:8` · `app/ferias/views.py:761-779` · `app/relatorios/services.py:356` | Colaborador 45; Posto 32; Aquisitivo 40; Limite conc. 22; Saldo 15; Situação 26. **180** | H7,5/B7,5; D | 281 | Nome cortado em 32 caracteres, posto em 20. O posto inclui a empresa por `__str__`. Ambos são strings cruas após o corte. `app/relatorios/services.py:343-366` · `app/colaboradores/models.py:276-277` |
| Gestão de HE — `gestao_he_pdf`. `app/ponto/urls.py:28` · `app/ponto/views.py:865` | Colaborador; CPF; Posto; Dias; Sem decisão; Min fora; HE lavrada (h); Autorizado (min); Não (min). Todas automáticas | H6,5; TOTAL B6,5; D | 281 | Nome cortado em 34, posto em 20. Aviso de HE lavrada cru. A soma das larguras depende do recorte. `app/ponto/views.py:855-872` |
| Inteligência — Top Faltosos. `app/inteligencia/urls.py:10` · `app/inteligencia/views.py:565-577,614-615` | Nome 90; Empresa 60; Ausências 25. **175** | H8/B8; esquerda 6 pt, direita D, vertical 3/3 pt | 180 | Nome inteiro e razão social inteira, crus |
| Inteligência — Melhores Scores. `app/inteligencia/views.py:622-623` | Nome 90; Empresa 60; Score 25. **175** | Mesmo estilo da tabela anterior | 180 | Nome e razão social crus |
| Inteligência — Férias Vencidas. `app/inteligencia/views.py:630-632` | Nome 90; Empresa 55; Venceu em 30. **175** | Mesmo estilo da tabela anterior | 180 | Nome e razão social crus |
| Histórico de chamados — identificação. `app/relatorios/urls.py:21` · `app/relatorios/views.py:929-1021` · `app/relatorios/pdf_chamados.py:72` | Rótulo 35; Valor 130. **165** | Rótulo B9 azul; valor H9; horizontal D, inferior 2 pt | 281 | Colaborador, matrícula, CPF, empresa e posto. Nome, empresa e posto crus. Posto inclui empresa. `app/relatorios/pdf_chamados.py:60-80` |
| Histórico de chamados — filtros. `app/relatorios/pdf_chamados.py:91` | Rótulo 40; Valor 125. **165** | Rótulo B8 cinza; valor H8; horizontal D, inferior 1 pt | 281 | Nome, matrícula e texto de busca podem entrar nos valores. Strings cruas. `app/relatorios/views.py:995-1006` · `app/relatorios/pdf_chamados.py:84-99` |

A folha de 281 mm úteis nominais é A4 paisagem com margens laterais de 8 mm, nas duas passagens auditáveis. A Inteligência usa A4 retrato com margens de 15 mm. `app/relatorios/pdf_base.py:153-155,180-182` · `app/inteligencia/views.py:551-553`

A violação por invasão depende da largura efetiva do texto em cada emissão. As células identificadas como cruas não impõem quebra automática ao texto comprido. A incidência real permanece [nao verificado].

### 2.2. Destino exclusivo no BACKLOG

O item (4) do `x_1_aval.txt` determina esse destino para o espelho, holerite, PDF do TXT, demais PDFs, gerador comum e tabela de números da Inteligência.

| Tabela e porta | Colunas e larguras em mm | Fonte e padding | Útil nominal | Situação atual |
|---|---|---|---:|---|
| Espelho — título. `app/relatorios/pdf_espelho.py:405` | Título 190; emissão/anomalias 90 | P B9/H6,5; esquerda e vertical 0, direita D | 281 auditável / 273 informacional | Já quebra; até 3 anomalias, cada uma cortada em 40 caracteres. `app/relatorios/pdf_espelho.py:369-406` |
| Espelho — identificação. `app/relatorios/pdf_espelho.py:427` | 62/66/62/90. Colaborador/Matrícula/CPF/Admissão; Empresa/Posto/Escala/Cargo; Convenção mesclada | P H5,5, rótulos B; esquerda e vertical 0, direita D | 281/273 | Nome, posto, empresa, escala e cargo já quebram. Interpolação sem escape; posto inclui empresa. `app/relatorios/pdf_espelho.py:407-435` |
| Espelho — badge. `app/relatorios/pdf_espelho.py:493` | Valor/rótulo 24 | P B7,5/H5; horizontal 2/2, vertical 1,5/1,5 | 281/273 | Já quebra. Sem cadastro |
| Espelho — grade de badges. `app/relatorios/pdf_espelho.py:505` | 26 por badge | Tabelas internas; esquerda 0, direita 2, superior 0, inferior 2 | 281/273 | Largura depende da quantidade de badges. `app/relatorios/pdf_espelho.py:440-509` |
| Espelho — dias. `app/relatorios/pdf_espelho.py:715` | Dia 16; Horário 24; Marcações e Motivo cada `(218−15×N)/2`; N rubricas de 15; Trabalhado 22. **280** | H6/B6, P H5,5; horizontal 3/3, vertical 0,2/0,2 | 281/273 | Horário, marcações e motivo quebram. Motivo cortado em 120 caracteres antes de acrescentar período. `app/relatorios/pdf_espelho.py:681-726,740-745` |
| PDF do TXT — capa. `app/folha/pdf_export.py:219` | Rótulo 55; Valor 115 | H8; D | 180 | Gerado por e nome do arquivo crus. `app/folha/pdf_export.py:205-225` |
| PDF do TXT — rubricas. `app/folha/pdf_export.py:246` | Rubrica 22; Descrição 93; Soma bruta 30; Linhas 25 | H8; D | 180 | Descrição do cadastro de rubricas crua, sem corte. `app/folha/pdf_export.py:79-106,236-251` |
| PDF do TXT — por pessoa. `app/folha/pdf_export.py:266` | Rubrica 22; Descrição 103; Valor 45 | H8; D | 180 | Descrições cruas. Nome da pessoa está em Paragraph fora da tabela. `app/folha/pdf_export.py:257-271` |
| Retidos — alarme. `app/folha/retidos_pdf.py:71` | 186 | P B9; horizontal 6/6, vertical 5/5 | 186 | Já quebra. Sem cadastro. `app/folha/retidos_pdf.py:61-82` |
| Retidos — lista. `app/folha/retidos_pdf.py:106` | Colaborador 58; Código 16; Dias 12; Detalhe 100 | H7,5/B7,5; P H8; horizontal D, vertical 2/2 | 186 | Nome já quebra escapado. Detalhe limitado a 220 caracteres, com tratamento próprio para HE sem decisão. `app/folha/retidos_pdf.py:92-115` |
| Validação do export — valores. `app/folha/validacao_pdf.py:121` | Rubrica TXT 20; Rótulo 62; Valor 28; Referência 76 | H7,5/B7,5; P H7,5; horizontal D, vertical 2/2 | 186 | Rótulo e referência já quebram escapados. Nome fora da tabela. `app/folha/validacao_pdf.py:85-89,108-132` |
| Validação do export — alarme. `app/folha/validacao_pdf.py:137` | 186 | P B9; horizontal 6/6, vertical 5/5 | 186 | Já quebra. Sem cadastro |
| Propostas de escala — tarja de grupo. `app/escala/proposta_pdf.py:109` | 186 | P B9,5; horizontal 6/6, vertical 2/2 | 186 | Já quebra. Sem cadastro |
| Propostas de escala — lista. `app/escala/proposta_pdf.py:139` | Colaborador 34; Escala atual 20; Padrão medido 54; Proposta 30; Por que 48 | H7,5/B7,5; P H7,5 e metadado 6,5; D | 186 | Nome, escala, proposta e motivo já quebram escapados. Cabeçalhos crus. `app/escala/proposta_pdf.py:119-147` |
| Propostas de escala — aviso. `app/escala/proposta_pdf.py:153` | 186 | P B9; esquerda 6, direita D, vertical 5/5 | 186 | Já quebra. Sem cadastro |
| Cadastro × realidade. `app/escala/services/cadastro_realidade.py:1502` | Colaborador 40; Posto 28; Batidas sem marco 30; Vínculo 36; Assinatura 62; Ação 40; Destino 41. **277** | P H7; cabeçalho cru B7,5; D | 277 | Nome, posto, escala, assinatura, ação e destino já quebram. `app/escala/services/cadastro_realidade.py:1464-1507` |
| Furos — calendário. `app/relatorios/furos_pdf.py:70` | Seg a Dom: 7×11,5 | H7/B7; horizontal D, vertical 1,5/1,5 | 186 | Datas e estados. Sem cadastro. `app/relatorios/furos_pdf.py:45-70` |
| Furos — cartões. `app/relatorios/furos_pdf.py:114` | 91/91 | P B8,5; H7/H6,8; padding 5 nos quatro lados | 186 | Nome e posto já quebram, sem escape. Lista até 12 descrições de furos, com contador restante. `app/relatorios/furos_pdf.py:33-44,74-79` |
| Colaboradores — gerador próprio. `app/relatorios/views.py:1465` | Larguras proporcionais, fórmula abaixo | P H6,5/B7; horizontal 3/3, vertical 2/2 | 281 | Todas as células já quebram escapadas. `app/relatorios/views.py:1439-1474` |
| Gerador comum — seleção/entrega de holerites. `app/core/relatorio_pdf.py:86` · `app/holerite/views.py:1014-1048` | Nome; Posto; Escala; Situação; Aviso; Ciência; Assinatura e Autenticidade quando aplicáveis. Automáticas | P H7,5, cabeçalho B; horizontal D, vertical 3/3 | 273 | Todo texto já quebra escapado. QR de 16×16 mm. `app/core/relatorio_pdf.py:75-93,108-112` |
| Gerador comum — Gestão de Campo. `app/core/views_painel_campo.py:151-166` | Hora; Grupo; O que fez. Automáticas | Mesmo estilo do gerador comum | 186 | Frase livre com possível conteúdo de cadastro, já quebra. `app/core/atos_de_gestao.py:621-624` |
| Inteligência — resumo executivo. `app/inteligencia/views.py:593` | Seis colunas de 35. **210** | H9/B9; esquerda 8, direita D, vertical 5/5 | 180 | Rótulos e números. A tabela excede 30 mm da largura nominal. `app/inteligencia/views.py:587-608` |

**Portas adicionais conferidas**

- Espelho avulso, anexos, lote e rescisão. `app/relatorios/urls.py:25,29-35` · `app/relatorios/pdf_espelho.py:767-774,795-812,841` · `app/folha/views_rescisao.py:14,90`
- PDF do TXT, retidos e validação do export. `app/folha/views.py:949-1020`
- Propostas de escala possui gerador testado, mas a antiga porta redireciona para Cadastro × Realidade. `app/escala/views.py:663-672,747-765` · `app/escala/tests/test_detector_proposta.py:143-181`
- Furos. `app/relatorios/views.py:1575,1629-1630`
- Relatório de colaboradores permite selecionar Matrícula, Nome, CPF, Empresa, Posto, Escala, Plataforma, Situação, Admissão e Telefone. Ranking Quem cobrar usa o mesmo gerador com Colaborador, Telefone, Posto, Dias com furo, Furados/devidos, %furo, Último furo, Última batida, Chamados e Folha. `app/relatorios/views.py:1395-1406,1495-1507,1560-1562,1745-1751`
- As larguras desse gerador são `281 × peso_da_coluna / soma_dos_pesos`, com peso entre 4 e 40, obtido do maior comprimento entre o cabeçalho e as primeiras 200 linhas. Não há largura fixa independente da seleção. `app/relatorios/views.py:1440-1453`

A busca complementar por desenho manual, geradores alternativos e concatenação encontrou o rodapé auditável, a legenda e os glifos da célula do espelho, além de operações sobre PDFs já existentes. `app/relatorios/pdf_base.py:65-89` · `app/folha/pdf_export.py:196` · `app/relatorios/pdf_espelho.py:81-170` · `app/holerite/motor.py:47-53,519-530` · `app/holerite/views.py:917-945`

### Linhas de BACKLOG a registrar

- Espelho — motivos truncados, escape de identificação e tabelas de 280 mm no espelho informacional de 273 mm. `app/relatorios/pdf_espelho.py:405,427,681,715,795-797`
- PDF do TXT — descrições de rubricas sem quebra. `app/folha/pdf_export.py:246,266`
- Retidos — corte de detalhe em 220 caracteres. `app/folha/retidos_pdf.py:92-115`
- Propostas, validação, cadastro × realidade, furos, colaboradores e gerador comum — conferir cabeçalhos, dimensões automáticas, padding de frame e escapes restantes. `app/escala/proposta_pdf.py:139` · `app/folha/validacao_pdf.py:121` · `app/escala/services/cadastro_realidade.py:1502` · `app/relatorios/furos_pdf.py:33-44,114` · `app/relatorios/views.py:1465` · `app/core/relatorio_pdf.py:86`
- Inteligência — resumo executivo de 210 mm em folha com 180 mm úteis. `app/inteligencia/views.py:551-553,593`
- Histórico de chamados — cortes de assunto em 120, descrição em 1.500 e mensagem em 1.000 caracteres. `app/relatorios/pdf_chamados.py:119,133,146`

## 3. Pedido de construção

PAPEL: construtor

OBRA: RETRATO-PDF-CORTA-POR-QUE

APETITE: 1 pouso e 2 voltas. Estimativa de 130–200 linhas de produto e 220–350 linhas de testes, sujeita à implementação. [nao verificado] [nao verificado]

BASE: @H@

COPIA: @W@

Base solicitada para esta leitura: `4c39d35902080edc4c76fe3b31244008f16e76a7`. Reconferir a árvore da parte A antes de abrir a construção, pela ordem do aval V2. `app/docs/CORTES.md:2212-2217` · `.claude/skills/raias-e-pouso/SKILL.md:36-49`

CASO-DE-ORIGEM: colNN a identificar na sombra, dia não se aplica, competência a medir, grupo Entram, posto ARCOS DOURADOS MC SOU RIO GRANDE DO SUL ou maior nome de posto presente no grupo conforme o aval → posto inteiro dentro da coluna e Escala legível. Identificador e competência [nao verificado]. `app/folha/views_retrato.py:427-443,482-488` · `CLAUDE.md:46-49`

ARQUIVOS: lista fechada para a construção

- `app/folha/views_retrato.py`
- `app/relatorios/services.py`
- `app/ponto/views.py`
- `app/inteligencia/views.py`
- `app/relatorios/pdf_chamados.py`
- `app/relatorios/pdf_base.py`
- `app/relatorios/views.py` — extração mecânica e reutilização da função de apresentação.
- `app/relatorios/tests/test_pdf_quebra_linha.py` — arquivo novo proposto, concentrando REDs dimensionais dos cinco PDFs.
- `app/folha/tests/test_retrato_pdf.py`
- `app/folha/tests/test_gestao_folha.py`

Testes obrigatórios adicionais, somente execução, `app/folha/tests/test_retrato_pdf_pacote.py` e `app/folha/tests/test_retrato_por_que_por_dia.py`.

Os registros do marco cabem à sessão, incluindo `app/docs/PROMPTS.md`, `app/docs/CORTES.md`, `app/docs/RELATO.md`, `app/docs/BACKLOG.md` e o `logs/RETRATO-PDF-CORTA-POR-QUE/PROXIMO.md`, preservando a história. `CLAUDE.md:322-327` · `.claude/skills/relato-e-pendentes/SKILL.md:15-21` · `app/docs/BACKLOG.md:2213`

leitores:

- Retrato, leitor do recorte real da barra, do cadastro anexado às linhas, dos motivos, LED e contadores. `app/folha/views_retrato.py:427-491`
- Férias, leitora dos períodos aquisitivos, colaborador e posto já carregados. `app/relatorios/services.py:313-353`
- HE, leitora do retrato lavrado e do rótulo da HE, com posto entregue pelo serviço. `app/ponto/views.py:831-882` · `app/ponto/services/gestao_he.py:312-322`
- Inteligência, leitora das consultas de faltosos, scores e férias vencidas. `app/inteligencia/views.py:539-547,614-632`
- Histórico de chamados, leitor da identificação e dos filtros do relatório. `app/relatorios/views.py:993-1015` · `app/relatorios/pdf_chamados.py:60-99`
- Verificador público do registro auditável e consumidor do hash do histórico. `app/chamados/views.py:1290-1327` · `app/relatorios/views.py:1017-1020`
- Gerador existente de relatório de colaboradores, consumidor da função de escape e Paragraph a extrair. `app/relatorios/views.py:1456-1465`

escritores:

- A emissão auditável de Retrato, Férias, HE e Histórico continua com o escritor existente `registrar_emissao_pdf`. `app/relatorios/pdf_base.py:92-104,164-174`
- A preferência de interface da porta do retrato já tem seu escritor. `app/folha/views_retrato.py:151-162`
- A Inteligência entrega os bytes em `HttpResponse` pela porta atual. `app/inteligencia/views.py:640-645`
- Escritores novos de negócio: zero. A apresentação lê as autoridades existentes. `CLAUDE.md:11-28`

decisoes:

- **(1) Retrato.** Fixar larguras na ordem existente em **43, 68, 48, 38, 60, 19 mm**, soma **276 mm**, contra 281 nominais e aproximadamente 276,77 disponíveis no frame [nao verificado]. Depende de ganha 17 mm, dos quais 12 vêm da folga e 5 de Dias que seguram. Colaborador, Posto e Por quê passam à função comum de célula. Escala conserva corpo 7 e leading 9. O cabeçalho Dias que seguram quebra em linhas. `app/folha/views_retrato.py:458-501` · `app/relatorios/pdf_base.py:153-155`
- **(1) Depende de.** Preservar `str` e sua cor por `TEXTCOLOR`. Medir cada segmento separado por `\n`, usando os rótulos reais e a contagem máxima da competência, inclusive o vocabulário da Gestão. A largura proposta deve passar essa prova, inclusive no recorte vazio. `app/folha/retrato_folha.py:239-240,640-646,679-682,1049` · `app/folha/views_retrato.py:489-493`
- **(2) Férias.** Fixar **85, 75, 40, 22, 15, 26 mm**, soma **263 mm**. Colaborador e Posto recebem 83 mm da folga existente. Retirar os cortes 32 e 20. Posto utiliza `p.colaborador.posto.nome`, conservando o valor de ausência. O `select_related` existente fornece o posto. `app/relatorios/services.py:314-315,343-366` · `app/colaboradores/models.py:276-277`
- **(2) Cores de férias.** O estilo de Paragraph recebe a cor da linha já decidida, vermelho `#c0392b` ou âmbar `#b9770e`. Cabeçalho mantém branco e Helvetica-Bold. As células que permanecem simples conservam os estilos da tabela. `app/relatorios/services.py:350-366`
- **(2) HE.** Fixar **65, 29, 46, 12, 22, 20, 32, 25, 25 mm**, soma **276 mm**. Como a base é automática, não existe largura anterior fixa de quem possa ceder espaço. Distribuir espaço entre nome, posto, CPF, contadores e aviso HE conforme essa tabela. Retir

[truncado em 20000 de 39523 caracteres]

## 27/12 07:54 · sessao d7f694e502f9 · HE-DECIDE-SO-DA-EMPRESA-DA-CONTA · leitura · origem=Code

RESUMO: achado | proximo: medir em producao pela autoridade real e fechar a entrada | onde: app/ponto/portas/he.py:197-228

## 1. Já faz ou é produção?

**O defeito está confirmado no código.** A porta humana exige `autorizar_he`, mas aceita um colaborador sem verificar se pertence ao universo que a conta pode acessar. `app/ponto/portas/he.py:194-228`.

### Censo das portas

| Porta | Permissão e busca | Confere empresa da conta? |
|---|---|---|
| Individual | Login, POST, `autorizar_he`. Busca colaborador pelo PK recebido. | Não. `app/ponto/views.py:507-544` |
| Ciência em lote, marcados | `autorizar_he`. Busca pelos PKs enviados e chama a porta individual por dia. | Não. `app/ponto/views.py:554-623`, `app/ponto/portas/he.py:280-294` |
| Ciência em lote, todos | `autorizar_he`. Empresa escolhida pelo filtro global; pessoas e dias do retrato. | Não. `app/ponto/views.py:580-603` |
| Período, prévia | `autorizar_he`. Empresa pelo filtro global, colaborador pelo PK, dias do retrato. Executa o ato em transação posteriormente desfeita. | Não. `app/ponto/views.py:652-719`, `app/ponto/services/autorizacao_he_periodo.py:306-327` |
| Período, confirmação | Mesma permissão e busca. Confere o diferencial apresentado e chama a porta individual por dia. | Não. `app/ponto/views.py:734-778`, `app/ponto/services/autorizacao_he_periodo.py:330-357`, `app/ponto/portas/he.py:642` |
| Desfazer autorização humana | O POST individual ou lote marcado pode trocar `AUTORIZADO` por `NAO`, mantendo ciência e trilha. | Não. `app/ponto/portas/he.py:71-99`, `:194-228` |
| Resolver, individual | Login, gestor, `ver_saude_sistema` e `autorizar_he`. Busca global pelo PK e confere dias/minutos do calendário. | Não. `app/chamados/views_resolver.py:38-41`, `:309-331`, `app/chamados/services/resolver_he.py:139-164` |
| Resolver, ciência em lote | Mesma entrada da Resolver, autorização conferida pela porta individual. | Não. `app/chamados/services/resolver_he.py:101-137` |
| Central | Gestor e `ver_folha` ou `autorizar_he`. Exibe pendências e atalhos. | A gravação é delegada às portas anteriores. `app/chamados/views.py:846-868`, `app/templates/chamados/partials/_he_da_central.html:14-19` |

**API e app.** O ranking de HE e a API de decisão da mensageria são leitores. A justificativa `hora_extra` abre uma justificativa pendente. O WebView autentica a mesma conta Django, alcançando as portas web com as permissões dessa conta. `app/api/views_mensageria.py:1153-1186`, `:1636-1662`, `app/api/views.py:1931-1991`, `:2995-3023`, `app/core/views.py:1241-1275`. Cliente nativo [nao verificado].

**Automatismos.** A recusa de ponta pequena e sua revogação são atos do sistema, governados pelo limite cadastrado na empresa. A revogação já recusa decisões de origem administrativa. `app/ponto/portas/he.py:345-348`, `:409-412`, `:520-546`.

### Autoridade real

`get_colaboradores_visiveis(user)` é o juiz existente do universo da conta. Resolve:

- Perfis administrativos amplos, com acesso a todos.
- Supervisão, pelas empresas dos setores ativos vinculados à conta.
- Supervisão de posto e gestão regional, pelos postos visíveis.
- Colaborador, somente a própria pessoa.

`app/colaboradores/mixins.py:200-265`.

Consumidores desse juiz incluem:

- Rescisão e gestão da folha — `app/folha/views_rescisao.py:30-109`, `app/folha/views_gestao.py:86`.
- Troca de plantão — `app/ponto/views_troca_de_plantao.py:49`.
- Resolver de chamados — `app/chamados/services/resolver_caso.py:229`.
- Cadastro, escala e par relâmpago — `app/colaboradores/views.py:3247`, `app/escala/views.py:770`, `app/ponto/services/par_relampago_na_lista.py:434`.

**O alcance do achado é maior que o POST manual descrito no anexo.** A própria Gestão de HE usa `empresas_visiveis()`, que filtra empresas ativas e exclui as de diagnóstico, sem receber a conta. A Central usa o mesmo universo global. Portanto, o código também permite oferecer na tela empresas fora do recorte da conta. `app/colaboradores/queries.py:78-87`, `app/ponto/views.py:927-947`, `app/chamados/views.py:846-858`.

## 2. Quanto afeta?

| Medida de produção | Resultado |
|---|---|
| Contas ativas com `autorizar_he` | [nao verificado] |
| Dessas, contas com recorte de empresa | [nao verificado] |
| Decisões fora desse recorte nos últimos 90 dias | [nao verificado] |
| Colaboradores e dias atingidos | [nao verificado] |

### Sonda proposta

A decisão guarda o último estado por colaborador e dia. A trilha permite contar também as trocas de decisão, embora sua gravação seja best-effort. Por isso, a sonda mede atos auditados e linhas atuais separadamente, usando a visibilidade atual da conta e da pessoa. `app/ponto/models.py:1342-1369`, `:1406-1409`, `app/ponto/portas/he.py:75-105`.

Roteiro para `bin/sonda_leitura.sh`, sem execução nesta leitura. [nao verificado]

```python
from collections import Counter
from datetime import timedelta

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.mixins import get_colaboradores_visiveis, tem_acao
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from ponto.models import DecisaoHE

cont = Counter(dict.fromkeys((
    "contas_ativas_autorizar_he",
    "contas_com_recorte_empresa",
    "atos_90d_auditados",
    "atos_90d_fora_empresa",
    "atos_90d_fora_pessoa",
    "autorizacoes_90d_fora_empresa",
    "atos_90d_sem_vinculo",
    "linhas_atuais_90d",
    "linhas_atuais_90d_fora_empresa",
    "linhas_atuais_90d_sem_autor",
), 0))

erros = 0
colabs = set()
dias = set()
cache = {}

def visibilidade(user):
    if user.pk not in cache:
        pares = list(get_colaboradores_visiveis(user)
                     .values_list("pk", "empresa_id"))
        cache[user.pk] = (
            {pk for pk, _ in pares},
            {empresa for _, empresa in pares},
        )
    return cache[user.pk]

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()
        inicio = agora - timedelta(days=90)
        universo = set(Colaborador.objects.values_list(
            "empresa_id", flat=True).distinct())

        for user in get_user_model().objects.filter(
                is_active=True).iterator():
            if tem_acao(user, "autorizar_he"):
                cont["contas_ativas_autorizar_he"] += 1
                _, empresas = visibilidade(user)
                if universo - empresas:
                    cont["contas_com_recorte_empresa"] += 1

        atos = LogAuditoria.objects.filter(
            modelo="DecisaoHE",
            acao="decidir_he",
            criado_em__gte=inicio,
            criado_em__lte=agora,
        )

        alvos = {
            pk: (pessoa, empresa, dia)
            for pk, pessoa, empresa, dia in
            DecisaoHE.objects.filter(
                pk__in=atos.values("objeto_id")
            ).values_list(
                "pk", "colaborador_id",
                "colaborador__empresa_id", "data")
        }

        for ato in atos.select_related("usuario").iterator():
            cont["atos_90d_auditados"] += 1
            alvo = alvos.get(ato.objeto_id)
            if alvo is None or ato.usuario_id is None:
                cont["atos_90d_sem_vinculo"] += 1
                erros += 1
                continue

            pessoa, empresa, dia = alvo
            pessoas, empresas = visibilidade(ato.usuario)

            if pessoa not in pessoas:
                cont["atos_90d_fora_pessoa"] += 1

            if empresa not in empresas:
                cont["atos_90d_fora_empresa"] += 1
                colabs.add(pessoa)
                dias.add((pessoa, dia))
                if (ato.valor_depois or {}).get("estado") == "autorizado":
                    cont["autorizacoes_90d_fora_empresa"] += 1

        linhas = DecisaoHE.objects.filter(
            origem=DecisaoHE.ORIGEM_ADMIN,
            atualizada_em__gte=inicio,
            atualizada_em__lte=agora,
        ).select_related("decidida_por", "colaborador")

        for linha in linhas.iterator():
            cont["linhas_atuais_90d"] += 1
            if linha.decidida_por_id is None:
                cont["linhas_atuais_90d_sem_autor"] += 1
                erros += 1
                continue
            _, empresas = visibilidade(linha.decidida_por)
            if linha.colaborador.empresa_id not in empresas:
                cont["linhas_atuais_90d_fora_empresa"] += 1

except Exception:
    erros += 1

finally:
    for chave, valor in sorted(cont.items()):
        print(f"{chave}={valor}")
    print(f"colabs_fora_empresa={len(colabs)}")
    print(f"colab_dias_fora_empresa={len(dias)}")
    print(f"CONCLUIU erros={erros}")
```

A comparação de empresas usa a projeção do juiz real sobre o universo cadastrado de pessoas. A contagem por pessoa identifica também restrições dentro da mesma empresa, como as de posto. `app/colaboradores/mixins.py:238-265`.

O recorte vigente na data histórica do ato, eventuais mudanças de empresa do colaborador e a completude da auditoria permanecem [nao verificado].

## 3. Cabe em saída que já existe?

**Sim, como validação na porta humana existente.** O lugar natural é `decidir_he`, junto da conferência de `autorizar_he`, antes da trava e da idempotência. Todos os escritores humanos identificados convergem nela. `app/ponto/portas/he.py:194-228`, `:285`, `:642`, `app/chamados/services/resolver_he.py:163`.

O período precisa chamar a mesma validação antes de `_medir`, pois a prévia mede e devolve dados da pessoa mesmo quando posteriormente desfaz o ensaio. `app/ponto/services/autorizacao_he_periodo.py:262-289`, `:306-327`.

Estimativa de intervenção [nao verificado]:

| Arquivo | Alteração proposta | Linhas |
|---|---|---:|
| `app/ponto/portas/he.py` | Guarda comum de escopo humano | 6–9 |
| `app/ponto/services/autorizacao_he_periodo.py` | Reutilizar guarda antes da medição | 2–3 |
| **Total produtivo** | | **8–12** |

O escritor `_gravar` já separa a política administrativa da política automática, preservando um único lugar de escrita. `app/ponto/portas/he.py:44-57`.

**Mão única:** há alteração em `ponto/`, sujeita ao rito correspondente. `CLAUDE.md:163-178`.

Uma lista ao DP ou um aviso pode comunicar o problema, mas a gravação continuaria possível pela porta atual. `app/ponto/portas/he.py:197-228`.

## 4. Depende de juiz em obra?

| Obra viva | Encaixe encontrado |
|---|---|
| CENTRAL-DE-ACAO-LISTA | Usa as portas atuais. O contrato proíbe regra nova de HE e permite em `ponto/` somente aviso sem mudar veredito, trava ou retorno. `app/docs/CORTES.md:2156`, `:2476`, `:2481` |
| FOLHA-GESTAO-ETAPA-2, B | Trata do TXT de rescisão e preserva a regra atual da HE. Proíbe alteração em `ponto/`. `app/docs/CORTES.md:2213-2216` |
| PILHA-DA-BATIDA-RECALCULO-INLINE | Altera o momento do cálculo e sua execução em fila. Compartilha a raia de `ponto/`. `app/docs/BACKLOG.md:826`, `app/docs/CORTES.md:2217-2219` |
| ESCOPO-POR-BASE | É a mais próxima. A fatia 1 abrange 12 portas de escala e IA. A fatia 2 estabelece que a conta limitada do supervisor de posto “so le a escala dos postos dele”. `app/docs/CORTES.md:2379-2385`, `:2417` |

Nenhum desses contratos traz a regra de conferência de empresa nas decisões humanas de HE. Pelos contratos disponíveis, não há dona que absorva obrigatoriamente esta fatia. `CLAUDE.md:273-276`, `app/docs/CORTES.md:2156`, `:2213-2219`, `:2379-2385`, `:2417`.

## 5. Apetite e RED

**Teto proposto: uma fatia, duas voltas no máximo**, reutilizando a autoridade de visibilidade existente e a porta humana de HE. Estimativa [nao verificado].

Fixture comum aos REDs: conta com `autorizar_he` e supervisão da empresa A, pessoa da empresa B, dados válidos. Proposta de testes ainda não executados [nao verificado]. [nao verificado]

| Porta | RED esperado | Referência |
|---|---|---|
| Individual | Recusar autorização, ciência e repetição de decisão alheia. | `app/ponto/portas/he.py:194-228` |
| Desfazer | Recusar `NAO` sobre autorização alheia já gravada. | `app/ponto/portas/he.py:71-87` |
| Lote marcado | Aceitar os itens permitidos e recusar os alheios, com erro explícito. | `app/ponto/portas/he.py:280-294` |
| Lote todos | Recusar os dias da empresa alheia. | `app/ponto/views.py:580-623` |
| Prévia por período | Recusar antes da medição. | `app/ponto/services/autorizacao_he_periodo.py:262-289` |
| Confirmação por período | Recusar mesmo com diferencial válido. | `app/ponto/services/autorizacao_he_periodo.py:330-357` |
| Resolver | Recusar autorização individual, ciência individual e ciência em lote. | `app/chamados/services/resolver_he.py:101-164` |
| Central e WebView | Exercitar as mesmas recusas pelas portas de destino. | `app/chamados/views.py:861-868`, `app/core/views.py:1241-1275` |

Em todos os casos recusados, verificar ausência de alteração da decisão, trilha de decisão e relavratura. Em regressão, exercitar empresa permitida, conta de alcance global, recusa automática e revogação automática. `app/ponto/portas/he.py:94-105`, `:228-250`, `:409-412`, `:520-551`.

## 6. Risco

Os perfis administrativos amplos já possuem alcance global pelo juiz. A supervisão depende das empresas dos setores vinculados à conta. `app/colaboradores/mixins.py:248-257`.

- Escritório ou fiscal que decide deliberadamente fora do seu recorte — [nao verificado].
- Supervisor autorizado pelo cliente a atender outra empresa sem o vínculo cadastrado — [nao verificado].
- Dinheiro incorreto já exportado por essas decisões — [nao verificado].

**Texto proposto para a recusa** [nao verificado]:

> Sua conta não tem acesso à empresa desta pessoa para decidir hora extra. Peça a um gestor autorizado dessa empresa para concluir a decisão ou solicite a revisão do seu acesso.

## Veredito

**Candidata a obra própria de uma fatia, pela validação na porta existente**, com abertura pendente da sonda de produção, da conferência dos usos deliberados e da medida de colaboradores, dias e dinheiro já exportado exigida pela ENTRADA-DE-OBRA. `CLAUDE.md:255-282`.

## 27/12 07:52 · sessao 94fc5dfc0dca · - · - · origem=Ronald (tmux)

- **Resolver:** exige login, gestor e `ver_saude_sistema`; individual exige `autorizar_he`, lote ciência chega à mesma permissão pela porta. Busca colaborador por PK sem recorte da conta. O calendário usa empresas globalmente visíveis e rejeita dias ausentes do retrato, mas não aplica a visibilidade por usuário. `app/chamados/views_resolver.py:38-41,309-331`; `app/chamados/services/resolver_he.py:20-34,91-168`; `app/chamados/views.py:42-45,846-858`.
- **Central:** somente leitura e atalhos à Gestão HE. `app/chamados/views.py:861-868`; `app/templates/chamados/partials/_he_da_central.html:14-19`.
- **API/app:** ranking GET, mensageria decidir apenas lista e espelho v2 lê o próprio colaborador. Justificativa `hora_extra` grava justificativa pendente, sem decisão HE. WebView autentica a mesma conta Django e pode acessar as mesmas portas web. `app/api/views_mensageria.py:1153-1186,1636-1662`; `app/api/views.py:1326-1355,1931-1959,1991,2995-3023`; `app/ponto/services/justificativa.py:126-180`; `app/core/views.py:1241-1275`. Cliente nativo [nao verificado].
- **Desfazer:** POST avulso `nao` substitui autorização existente; não há rota de revogação humana específica no inventário de HE. `app/ponto/urls.py:17-28`; `app/ponto/portas/he.py:194-228`.
- **Automatismos:** recusa da ponta pequena e revogação da recusa do sistema independem de conta. A revogação recusa decisões administrativas. `app/ponto/portas/he.py:345-348,409-412,461-551`; `app/ponto/services/he_pendente_lavrado.py:186-220`.
- **Autoridade:** `get_colaboradores_visiveis(user)` resolve o recorte efetivo da conta. `empresas_visiveis()` é filtro global de UI. `app/colaboradores/mixins.py:200-266`; `app/colaboradores/queries.py:78-87`.
- **Encaixe:** guarda em `decidir_he` antes da trava e escrita, preservando a separação da política humana e automática. `_gravar` centraliza criação/troca e `_marcar_revogada` centraliza revogação. `app/ponto/portas/he.py:44-99,194-228,415-459`.

RED proposto para cada porta humana: usuário autorizado, alvo fora do escopo, dados válidos, nenhuma decisão/trilha/recalculo alterado; caso autorizado dentro do escopo permanece funcional. Resolver deve cobrir os três atos, e WebView deve exercitar a sessão autenticada pela ponte. Os automatismos devem permanecer operantes sem conta. Referências das portas acima.

## 27/12 07:52 · sessao e195fab74b96 · - · - · origem=Ronald (tmux)

**Achado confirmado na porta humana de HE.** `decidir_he` exige `autorizar_he`, recebe o colaborador buscado por PK e grava sem consultar seu escopo. A guarda comum cabe nessa função, antes da trava e da idempotência. `app/ponto/views.py:535-542`, `app/ponto/portas/he.py:191-228`.

- Ciência individual e lote marcado passam pela mesma porta. `app/ponto/portas/he.py:280-294`.
- Ciência de todos os dias e autorização por período verificam somente as empresas da UI, que são globais, ativas e excluem diagnóstico. A conta não participa dessa consulta. `app/ponto/views.py:584-603`, `app/ponto/views.py:652-676`, `app/colaboradores/queries.py:78-87`.
- A Gestão de HE também usa esse filtro global. O recorte efetivo da conta está em `get_colaboradores_visiveis(user)`. `app/ponto/views.py:927-947`, `app/colaboradores/mixins.py:238-265`.
- Não há rota específica para desfazer HE. O POST direto permite trocar uma autorização por `NAO`, inclusive no lote marcado. `app/ponto/urls.py:17-28`, `app/ponto/portas/he.py:194-228`.
- A revogação automática é exclusiva das recusas do sistema, sem usuário decisor. `app/ponto/portas/he.py:344-346`, `app/ponto/portas/he.py:520-546`.
- O período precisa consultar a mesma guarda antes da medição, pois a prévia executa o ato e o desfaz, mas ainda devolve os valores medidos. `app/ponto/services/autorizacao_he_periodo.py:262-289`, `app/ponto/services/autorizacao_he_periodo.py:306-327`.

Teto estimado de 8–12 linhas produtivas em `ponto/portas/he.py` e `ponto/services/autorizacao_he_periodo.py`, com REDs por porta e pela preservação do automatismo [nao verificado].

## 27/12 07:52 · sessao 5868e0af9aa7 · - · - · origem=Ronald (tmux)

- **CENTRAL-DE-ACAO-LISTA:** viva, mas sua regra é preservar as decisões das portas atuais. A projeção pode acrescentar aviso em `ponto/` sem mudar veredito, trava ou retorno. Não absorve esta correção. `app/docs/BACKLOG.md:3053`, `app/docs/CORTES.md:2156`, `:2476`, `:2481`, `:2506`.
- **FOLHA-GESTAO-ETAPA-2, parte B:** trata da emissão do TXT de rescisão. A HE sem decisão permanece fora do pagamento. O contrato proíbe tocar `ponto/`. `app/docs/CORTES.md:2213-2214`, `:2216`.
- **PILHA-DA-BATIDA-RECALCULO-INLINE:** muda o momento de calcular, com o juiz `conta_pendente`. Não estabelece autorização de empresa para HE. `app/docs/BACKLOG.md:826`, `app/docs/CORTES.md:2217`.
- **ESCOPO-POR-BASE:** fatia 1 cobre 12 portas de escala e IA. Fatia 2 cria perfil restrito aos postos, preservando a visão das contas atuais. Seu contrato diz que a conta limitada “so le a escala dos postos dele”. Não inclui decisões de HE. `app/docs/CORTES.md:2379-2385`, `:2417`.

Nenhuma dessas quatro obras contém a mesma regra no contrato disponível. A classificação proposta é uma fatia própria, condicionada à medição da entrada. Alterar `ponto/` exige mão única. `CLAUDE.md:163-178`, `:255-282`.

Uso deliberado da decisão fora da empresa e impacto produtivo [nao verificado].

## 27/12 07:51 · sessao d1413df81a67 · - · - · origem=Ronald (tmux)

### Interface atual

- Página única com aviso estável, barra, três quadros e os controladores instalados uma vez. Os quadros são Supervisores, Postos do supervisor escolhido e Postos. (`app/templates/core/painel_campo.html:6-30`, `app/templates/core/partials/_supervisores_quadros.html:21-87`)
- Nome escolhe supervisor, última atividade abre o dia a dia, conta exige confirmação e Excluir na linha manda postos para Sem supervisor. (`app/templates/core/partials/_supervisores_linha.html:2-16`, `app/templates/core/partials/_supervisores_script.html:369-407`)
- A página guarda lado, praça, Com gente, marcações e expansões. Refaz os postos preservando foco, restringe marcações ao universo visível e agrega a equipe de cada praça. (`app/templates/core/partials/_supervisores_script.html:8-105`)
- O aviso preserva Desfazer e distingue recusa, resultado incerto e gravação concluída cuja releitura falhou. Excluir usa o universo integral de postos, inclusive quando existe filtro. (`app/templates/core/partials/_supervisores_script.html:140-218,342-359`)
- O arrastar aceita atualmente linha, quadro escolhido e retorno a Postos. (`app/templates/core/partials/_supervisores_script.html:442-492`)
- A gaveta comum invalida abertura anterior por número de geração, conserva largura limitada à janela e trata Esc. A troca de dia atual substitui seu corpo inteiro. (`app/templates/core/_drawer_generico.html:4,12-55,88-101`, `app/templates/core/partials/_painel_campo_dia.html:8-12`)

### Decisões propostas

- Extrair os moldes de posto e praça para um partial compartilhado, reutilizar renderização de listas e soma dos dados de equipe já lidos. F2 deverá preservar as duas partições da página independentemente da gaveta. (`app/templates/core/partials/_supervisores_quadros.html:80-87`, `app/templates/core/partials/_supervisores_script.html:20-105`)
- Na gaveta, aplicar estado por supervisor e geração. Na gravação, conservar fotografia PK/dono, refazer as duas leituras e devolver o foco ao aviso. No 409, retirar apenas as marcas dos postos inativos ou cujo dono mudou. Trocar dia deve substituir somente a seção correspondente. (`app/templates/core/partials/_supervisores_script.html:140-218,342-359`, `app/templates/core/_drawer_generico.html:12-55`, `app/templates/core/partials/_painel_campo_dia.html:3-35`)
- A volta do posto exige contexto opcional, com botão restaurado nos caminhos que substituem o corpo após gravação, recusa ou Desfazer. Voltar precisa descarregar a atualização pendente da página sem depender do evento de fechamento. (`app/templates/colaboradores/partials/_gaveta_posto_script.html:23-29,141-237,240-265`)
- O nome do posto continua condicionado às duas permissões da gaveta. (`app/core/tests/test_painel_campo_postos.py:189-197`)

### Censo L-111

Saem estado `escolhido`, `escolhida`, `escolher`, partição `dele`, título e controles do quadro extinto, destino da página, CSS `tr.escolhido` e caminhos do arrastar destinados aos quadros extintos. Seus consumidores estão restritos ao template, seu script e aos testes da tela. (`app/templates/core/partials/_supervisores_quadros.html:16,54-62`, `app/templates/core/partials/_supervisores_script.html:8-62,108-136,223-258,369-407,452-466`, `app/core/tests/test_smoke_supervisao_campo.py:67-68,193-245,273-379,689,723-724,989-1052,1090-1098,1205`)

Permanecem busca de pessoas e `_supervisores_pessoas.html`, pois atendem + Supervisor. Permanecem o CSS `solta-aqui`, moldes, diálogo, lista de supervisores e script da gaveta cadastral. (`app/templates/core/partials/_supervisores_quadros.html:15,29-45`, `app/core/views_supervisao_campo.py:153`, `app/templates/core/partials/_supervisores_script.html:325-337,469-492`, `app/templates/colaboradores/partials/painel_posto.html:10-12`, `app/templates/colaboradores/postos.html:61`)

O ramo `data-tabela-postos="refaz"` já está ausente. O ramo atual que verifica `data-tabela-postos` tem consumidor cadastral e a alternativa emite o evento consumido pela Gestão de campo. (`app/templates/colaboradores/partials/_gaveta_posto_script.html:240-265`, `app/templates/colaboradores/partials/_postos_tabela.html:12-14`, `app/templates/core/partials/_supervisores_script.html:494-503`)

### Estimativas

Tamanho final [nao verificado].

| Arquivo | Adições/remoções propostas |
|---|---:|
| `app/templates/core/painel_campo.html:11-22` | +5/−2 |
| `app/templates/core/partials/_supervisores_quadros.html:16-87` | +14/−29 |
| `app/templates/core/partials/_supervisores_linha.html:2-3` | +2/−2 |
| Novo `_supervisores_moldes_postos.html`, extraído de `_supervisores_quadros.html:80-87` | +8 |
| Novo `_supervisor_gaveta.html`, apoiado em `_supervisores_quadros.html:54-87` | +45 a 65 |
| `app/templates/core/partials/_painel_campo_dia.html:3-14` | +5/−2 |
| `app/templates/core/partials/_supervisores_script.html:8-520` | +230 a 270/−100 a 140 |
| `app/templates/colaboradores/partials/_gaveta_posto_script.html:23-29,141-265` | +20 a 35/−3 a 8 |
| `app/core/tests/test_smoke_supervisao_campo.py:539-1286` | +220/−180 a 220 |
| `app/core/tests/test_smoke_painel_campo.py:103-109` | +10/−6 |
| `app/core/tests/test_smoke_gaveta_do_posto.py:100-101,227-276` | +15/−4 |
| `app/core/tests/test_painel_campo_postos.py:189-239` | +10/−4 |

O teste Chromium existente executa HTML e JavaScript reais com respostas provenientes das views e verifica a sequência de pedidos. A prova literal apenas com mouse e apenas com teclado exige atenção adicional, pois hoje os roteiros usam `.click()` e eventos sintéticos. O driver CDP existente pode receber uma extensão optativa ou os percursos podem ser executados em navegador real pelo construtor. (`app/core/tests/test_smoke_supervisao_campo.py:466-525,807-839,979-1052`, `app/core/tests/test_smoke_chromium.py:131-182`)

O teste de ponto usa a página apenas como casca, portanto há caminho para preservá-lo sem alteração. (`app/ponto/tests/test_o10d_troca_no_navegador.py:235`)

## 27/12 07:50 · sessao f2a98c6e61cb · - · - · origem=Ronald (tmux)

**Provas e consumidores**

- Os dois testes obrigatórios já leem `str` e `Paragraph` com `getPlainText`, identificando a tabela pelo cabeçalho. Podem permanecer intactos. `app/folha/tests/test_retrato_pdf_pacote.py:102-119,175-181`, `app/folha/tests/test_retrato_por_que_por_dia.py:157-162,278-294`.
- Há dois testes adicionais que exigem adaptação da leitura para `Paragraph`, conservando as comparações exatas de nomes, recortes e quantidades. `app/folha/tests/test_retrato_pdf.py:382-400`, `app/folha/tests/test_gestao_folha.py:719-744`.
- A célula Depende de permanece texto simples, inclusive pelo contrato já testado com dois donos. `app/folha/tests/test_retrato_porta_pelo_motivo.py:445-467`.
- A base já tem consumidores de PDF real com `pdfplumber` e inspeção de caracteres, permitindo prova dimensional sem instalar pacote. `app/requirements.txt:22-23`, `app/ponto/tests/test_glifo_saida.py:70-73`.
- Para medir o desenho, instrumentar as chamadas reais de desenho da célula e registrar a caixa interna fornecida ao renderizador, associando cada trecho desenhado à sua célula de origem. Comparar os limites reais dos caracteres com a caixa interna, em ambas as passagens auditáveis. As APIs de instrumentação específicas precisam de confirmação na versão instalada. [nao verificado]
- É necessário também provar integridade textual, particularmente em férias e HE, cujos cortes atuais podem ocultar o defeito dimensional. `app/relatorios/services.py:343-356`, `app/ponto/views.py:858-872`.

**Caso de origem**

Usar `SOMBRA_ARVORE=<copia>/app bin/sombra.sh --rodar <script.py>`, pela porta que obtém a trava, seleciona o banco sombra e executa no tenant `juliani`. `bin/sombra.sh:182-193,612-628`. O banco e host estão fixados e o e-mail desativado. `app/config/settings/sombra.py:47-60`.

Criar o request para `folha.views_retrato.retrato_pdf`, com ator autorizado, empresa, mês, ano e `f=entram`. Identificar o posto no resultado de `_recorte_da_barra`, usando o posto efetivo que `_cadastro` entrega. Selecionar o maior nome de posto desse mesmo grupo quando necessário. Gerar o papel pela função real. `app/folha/views_retrato.py:96-123,132-255,375-519`, `app/folha/retrato_folha.py:704-708,716-742`.

A competência concreta e a presença do posto são [nao verificado].

Converter os bytes pela biblioteca `pdfplumber`, declarada com Pillow no projeto. A operação sugerida é `page.to_image(resolution=150).save(...)`, cuja execução no ambiente permanece [nao verificado]. `app/requirements.txt:20-23`.

Conservar a máscara `COLABORADOR %05d`; posto e empresa são estabelecimentos/PJ isentos. Conferir também o username do emissor antes de publicar a imagem, pois o rodapé o imprime e outros usuários da sombra conservam seu username. `bin/sombra_mascara.py:65-78`, `bin/sombra_regras_pessoais.py:191-198`, `app/relatorios/pdf_base.py:151-156`, `CLAUDE.md:159`.

**Riscos**

- A emissão cria novo registro com SHA-256 da primeira passagem e imprime o hash na segunda. O hash é único e o histórico usa seu prefixo no nome do arquivo. `app/relatorios/pdf_base.py:159-186`, `app/relatorios/models.py:33-37`, `app/relatorios/views.py:1017-1019`.
- A porta pública consulta o hash inteiro ou seu prefixo. `app/chamados/views.py:1290-1327`.
- Conservar os selos de férias, HE, histórico e retrato, inclusive contagem, filtros, competência, carimbos, IDs e registro. `app/relatorios/test_pdf_ferias.py:21-31`, `app/ponto/tests/test_tela_gestao_he_filtros.py:273-304`, `app/ponto/tests/test_k8_tela_abre_na_competencia.py:141-148`, `app/ponto/tests/test_tela_gestao_he.py:132-159`, `app/relatorios/tests_pdf_chamados.py:45-94`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:64-69,83,97`, `app/folha/tests/test_retrato_pdf.py:93-169`.
- Envio automático dos cinco PDFs por e-mail e consumidores externos [nao verificado]. 

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste, banco ou emissão foi executado. [nao verificado]

## 27/12 07:50 · sessao 593c2e44f8e8 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs e mutantes | onde: app/core/tests/test_selo_smoke_processo.py:2553

## Decisões entregues

- **E-1** — O122 mantém o nó pendente até `registra`, preservando a recarga, pedidos inesperados e a espera de 50 ms. `app/escala/tests/test_o122_etapa2_clique.py:31,61,115,128`.
- **E-2** — Folga publica um JSON após a última etapa agendada e preserva as assinaturas de `clica` e `repete`. `app/escala/tests/test_smoke_clique_folga_calendario.py:53,97,210,232`.
- **E-3** — Wizard aguarda o preview inicial e, nos gestos que geram outro preview, o envio subsequente do HTMX. `app/escala/tests/test_smoke_clique_wizard_preview.py:58,66,71`.
- **E-4** — Observação de 500 ms nos cenários de ausência de envio e zero nos demais. `app/escala/tests/test_o122_etapa2_clique.py:187`, `app/escala/tests/test_smoke_clique_folga_calendario.py:215`, `app/escala/tests/test_smoke_clique_wizard_preview.py:132`.
- **E-5** — O selo resolve a chamada ao helper e o executável do comando, incluindo atribuições e apelidos. `app/core/tests/test_selo_smoke_processo.py:472,479,1362`.
- **E-6** — A acusação orienta o uso de `abre_por_veredito`. `app/core/tests/test_selo_smoke_processo.py:2556`.
- **E-7** — O limite da fiscalização de JavaScript está documentado. `app/core/tests/test_selo_smoke_processo.py:2`.

## Composição do resultado da folga

| Campo | Conteúdo |
|---|---|
| `post` | POST serializado ou marcador de ausência |
| `modal` | Primeiro modal, incluindo texto, linhas e botões, ou `null` |
| `modal2` | Texto do segundo modal ou `null` |
| `visiveis` | Lista dos tamanhos das grades visíveis |

A composição ocorre em `app/escala/tests/test_smoke_clique_folga_calendario.py:53` e a conversão para a tupla original em `:219`.

## REDs

| RED | Motivo esperado na BASE |
|---|---|
| R1 | O helper admite o comando próprio com `--dump-dom`. A nova asserção exige acusação na linha 3. `app/core/tests/test_selo_smoke_processo.py:2558`. |
| R2 | A BASE admite as quatro variantes. O teste exige acusações nas linhas 4, 6, 7 e 8. `app/core/tests/test_selo_smoke_processo.py:2566`. |
| R3 | Contraprovas esperadas verdes para driver, dublês e Node sem navegador. `app/core/tests/test_selo_smoke_processo.py:2579`. |
| R4 | O censo novo da cópia devolveu `[]`. `app/core/tests/test_selo_smoke_processo.py:1584`. |

A leitura AST de cada fonte antiga pelo selo novo produziu estas acusações:

- `app/escala/tests/test_o122_etapa2_clique.py:183` (BASE).
- `app/escala/tests/test_smoke_clique_folga_calendario.py:197` (BASE).
- `app/escala/tests/test_smoke_clique_wizard_preview.py:114` (BASE).

O teste adicional da folga exige a captura do envio tardio dentro da observação e a medição do segundo modal. Na BASE, o orçamento virtual permite capturar também o envio posterior à janela, contrariando a asserção. `app/escala/tests/test_smoke_clique_folga_calendario.py:408-421` [nao verificado].

## Mutantes para o Code

**M1 — Selo fiscaliza somente `--dump-dom`.** `app/core/tests/test_selo_smoke_processo.py:1366`.

Antes

```python
if _chromium_proprio(comando, escopos, exportacoes):
```

Depois

```python
if _chromium_proprio(comando, escopos, exportacoes) and any(
    isinstance(no, ast.Constant) and no.value == '--dump-dom'
    for no in ast.walk(_destino_do_comando(comando, escopos)[0])
):
```

Teste esperado — `test_acusa_chromium_sem_dump_por_variavel_e_apelido`, linha 2566. [nao verificado]

**M2 — Ignora comando em variável.** `app/core/tests/test_selo_smoke_processo.py:480`.

Antes

```python
comando, escopos = _destino_do_comando(comando, escopos)
```

Depois

```python
comando = comando
```

Teste esperado — `test_acusa_chromium_sem_dump_por_variavel_e_apelido`, linha 2566. [nao verificado]

**M3 — Ignora apelidos do helper.** `app/core/tests/test_selo_smoke_processo.py:1362`.

Antes

```python
if PORTA_CHROMIUM in _origens(api, exportacoes):
```

Depois

```python
if PORTA_CHROMIUM in _origens(api, exportacoes) and isinstance(chamada.func, ast.Name) and chamada.func.id == 'executa_com_prazo':
```

Teste esperado — `test_acusa_chromium_sem_dump_por_variavel_e_apelido`, linha 2566. [nao verificado]

**M4 — Folga encerra no primeiro envio.** `app/escala/tests/test_smoke_clique_folga_calendario.py:66`.

Antes

```javascript
if (!v.hasAttribute('data-smoke-pendente')) fim();
```

Depois

```javascript
fim();
```

Teste esperado — `test_MORDE_sonda_observa_post_tardio_apos_segundo_modal`, linha 408. [nao verificado]

**M5 — Wizard encerra no envio inicial.** `app/escala/tests/test_smoke_clique_wizard_preview.py:64`.

Antes

```javascript
if (e.target.id !== 'wizard-preview') return;
```

Depois

```javascript
if (e.target.id !== 'wizard-preview') return;
v.removeAttribute('data-smoke-pendente');
```

Teste esperado — `test_o_clique_na_folga_de_quarta_posta_o_preview_com_a_folga`, linha 192. [nao verificado]

**M6 — O122 publica antes da recarga.** `app/escala/tests/test_o122_etapa2_clique.py:120`.

Antes

```javascript
location.reload();
```

Depois

```javascript
registra({antes: JSON.parse(window.name)});
setTimeout(() => location.reload(), 1000);
```

Teste esperado — `test_recarregar_reabre_o_grupo_guardado`, linha 219. [nao verificado]

**M7 — Observação da ausência vira zero.** `app/escala/tests/test_smoke_clique_folga_calendario.py:215`.

Antes

```python
observacao_ms=500 if resposta == NAO or depois or preenche == PREENCHE_SEM_NOME else 0)
```

Depois

```python
observacao_ms=0)
```

Teste esperado — `test_MORDE_sonda_observa_post_tardio_apos_segundo_modal`, linha 408. [nao verificado]

## Conferência

| Arquivo | Inserções | Remoções |
|---|---:|---:|
| `test_selo_smoke_processo.py` | 71 | 4 |
| `test_o122_etapa2_clique.py` | 12 | 12 |
| `test_smoke_clique_folga_calendario.py` | 56 | 46 |
| `test_smoke_clique_wizard_preview.py` | 37 | 22 |
| **Total** | **176** | **84** |

**260 linhas de diff**, dentro do teto. Os quatro arquivos passaram pela leitura AST e `git diff --check`.

Suíte, navegador, execução dos REDs e queda dos sete mutantes permanecem [nao verificado]. A certificação cabe ao Code e ao Opus verificador. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth | porta comum em `app/core/tests/test_smoke_chromium.py:144`

## 27/12 07:50 · sessao b32b41eb8336 · - · - · origem=Ronald (tmux)

**Leitura das regras sem divergência nova.** O corte F2 autoriza a nova gaveta, a eventual rota exclusivamente de leitura e a remoção dos ramos órfãos. O contrato deve preservar os escritores, o juiz das contas e a permissão existente. `CLAUDE.md:11-36`, `app/docs/CORTES.md:2217-2218`, anexo x_1.

- Entrada aprovada pelo pedido explícito de produto. A dimensão fornecida é 216 postos, 211 sem supervisor. Contas livres por perfil [nao verificado]. `CLAUDE.md:255-289`, `app/docs/BACKLOG.md:3060`.
- Um pouso e duas voltas somadas. Blocos de aproximadamente 500 linhas são recortes cumulativos, cada qual com volta intermediária. A inteira certifica a árvore que pousará. `CLAUDE.md:151-154,277-285`, `.claude/skills/raias-e-pouso/SKILL.md:40-49`.
- Remover ramos órfãos, com lápide, testes exclusivos e pendente correspondente. Se houver exclusão integral de arquivo produtivo, aplicar a PARADA 2 e conferir a classificação de mão única. `app/docs/LEIS.md:139`, `.claude/skills/cura-e-selos/SKILL.md:14,25`, `CLAUDE.md:193-196`, `bin/mao_unica.py:225,254-286`.
- Teste de ponto usa a página apenas como casca do teste de troca. Preservá-lo e executar como regressão. `app/ponto/tests/test_o10d_troca_no_navegador.py:232-263`.
- Registrar F2 após a mãe, com ID próprio no BACKLOG, brief e rito de construção. `app/docs/BACKLOG.md:3063`, `.claude/skills/fila-e-dossie/SKILL.md:16-34`.

**Cruzamento de arquivos**

| Obra | Cruzamento |
|---|---|
| LISTA | `app/templates/core/painel_campo.html`, largura já emendada. `app/docs/CORTES.md:2445-2449`. Leitura de `app/colaboradores/services/estrutura.py:148`. Gaveta via `app/templates/chamados/partials/_js_resolver.html:122,496` e cascas `app/templates/base.html:416`, `app/templates/base_app.html:154`. |
| GAVETA-CARREGA-UMA-VEZ-SO | Contrato [nao verificado]. O componente compartilhado a preservar é `app/templates/core/_drawer_generico.html`. Teste existente de atraso em `app/core/tests/test_smoke_drawer_resposta_atrasada.py:145-163`. |
| PILHA | Conflito anterior da mãe em `app/colaboradores/services/estrutura.py`, documentado em `app/docs/RELATO.md:24301`. F2 deve consumir os serviços sem editar seus escritores. Ordem `app/docs/CORTES.md:2216,2218`. |
| ESCOPO-POR-BASE | Compartilha dados de supervisão e políticas em `app/colaboradores/mixins.py:193-253,315-344`. Contrato prevê mudanças em portas de escala e IA. `app/docs/CORTES.md:2374-2386,2416`. |

Os quatro briefs não estão disponíveis na cópia [nao verificado]. Os cruzamentos definitivos de escrita devem ser conferidos com a lista fechada de cada obra antes de abrir construtor. `.claude/skills/raias-e-pouso/SKILL.md:33-40`.

**Perguntas de lei: 0.** As decisões de foco, identidade da abertura, preservação da marcação e reutilização da gaveta cabem no encaixe técnico. `.claude/skills/paradas-e-avais/SKILL.md:41-47`. A liberação da gestão pelo celular continua registrada para depois. `app/docs/BACKLOG.md:3061`.

## 27/12 07:50 · sessao 1b9637484ea4 · - · - · origem=Ronald (tmux)

Censo concluído: 14 arquivos de produção com 27 instâncias de `Table`. As tabelas fora da fatia, suas dimensões, portas, fontes, cortes, comportamento e referências foram encaminhadas ao agente principal.

A rota antiga de propostas LIMBO redireciona para Cadastro × Realidade, embora seu gerador continue presente e testado. `app/escala/views.py:663-672` · `app/escala/tests/test_detector_proposta.py:143-181`

O espelho informacional possui tabelas de 280 mm em folha com 273 mm úteis nominais. Esse achado pertence ao BACKLOG. `app/relatorios/pdf_espelho.py:405,427,709-715,795-797`

A busca complementar identificou desenho manual apenas no rodapé e nos glifos de marcações do espelho. `app/relatorios/pdf_base.py:65-89` · `app/relatorios/pdf_espelho.py:81-170` · `app/folha/pdf_export.py:196`

Renderizações, contagens de produção e defaults internos da biblioteca não foram executados. [nao verificado]

## 27/12 07:49 · sessao d7a0fff6bfc8 · - · - · origem=Ronald (tmux)

Leitura concluída, sem alterações.

- A rota nova de leitura é justificável. As existentes devolvem somente o dia a dia, o PDF, destinos elegíveis ou candidatos ao cadastro. A gaveta completa precisa reutilizar `postos_com_equipe`, `supervisores` e `ultima_atividade`, com sessão, `gerir_usuarios` e `never_cache. app/core/views_supervisao_campo.py:23-153; app/core/views_painel_campo.py:106-186.
- A prévia deve reutilizar o redutor de carga extraído da soma das praças, sobre postos únicos por ID e valores de equipe fornecidos pelo servidor, excluindo os postos já pertencentes ao destinatário. A linha hoje soma equipes de cada posto. Uma pessoa ocupa somente um posto cadastral pela FK. app/templates/core/partials/_supervisores_script.html:96; app/core/views_supervisao_campo.py:69-78; app/colaboradores/models.py:322; app/colaboradores/services/gaveta_posto.py:28-36.
- A nova leitura de carga custa, por inspeção estática, aproximadamente 11–12 SELECTs, além das consultas de dia a dia e infraestrutura [nao verificado]. Os tetos existentes são 16 para a leitura da página, 18 para a gaveta do posto e 9 na fixture do histórico parcial. app/core/tests/test_supervisao_campo.py:476-516; app/core/tests/test_selo_performance.py:159; app/core/tests/test_painel_campo.py:756-773.
- Os escritores existentes preservam integralidade, trava ordenada, verificação de donos e trilha por posto alterado. Os testes comparam 3 versus 12 postos pela rota e 1 versus 60 pelo serviço, descontando trilha e savepoints. app/core/views_supervisao_campo.py:249-262; app/colaboradores/services/estrutura.py:194-318; app/core/tests/test_supervisao_campo.py:691-702; app/colaboradores/tests/test_porta_posto_supervisor.py:362-372.
- A busca de pessoas e a lista de supervisores continuam com consumidores no cadastro de supervisor e na gaveta do posto, respectivamente. app/templates/core/partials/_supervisores_quadros.html:21-43; app/templates/colaboradores/partials/painel_posto.html:10-11.

Detalhes das rotas, estimativas e testes enviados ao agente principal. Nenhum teste foi executado. [nao verificado]

## 27/12 07:49 · sessao 06475c84162f · - · - · origem=Ronald (tmux)

Censo dos cinco PDFs conferido e entregue ao agente principal, com as larguras atuais e propostas, portas, truncamentos, estilos e referências.

Achados adicionais:

- `app/folha/tests/test_retrato_pdf.py:378-388` e `app/folha/tests/test_gestao_folha.py:733-739` comparam diretamente células de texto. Precisarão extrair o conteúdo dos novos `Paragraph`, preservando integralmente suas verificações.
- `app/folha/tests/test_retrato_pdf_pacote.py:102-116` e `app/folha/tests/test_retrato_por_que_por_dia.py:157-160` já normalizam esses dois formatos. Não precisam afrouxar asserções.
- A HE não possui larguras fixas na base. Suas dimensões efetivas dependem dos dados do recorte. `app/ponto/views.py:855-872`
- Nenhuma medição em produção ou execução de testes foi realizada. [nao verificado] [nao verificado]

## 27/12 07:48 · sessao 98c10a765bcc · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: censo Codex | onde: .claude/skills/fila-e-dossie/SKILL.md:34
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | prova verde | vez verde [nao verificado]

### DIVERGENCIA

Nenhuma encontrada. O aval respeita o escopo literal e o rito de mão única. `CLAUDE.md:28-30,163-178`

**D1 resolvida.** O novo Proibido preserva expressamente o registro auditável, como exige `app/folha/tests/test_retrato_pdf.py:105`.

- Retrato, férias, HE e histórico de chamados chamam `gerar_pdf_auditavel`. `app/folha/views_retrato.py:499` · `app/relatorios/services.py:369` · `app/ponto/views.py:884` · `app/relatorios/pdf_chamados.py:169`
- A porta efetivamente grava `RegistroPDFAuditavel.objects.create`. `app/relatorios/pdf_base.py:95,164`
- Inteligência gera diretamente o documento em memória e devolve a resposta HTTP. Não grava registro PDF auditável. `app/inteligencia/views.py:549-553,640-645`

### OBSERVACAO

As 12 observações anteriores, pela mesma numeração:

1. **Reabertura — resolvida no aval.** Registrar o 0730 como SUBSTITUÍDO INTEGRALMENTE pelo 0745, preservando seu texto e conferência. Registrar o V2 pelo `CORTES.json`, fonte do CORTES.md. Reabrir a mesma linha da obra no BACKLOG, preservar o pouso histórico e atualizar PROXIMO.md, PROMPTS e DESPACHO. `app/docs/CORTES.md:3-7,935-936` · `app/docs/BACKLOG.md:2213` · `CLAUDE.md:322-327`

2. **Largura — permanece para o construtor.** A4 paisagem, 297 − 16 = 281 mm nominais. A tabela soma 264 mm. Há 17 mm de folga nominal para ampliar Depende de, atualmente com 26 mm. Usar primeiro essa folga, descontado o padding interno. Se insuficiente, redistribuir larguras. Ambas as soluções preservam posição e tamanho da letra. `app/relatorios/pdf_base.py:153-156` · `app/folha/views_retrato.py:488-491`

3. **Dois donos — resolvida no texto.** A quebra explícita por `\n` já vem do juiz. Medir o maior segmento com sua contagem, preservando texto simples, cor e vocabulário vigente. A hora segue na obra própria. `app/folha/retrato_folha.py:640-646,679-680` · `app/docs/BACKLOG.md:1713`

4. **Férias e HE — resolvida no texto.** Férias já carrega o posto por `select_related`; `.nome` elimina a empresa acrescentada por `__str__`. Preservar fontes de 7,5 e 6,5 pontos, respectivamente, cores vermelho/âmbar e negrito do TOTAL, inclusive se convertido em Paragraph. Larguras fixas são compatíveis com os testes existentes. `app/colaboradores/models.py:276-277` · `app/relatorios/services.py:314,343-365` · `app/ponto/views.py:858-872`
   - Os testes da HE cobram PDF válido, nome canônico, filtros, contagem auditada, competência e carimbos de lavratura. Nenhum desses contratos exige largura automática. `app/ponto/tests/test_tela_gestao_he_filtros.py:271-304` · `app/ponto/tests/test_tela_gestao_he.py:140-159` · `app/ponto/tests/test_k8_tela_abre_na_competencia.py:141-147`

5. **Inteligência — resolvida no texto.** As três listas entram, preservando os limites de 10, 10 e 15 registros. A tabela superior de KPIs, com 210 mm para 180 mm nominais disponíveis, fica registrada no BACKLOG. `app/inteligencia/views.py:541-553,593,614-632`

6. **Censo e Pronto — escopo resolvido.** Os cinco PDFs estão identificados sem ambiguidade:
   - Retrato, férias e Gestão de HE. `app/folha/views_retrato.py:487` · `app/relatorios/services.py:356` · `app/ponto/views.py:865`
   - Inteligência e histórico de chamados, este nas duas tabelas superiores. `app/inteligencia/views.py:577` · `app/relatorios/pdf_chamados.py:72,91`
   - Só BACKLOG: assunto, descrição e mensagens dos chamados, espelho, holerite, PDF do TXT, KPIs e demais PDFs encontrados. `app/relatorios/pdf_chamados.py:118-148` · `app/folha/pdf_export.py:219` · `app/holerite/views.py:1038`
   - Censar também os consumidores do gerador compartilhado, inclusive Gestão de Campo. `app/core/relatorio_pdf.py:86` · `app/core/views_painel_campo.py:159`

7. **Reuso — permanece.** Existem moldes de Paragraph com escape dos caracteres especiais. O padrão deve ser nomeado no dossiê e no commit, conforme a L-123. `app/relatorios/views.py:1456-1460` · `app/core/relatorio_pdf.py:80` · `app/docs/PLANO-PADROES.md:61-68`

8. **Sombra — resolvida no texto.** Nome e CPF são mascarados por PK; posto é expressamente isento como estabelecimento. A imagem atende à regra desde que também preserve a máscara no laudo, inclusive eventual identificação pessoal do emissor no rodapé. `bin/sombra_mascara.py:65-76` · `bin/sombra_regras_pessoais.py:191-194` · `app/relatorios/pdf_base.py:73-79,151` · `CLAUDE.md:159`

9. **Caso de origem e PROVA — resolvida no aval.** A substituição pelo posto mais comprido de Entram está expressamente autorizada pelo Ronald. Completar o caso no PRONTO com pessoa mascarada, competência e dia inaplicável. Repetir esse caso nas voltas exigidas. O RED dimensional, palavra sem espaços, cabeçalhos e margens internas permanecem obrigatórios. Os testes anteriores admitem Paragraph nas células. `CLAUDE.md:22-23,46-49` · `app/folha/tests/test_retrato_pdf_pacote.py:102-105,210-222` · `app/folha/tests/test_retrato_por_que_por_dia.py:279-292`

10. **Auditoria — resolvida.** A nova apresentação produz novo hash canônico na emissão e novo registro, preservando a trilha anterior. `app/relatorios/pdf_base.py:95,159-186`

11. **Dinheiro e Proibido — compatíveis.** O pedido visual preserva as autoridades, filtros, números e universo. A contagem antes/depois prova a preservação do conteúdo. POUSO-REGRAVA incide sobre mudança de conta de folha. A dispensa expressa do limiar de impacto é válida pelo corte. `CLAUDE.md:15-16,28-29,262-268` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-34` · `app/docs/LEIS-UI.md:12-24`

12. **VEZ e TETO — compatíveis.** Vaga livre, dossiê fechado, construção encadeada por arquivo comum e teto de dois retornos. Comboio somente com árvore certificada comum, sem conflito, respeitando os 30 minutos e pouso imediato pelo deploy. `bin/codex_vagas.conf:1` · `.claude/skills/fila-e-dossie/SKILL.md:16-35` · `.claude/skills/raias-e-pouso/SKILL.md:36-49` · `CLAUDE.md:277-281`
   - Refazer a cópia sobre a main exige nova certificação se a árvore já certificada mudar. Antes da certificação, basta provar integralmente a nova composição. `app/docs/CORTES.md:2519-2520` · `.claude/skills/raias-e-pouso/SKILL.md:42-45`
   - Permanecem RED, mutantes, volta do meio, verificador, inteira certificada, bateria de host e opus final. `CLAUDE.md:175-178` · `.claude/skills/suite-e-pistas/SKILL.md:18-23` · `.claude/skills/cura-e-selos/SKILL.md:38-57`

### NAO VERIFICADO

- Avais das 07:20 e 07:15 de 27/12, commit local `4c39d3590`, conteúdo efetivo da parte A e estado atual das vagas. [nao verificado]
- Presença do posto original em Entram, competência, contagens do censo, largura interna efetivamente disponível, imagem mascarada, impacto zero e resultados dos testes. [nao verificado] [nao verificado]

## 27/12 07:48 · sessao 4179410711fa · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: verificar o teto do diff e certificar os REDs pelo Code | onde: app/core/tests/test_smoke_chromium.py:62

## Decisões

- **D-1:** `OBSERVACAO_CLIQUE_MS = 500`. O debounce de busca encontrado é de 250 ms. `app/core/tests/test_smoke_chromium.py:62`, `app/templates/core/_copiloto.html:530`.
- **D-2:** 23 sítios passaram a usar a constante.
- **D-3:** as sondas com listas de envios atualizam o resultado durante a observação. `app/pautas/tests/test_smoke_clique_pauta_lida.py:108`.
- **D-4:** leitor e observador compartilham a condição de conclusão do documento. `app/core/tests/smoke_feriado_chromium.js:75,327`.
- **D-5:** R10 exige o texto final do documento carregado. `app/core/tests/test_smoke_veredito_encerra.py:230`.
- **D-6:** cada grupo exige todos os trechos no mesmo erro. A perda da resposta exige a rota no erro de rede. `app/core/tests/test_smoke_chromium.py:190`, `app/core/tests/test_smoke_resolver_portas.py:1218`.
- **D-7:** a exceção do processo precede a conferência das respostas retidas. `app/core/tests/navegador_com_portas.py:177`.
- **D-8:** os prazos externos foram preservados. Comportamento integral e quantidade efetiva de aberturas [nao verificado].

## Censo x_3

Caminhos relativos a `app/`.

| Arquivo e linha | Observação | Motivo |
|---|---:|---|
| chamados/tests/test_smoke_clique_regularizacao_add_item.py:83 | 500 | Required e lote fechado |
| chamados/tests/test_smoke_clique_regularizacao_criar.py:76 | 500 | Motivo obrigatório |
| chamados/tests/test_smoke_clique_regularizacao_del_item.py:73 | 500 | Lote confirmado |
| core/tests/test_selo_popover_acao.py:163 | 0 | Geometria |
| core/tests/test_smoke_clique_comunicado_confirmar.py:71 | 0 | POST positivo e retorno |
| core/tests/test_smoke_clique_comunicado_criar.py:70 | 500 | Título vazio |
| core/tests/test_smoke_clique_comunicado_encerrar.py:71 | 500 | Comunicado encerrado |
| core/tests/test_smoke_clique_console_sininho.py:74 | 500 | Título vazio |
| core/tests/test_smoke_clique_criar_setor_ad.py:75 | 500 | Nome vazio |
| core/tests/test_smoke_clique_criar_usuario_ad.py:76 | 500 | Perfil proibido |
| core/tests/test_smoke_clique_excluir_feriado.py:82 | 500 | Cancelamento |
| core/tests/test_smoke_clique_feriado_form.py:74 | 500 | Base legal vazia |
| core/tests/test_smoke_clique_ficha_setor_acao.py:96 | 500 | Cancelamento |
| core/tests/test_smoke_clique_ficha_usuario_acao.py:96 | 500 | Cancelamento |
| core/tests/test_smoke_clique_grupo_criar.py:77 | 500 | Nome vazio |
| core/tests/test_smoke_clique_grupo_salvar.py:84 | 0 | POST positivo com membros |
| core/tests/test_smoke_clique_ia_perguntar.py:166 | 500 | Pergunta vazia e duplicidade |
| core/tests/test_smoke_clique_quadro_setores_api.py:88 | 500 | Setor inativo |
| core/tests/test_smoke_clique_sindicato_p5h.py:86 | 0 | Conteúdo do POST |
| core/tests/test_smoke_clique_vincular_setor_usuario.py:70 | 500 | Vínculo impedido |
| core/tests/test_smoke_retratar_1366.py:100 | 0 | Geometria e scroll |
| core/tests/test_tela_do_colab_navegador_chromium.py:29 | 500 | Submissões duplicadas |
| core/tests/test_volta_ao_contexto_chromium.py:74 | 500 | Quantidade exata de envelopes |
| pautas/tests/test_smoke_clique_pauta_cancelar.py:101 | 500 | Pauta já feita |
| pautas/tests/test_smoke_clique_pauta_escrever.py:121 | 500 | Ausência de achado |
| pautas/tests/test_smoke_clique_pauta_feita.py:105 | 500 | Ação proibida |
| pautas/tests/test_smoke_clique_pauta_lida.py:134 | 500 | Clique sem POST |
| ponto/tests/test_smoke_clique_tipo_ausencia.py:105 | 500 | Nome obrigatório |

## RED-CERTO

Quedas previstas pela leitura do código. Execução e certificação [nao verificado].

| RED | Teste | Motivo previsto da queda na BASE | [nao verificado]
|---|---|---|
| R1 | app/core/tests/test_smoke_clique_excluir_feriado.py:90 | Devolve `SEM-POST` antes do envio de 100 ms. |
| R2 | app/pautas/tests/test_smoke_clique_pauta_lida.py:145 | Devolve a lista vazia. |
| R3 | app/core/tests/test_smoke_veredito_encerra.py:230 | Devolve `NOVO` provisório. |
| R4 | app/core/tests/test_smoke_veredito_encerra.py:240 | Devolve o nó ainda pendente. |
| R5 | app/core/tests/test_smoke_chromium.py:211 | A comparação antiga não aceita o grupo de trechos. |
| R6 | app/core/tests/test_smoke_resolver_portas.py:94 | A resposta retida encobre a exceção do processo. |

## Mutantes para o Code

**1. Observação zerada — R1 e R2.** `app/core/tests/test_smoke_chromium.py:62`

```python
OBSERVACAO_CLIQUE_MS = 500
```

Mutante

```python
OBSERVACAO_CLIQUE_MS = 0
```

**2. Lista congelada — R2.** `app/pautas/tests/test_smoke_clique_pauta_lida.py:107`

```javascript
const rotulo = r.textContent;
window.__medePostados = () => termina(JSON.stringify({rotulo, postado: window.__postado}));
window.__medePostados();
```

Mutante

```javascript
termina(JSON.stringify({rotulo: r.textContent, postado: window.__postado}));
```

**3. Nó pendente ignorado — R4.** `app/core/tests/smoke_feriado_chromium.js:331`

```javascript
no.hasAttribute('data-smoke-pendente') || no.textContent === 'PENDENTE'
```

Mutante

```javascript
false
```

**4. Documento carregando ignorado — R3.** `app/core/tests/smoke_feriado_chromium.js:330`

```javascript
document.readyState !== 'complete' ||
```

Mutante: remover esse trecho.

**5. Grupo aceita qualquer trecho — R5.** `app/core/tests/test_smoke_chromium.py:195`

```python
for trecho in trechos:
    teste.assertIn(trecho, erro, f'Erro de console: {erro!r}; esperado {trecho!r}\n{resumo}') [nao verificado]
```

Mutante

```python
teste.assertTrue(any(trecho in erro for trecho in trechos), 'Erro de console') [nao verificado]
```

**6. Ordem invertida — R6.** `app/core/tests/navegador_com_portas.py:177`

```python
veredito = resultado.result()
self.teste.assertFalse([p.resumo() for p, _ in self.retidos], 'Resposta do POST nunca liberada') [nao verificado]
return veredito
```

Mutante

```python
self.teste.assertFalse([p.resumo() for p, _ in self.retidos], 'Resposta do POST nunca liberada') [nao verificado]
veredito = resultado.result()
return veredito
```

## Contagem e pendências

- Diff com 28 arquivos, 149 inserções e 82 exclusões. **Ultrapassei o teto de 120 linhas de diff.** Contagem obtida por `git diff --shortstat`.
- AST dos 27 arquivos Python alterados e `git diff --check` passaram.
- Suíte, navegador, mutantes e sintaxe executável do JavaScript [nao verificado]. Não havia `node` disponível. [nao verificado]

LEI-AKITA padrao=Single Source of Truth — `app/core/tests/test_smoke_chromium.py:62`, `app/core/tests/smoke_feriado_chromium.js:327`.

## 27/12 07:47 · sessao 94d21976fe7f · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: contrato sobre daa3a2ab7 | onde: app/docs/BACKLOG.md:3063
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | prova verde | vez verde [nao verificado]

**DIVERGENCIA**

Nenhuma contradição com regra viva não expressamente emendada ou dispensada foi identificada na cópia examinada.

**OBSERVACAO**

1. **Item (1).** A lista condicionada à seleção respeita L4, «Sem acao, sem botao». Ocultar também Dar quando N=0 para o destinatário escolhido. Tirar continua disponível independentemente de existir destinatário elegível. L1 exige contagem sobre o universo efetivamente alcançado. `app/docs/LEIS-UI.md:12,39`.

2. **Item (2).** Reutilizar `abrirDrawer`, o dia a dia e o PDF existentes. O motivo da conta inválida deve vir do mesmo juiz da linha, incluindo a situação do colaborador, conforme o corte TARDE-TRES-ITENS, item (3). `app/core/views_painel_campo.py:140-154`, `app/docs/CORTES.md:2219`.

3. **Itens (3) e (6).** A previsão de carga precisa descontar postos já pertencentes ao destinatário. Preservar os donos vistos no pedido, a recusa integral e a trilha. Na releitura, comparar a fotografia anterior com a atual antes de restaurar marcações. A recusa existente retorna HTTP 409. `app/core/views_supervisao_campo.py:116-145,201-210`, `app/colaboradores/services/estrutura.py:207-222`.
   - Se gravou e falhou somente a releitura, permanece a obrigação de informar que gravou, do x_3 (7). Exclusão continua atômica e sem Desfazer, pelo x_2 (4). `app/docs/CORTES.md:2007,2218`.

4. **Itens (4) e (5), gaveta e teclado.** A gaveta da casa já possui um único corpo, proteção contra resposta atrasada, Esc e largura limitada à janela. A troca de conteúdo solicitada é compatível. `app/templates/core/_drawer_generico.html:3-55,88-103`.
   - Foco ao abrir, restaurar ao voltar/fechar, Tab e acionamento das caixas precisam entrar na prova de teclado. A skill e LEIS-UI examinadas não estabelecem uma regra específica de gerenciamento de foco da gaveta. `app/docs/LEIS-UI.md:12-200`, `.claude/skills/front-ui/SKILL.md:11-17`.
   - Preservar as duas cascas, o diálogo da casa e os botões equivalentes ao arrastar, inclusive no toque. A prova em largura de celular não autoriza liberar a gestão pelo celular. `app/docs/LEIS-UI.md:87`, `app/docs/CORTES.md:2005,2008`, `app/docs/BACKLOG.md:3061`.

5. **Emendas.** Os itens citados são os pertinentes. O x_2 (4) diz literalmente que a lista de destino do quadro de baixo «continua». O x_1 (1) transfere-a expressamente para a gaveta. É a principal entrega de F1 que F2 desfaz deliberadamente. `app/docs/CORTES.md:2218`.
   - O x_3 Pronto ainda fala na soma «Sem supervisor mais os do escolhido mais Com outro». Sua prova deve passar a considerar os dois lados da página e, na gaveta, a partição referente ao supervisor. O invariante continua válido, com a adaptação de testes já autorizada pelo próprio Pronto. `app/docs/CORTES.md:2011`.

6. **Item (7), uma conta só.** Reutilizar `postos_e_donos`, `supervisores`, `equipes`, `dia_a_dia` e `ultima_atividade`. Nenhuma nova autoridade é necessária para a projeção da gaveta. `app/core/views_supervisao_campo.py:25-53`, `app/colaboradores/services/gaveta_posto.py:28-39`, `app/core/atos_de_gestao.py:642`, `app/docs/LEIS.md:60`.

7. **Rota nova.** Se necessária, registrar em `app/core/urls.py`, exigir sessão, `gerir_usuarios`, leitura sem efeito e provar acesso permitido/negado, inclusive anônimo. Seguir `never_cache` das leituras atuais. `app/core/urls.py:45-50`, `app/core/views_painel_campo.py:140-154`, `app/core/tests/test_rota_pede_sessao.py:255,307`, `app/core/tests/test_painel_campo.py:612-616`.
   - Não requer cadastro como rota pública, nem entrada no censo de portas de escrita, desde que exclusivamente leitura. `app/core/tests/test_rota_pede_sessao.py:318`, `app/core/portas_da_tela.py:130-143`.

8. **L-111.** Candidatos a sair são os ramos do quadro escolhido, `repartir`, `escolher`, destino e arrastar para os quadros extintos. Conferir os chamadores após F1. `app/templates/core/partials/_supervisores_script.html:17-54,121-145,312-341`.
   - `_supervisores_pessoas.html`, `quem_pode_ser` e a busca antiga precisam ser recenseados, pois F1 já transforma o cadastro de supervisor. `app/core/views_supervisao_campo.py:80-104`, `app/docs/CORTES.md:2218`.
   - **Usados por outra tela:** preservar `supervisao_campo_lista`, consumida por `painel_posto.html:10`, e o script compartilhado pela página cadastral `app/templates/colaboradores/postos.html:61`. O ramo `data-tabela-postos="refaz"` é candidato a sair, preservando a atualização das células do cadastro. `app/templates/colaboradores/partials/_gaveta_posto_script.html:240-263`.
   - Órfão comprovado sai com lápide, testes exclusivos e pendente correspondente. `app/docs/LEIS.md:139`.

9. **QUEM E COMO.** Mão dupla é plausível para alterações nas views, templates e testes core/colaboradores. O juiz também considera exclusão de arquivo usado em produção, autoridades registradas, migrations e pétrea. Qualquer exclusão integral de arquivo produtivo exige conferir o `!` da PARADA 2 e reclassificar. `bin/mao_unica.py:224-291`, `CLAUDE.md:193-196`.
   - O teste `app/ponto/tests/test_o10d_troca_no_navegador.py:145` abre a Gestão de campo. Se precisar ser alterado, será mão única. A concorrência exige mutante, censo, revisão Codex e opus final mesmo em mão dupla. `CLAUDE.md:163-177`.

10. **VEZ e teto.** A construção em cópia dependente, seguida do pouso após F1, está autorizada pelo corte. Não disputar arquivo com construtor vivo. Conferir a junção sobre a árvore efetivamente pousada antes da prova. Limite vigente na cópia de duas vagas, sem Codex durante bateria de host. `app/docs/CORTES.md:2514-2520`, `bin/codex_vagas.conf:1`.
    - Um pouso e duas voltas constituem apetite válido. A regra não impõe subdivisão automática. O contrato deve avaliar a viabilidade e registrar as perguntas restantes da ENTRADA-DE-OBRA. `CLAUDE.md:255-285`. [nao verificado]

11. **PROVA, Proibido e Pronto.** Comparar números sob o mesmo filtro, instante e universo, com a gaveta relida. Medir consultas de leitura por variação de postos e supervisores, mantendo a exceção da trilha por posto na gravação. `app/core/tests/test_supervisao_campo.py:193-208,327-338`.
    - Endereços antigos: `/gestao-de-campo/?aba=postos|supervisores|historico`, incluindo `q`, `praca`, `estado`, `posto`, `dia` e casca. `/configuracoes/supervisao-campo/?app=1` redireciona para Supervisores. Preservar também `gestao-de-campo/<tipo>/<pk>/` e seu `/pdf/`. `app/core/views_painel_campo.py:24-44,89-113`, `app/core/views_supervisao_campo.py:58-61`, `app/core/urls.py:45-48`.
    - Nesta cópia, o supervisor escolhido é estado do JavaScript, sem endereço próprio identificado. `app/templates/core/partials/_supervisores_script.html:141-145`. O smoke de Ronald está expressamente dispensado como portão pelo aval.

12. **Registro.** Inserir `GESTAO-DE-CAMPO-PAGINA-UNICA-F2` após a mãe, linha 3063, com seis campos conforme as linhas vizinhas: ID, escopo, estado/dependências/teto, aval, nota e data. O cabeçalho geral desse bloco declara cinco campos, divergência cadastral preexistente. `app/docs/BACKLOG.md:1375,3060-3063`.
    - O ID próprio autorizado permite voltas, LAÇO e B3 próprios. Usar consistentemente o ID completo no wrapper, laudos, triagem e `OBRA:`. O B3 só segura merges de mão única. `bin/disjuntor.py:761-764`, `CLAUDE.md:216-235`, `.claude/skills/paradas-e-avais/SKILL.md:21-28`. Registrar o aval pelo rito da casa e o contrato antes de construir.

**NAO VERIFICADO**

- Conteúdo de `daa3a2ab7`, órfãos efetivos após F1, resultado do verificador, tamanho final do diff e necessidade de tocar testes de `ponto/`. [nao verificado]
- Estado atual das vagas, dos três avais de 27/12 à frente e dos demais documentos posteriores ausentes desta cópia. [nao verificado]
- Produção além dos números fornecidos de 216 postos e 211 sem supervisor, contas livres por perfil e medidas de navegador/desempenho. [nao verificado]

## 27/12 07:40 · sessao 8365f3110503 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/chamados/tests/test_creditos_perguntas_recorte.py:111

### Decisões

- **C-1.** Consulta única com duas condições `ANY(ARRAY(...))`. `app/chamados/services/raiox.py:78`
- **C-2.** Recorte recebido utilizado nas duas subconsultas. `app/chamados/services/raiox.py:78`
- **C-3.** Expressão centralizada em `_qualquer`, com justificativa sobre índices e compilação. `app/chamados/services/raiox.py:66`
- **C-4.** Preservados os dois instantes de leitura, os filtros externos, as cinco colunas e os juízes. `app/chamados/services/raiox.py:82,98,159,173`

### REDs

- **R1.** Para todos os vivos, a união da BASE examina perguntas em ambas as pernas e na consulta externa, excedendo o tamanho da tabela. `app/chamados/tests/test_creditos_perguntas_recorte.py:111` — execução [nao verificado].
- **R2.** Preservado o teto de 200 linhas e duas consultas para uma pessoa. `app/chamados/tests/test_creditos_perguntas_recorte.py:102` — execução [nao verificado].
- **B-R2 a B-R5.** Corpos dos testes preservados. `app/chamados/tests/test_creditos_perguntas_recorte.py:119` — execução [nao verificado].

### Mutantes para o Code plantar individualmente

**1. Restaurar a união.** R1 deve cair. `app/chamados/services/raiox.py:78`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

Depois:

```python
    _por_destino = PerguntaDisputa.objects.filter(chamado_destino__in=vivo).order_by().values('pk')
    _por_pai = PerguntaDisputa.objects.filter(disputa__chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(pk__in=_por_destino.union(_por_pai))
```

**2. Restaurar o OU por IN.** R2 deve cair. `app/chamados/services/raiox.py:80`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        Q(chamado_destino__in=vivo) | Q(disputa__chamado__in=vivo)
```

**3. Retirar a segunda condição.** B-R2 deve cair pela ausência do crédito via pai. `app/chamados/tests/test_creditos_perguntas_recorte.py:119`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        _qualquer('chamado_destino_id', vivo.values('pk'))
```

**4. Retirar a primeira condição.** B-R2 deve cair pela ausência do crédito via destino. `app/chamados/tests/test_creditos_perguntas_recorte.py:119`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        _qualquer('disputa_id', _disputas)
```

**5. Perder o corte.** B-R3 deve cair pela ampliação da página. `app/chamados/tests/test_creditos_perguntas_recorte.py:174`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

Depois:

```python
    _recorte = vivo.all()
    _recorte.query.clear_limits()
    _disputas = DisputaSupervisao.objects.filter(chamado__in=_recorte).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', _recorte.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

**6. Congelar a primeira leitura.** B-R5 deve cair pela ausência dos chamados admitidos no segundo instante. `app/chamados/tests/test_creditos_perguntas_recorte.py:244,258`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
    _vivo_ids = set(vivo.values_list('id', flat=True))
```

Depois:

```python
    _vivo_ids = set(vivo.values_list('id', flat=True))
    _congelados = vivo.model.objects.filter(pk__in=_vivo_ids)
    _disputas = DisputaSupervisao.objects.filter(chamado__in=_congelados).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', _congelados.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

### Diff e conferência

| Arquivo | Adições | Remoções | Teto |
|---|---:|---:|---:|
| `raiox.py:5,66` | 14 | 6 | 20 |
| `test_creditos_perguntas_recorte.py:53,111` | 21 | 4 | 40 |

Sintaxe AST e `git diff --check` conferidos nos dois arquivos. RED, GREEN, mutantes, planos e desempenho efetivo [nao verificado]. Certificação reservada ao Code e ao opus verificador.

LEI-AKITA: origem=app/chamados/services/raiox.py:72, testemunha=app/chamados/models.py:4239, RED=app/chamados/tests/test_creditos_perguntas_recorte.py:111, quem-mais-le=verbos.py:34 fio.py:756 medir_passivo_slot_celula.py:206, juizes novos=0, padrao=Single Source of Truth.

_7435 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
