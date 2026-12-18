# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 00:07** · publicado em **18/12/2026 00:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 00:07 · sessao a7b01ad9d05b · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: bloqueia 8 | fila 4 | proximo: corrigir as portas reais e repetir os mutantes individualmente | onde: app/folha/views.py:136

## Bloqueios

**B1. Uma decisão posterior à medição pode liberar quem não passou pelas testemunhas estruturais.** [nao verificado]

A c4 repete a medição quando a relavra altera o universo durante o comando. Entretanto, depois do carimbo, uma decisão de HE libera imediatamente o colaborador. O POST continua aceitando o carimbo anterior, embora aquela pessoa tenha sido excluída das testemunhas estruturais.

O contraexemplo combina dois testes existentes. O primeiro estabelece uma divergência de builder que fecha a porta caso o colaborador entre. O segundo demonstra que uma decisão posterior ao carimbo permite incluí-lo no TXT. `app/folha/porta_export.py:533`, `app/folha/porta_export.py:569`, `app/folha/views.py:136`, `app/folha/export.py:1134`, `app/folha/tests/test_he_retem_so_o_colab.py:168`, `app/folha/tests/test_he_retem_so_o_colab.py:199`.

Reprodução executada dessa combinação [nao verificado].

**B2. Existe uma corrida entre a batida e o POST, mesmo com a cura da c4.**

A batida agenda o recálculo em `on_commit`. A relavra de HE ocorre **depois de sair do contexto que serializa Empresa e Colaborador**. O POST pode adquirir a trava nesse intervalo, ler o retrato anterior e incluir o colaborador cuja batida criou HE pendente. `app/ponto/services/fechamento.py:2185`, `app/ponto/services/fechamento.py:2197`, `app/ponto/services/fechamento.py:2200`, `app/ponto/services/fechamento.py:2216`, `app/folha/views.py:136`.

O teste da c4 executa todos os callbacks antes de gerar o TXT. A concorrência permanece descoberta. A porta de exclusão de batida também continua chamando o recálculo sem fornecer a relavra. `app/folha/tests/test_he_retem_so_o_colab.py:399`, `app/ponto/registro_batida.py:433`.

**B3. O novo callback pode gravar retrato de competência exportada.**

A batida fornece `relavrar_colaborador` sem verificar entrega, cadastro de retenção ou janela ativa. A função chamada também não verifica entrega. Existindo retrato e linha de HE, grava novamente o snapshot. A guarda especial do fechamento alcança setembro de 2026, enquanto o recálculo das demais competências exportadas continua permitido pela L-113. `app/ponto/registro_batida.py:264`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:2200`, `app/ponto/services/he_pendente_lavrado.py:285`, `app/ponto/services/he_pendente_lavrado.py:306`.

É uma escrita adicional introduzida pela c4 em competência exportada, contrariando o aval. `app/docs/CORTES.md:690`.

**B4. O comando de regeração pode deixar passar HE quando o retrato está ausente ou desatualizado.**

`regerar_txt_dominio` monta o TXT diretamente pelo juiz, sem exigir a medição que garante o retrato conferido. Retrato ausente produz lista vazia de pendências. O comando pode inclusive registrar o novo TXT com `--aplicar`. `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/folha/management/commands/regerar_txt_dominio.py:123`, `app/folha/export.py:1127`.

Além disso, depois da primeira entrega parcial, o comando de medição deixa de atualizar o retrato de toda a competência, inclusive dos colaboradores que ficaram fora. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40`.

**B5. A dispensa por matrícula pode atingir outra pessoa da mesma empresa.**

O modelo permite códigos Domínio repetidos. Dois colaboradores com códigos `127` e `000127` compartilham a mesma matrícula normalizada. Se um deles estiver no TXT vigente, o outro pode escapar da retenção de HE pela comparação da c4. `app/colaboradores/models.py:311`, `app/folha/export.py:841`, `app/folha/export.py:1120`.

A ocorrência desses cadastros em produção [nao verificado].

**B6. O Retrato da Folha pode apresentar retenção antiga como atualizada.**

A tela lê `RetratoFolha.linhas` gravadas. Seu indicador de frescor confere somente a última atualização de `FechamentoMensal`. A medição agora altera o snapshot de HE sem atualizar necessariamente o mensal. Assim, o TXT e a prévia podem reclassificar uma pessoa enquanto o retrato continua mostrando o veredito anterior como atualizado. `app/folha/views_retrato.py:194`, `app/folha/retrato_folha.py:1434`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:50`.

O teste dos leitores chama `montar_linhas` diretamente, deixando a leitura do retrato persistido descoberta. `app/folha/tests/test_he_retem_so_o_colab.py:510`.

**B7. O PDF do ranking permanece sem os destinos de HE.**

O HTML recebeu o link exigido. O ramo `pdf=1` continua levando somente `folha_motivo` à coluna Folha, descartando os dias, minutos e destinos publicados pela própria view. `app/relatorios/views.py:1738`, `app/relatorios/views.py:1744`, `app/templates/relatorios/ranking_furos.html:79`.

O teste verifica o HTML do ranking e o PDF dos retidos, deixando o PDF do ranking descoberto. `app/folha/tests/test_he_retem_so_o_colab.py:530`.

**B8. Uma asserção independente foi removida do teste B1.** [nao verificado]

O diff fornecido elimina a exigência de existência da docstring de `conferir`. A substituição da recusa empresarial por retenção individual autoriza mudar as asserções sobre HE. A retirada da asserção sobre documentação permanece sem regra que a autorize. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/folha/porta_export.py:828`, `app/docs/CORTES.md:690`.

A classificação dos oito achados segue o PRINCÍPIO e a exigência expressa de preservar os testes alheios à mudança de regra. `CLAUDE.md:162`. [nao verificado]

## Conferência das perguntas

### 1. Portas de geração

| Porta | Leitura encontrada |
|---|---|
| POST `gerar_txt` | Juiz e montagem pelos mesmos itens. Vulnerável aos B1–B2. `app/folha/views.py:188`, `app/folha/views.py:239`. |
| Prévia do export | Consome o juiz pelo universo dos retidos. `app/folha/views.py:338`, `app/folha/fora_da_folha.py:151`. |
| PDF de validação | Juiz e montador comuns. `app/folha/validacao_pdf.py:65`. |
| `simular_folha` | Juiz e montador comuns. `app/folha/management/commands/simular_folha.py:133`. |
| `regerar_txt_dominio` | Montador comum, com o problema de frescor do B4. `app/folha/management/commands/regerar_txt_dominio.py:90`. |
| TXT parcial de retificação | Montador comum sobre os fechamentos selecionados. `app/chamados/management/commands/materializar_passivo_validado.py:293`. |
| Download histórico | Entrega o conteúdo anteriormente registrado. `app/folha/views.py:576`. |

O montador efetivamente exclui todos os IDs classificados como `fora`. O problema está na validade do veredito que recebe. `app/folha/export.py:828`, `app/folha/export.py:839`.

### 2. Recusas estruturais

As cinco testemunhas continuam na soma, assim como `cartao_x_txt`. Permanecem as recusas por falha de medição, tentativa inválida e divergência. Carimbos antigos que somavam HE exigem nova conferência. `app/folha/porta_export.py:717`, `app/folha/porta_export.py:1248`, `app/folha/porta_export.py:1396`, `app/folha/porta_export.py:1405`.

A cobertura efetiva dessas testemunhas fica comprometida pelo B1.

### 3. Decisão viva e retrato

Os minutos vêm do retrato. O estado vem de `DecisaoHE.objects.vigentes()`. Sim e não liberam. Uma decisão revogada deixa de valer. O limite continua estrito. `app/folha/export.py:1127`, `app/ponto/services/gestao_he.py:90`, `app/folha/porta_export.py:234`.

As corridas identificadas estão nos B1–B2.

### 4. Leitores

| Leitor | Veredito |
|---|---|
| Prévia principal | Consome motivo e destino publicados. `app/folha/views.py:411`. |
| PDF dos retidos | Publica dias, minutos e links. `app/folha/retidos_pdf.py:96`. |
| Retrato | Mapeamento correto na montagem, com defeito de frescor B6. `app/folha/retrato_folha.py:1235`. |
| Lista do fechamento | Consome o juiz e apresenta links. `app/ponto/services/fechamento_lista.py:84`, `app/templates/ponto/_fech_linha.html:27`. |
| Ranking | HTML curado. PDF com B7. `app/templates/relatorios/ranking_furos.html:79`, `app/relatorios/views.py:1744`. |
| Tarefa do dia | `publicacao_do_bloqueio` transporta os dias, dono, minutos e destino do item. `app/chamados/services/tarefa_do_dia.py:1241`. |
| Prévia da proposta | Inclui o retido por HE mesmo com jornada completa. `app/folha/previa.py:117`. |

Nas projeções acima, o cálculo da retenção permanece concentrado em `classificar_export` e no predicado existente. `app/folha/export.py:1134`, `app/folha/portas_retencao.py:81`.

### 5. Cadastro desligado

**O comportamento integral difere da main.**

A classificação anterior é preservada quando o cadastro está desligado. A medição agora exclui desligados da coleta de HE, o comando pode atualizar o retrato mesmo com o cadastro desligado e a batida fornece o callback independentemente dele. `app/folha/export.py:1109`, `app/folha/porta_export.py:541`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40`, `app/ponto/registro_batida.py:264`.

### 6. Escritas

Com todos retidos, a lista de aprovação fica vazia. A resposta específica antecede a trilha de exportação e `ExportacaoDominio.registrar`. `app/folha/views.py:217`, `app/folha/views.py:244`, `app/folha/views.py:270`, `app/folha/views.py:279`.

A nova escrita em competência exportada está no B3.

### 7. Teste `test_b1_portao_he_nasce_desligado` [nao verificado]

| Caso anterior | Conferência |
|---|---|
| Cadastro nasce desligado e tem descrição | Preservado. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:11`. |
| Desligado soma zero | Coberto pela matriz de geração. `app/folha/tests/test_he_retem_so_o_colab.py:234`. |
| Ligado soma um | Inversão autorizada. A matriz exige zero falha empresarial e retenção individual. `app/docs/CORTES.md:690`, `app/folha/tests/test_he_retem_so_o_colab.py:168`. |
| Dia pequeno libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:84`. |
| Decisão `nao` libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:76`. |
| Fonte da medição | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:34`. |
| Identificação das pontas | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:74`. |
| Mensagem empresarial de HE | Inversão autorizada, com cobertura da mensagem individual. `app/folha/tests/test_he_retem_so_o_colab.py:154`. |
| Existência da docstring | Removida, B8. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`. |

### 8. Multiempresa, dado pessoal e N+1

- O TXT vigente e o retrato de HE são consultados pela empresa e competência. As decisões são limitadas aos IDs candidatos. `app/folha/export.py:698`, `app/ponto/services/he_pendente_lavrado.py:262`, `app/ponto/services/gestao_he.py:94`.
- Os nomes são exibidos conforme o aval, com escape no HTML. O aviso novo do download informa quantidade de retidos. `app/folha/views.py:247`, `app/folha/views.py:290`.
- A lista de fechamento continua fazendo uma chamada ao juiz por empresa selecionada. A projeção de HE utiliza os itens carregados, sem consulta individual de HE. `app/ponto/services/fechamento_lista.py:81`, `app/folha/portas_retencao.py:96`.

### 9. Dublês e vocabulário

`nome` e `motivo` são inicializados na criação de cada item, antes das saídas antecipadas. O rótulo de HE é constante do módulo real. Os dublês corrigidos reproduzem esse contrato. `app/folha/export.py:876`, `app/folha/export.py:954`.

A c3 acrescenta o motivo coerente com a batida sem par. A c6 passa a cobrar o callback recebido nas duas chamadas. `app/ponto/tests/test_atela_pergunta_sem_par.py:329`, `app/ponto/tests/test_resolver_passa_na_frente.py:476`.

A mudança de oito para nove tipos é autorizada pela inclusão de Hora extra. A igualdade da soma de bloqueados continua exigida. `app/docs/CORTES.md:690`, `app/folha/tests/test_retrato_folha_quadros.py:1085`.

### 10. Os cinco bloqueios do laudo c3

| Bloqueio anterior | Cura na cópia | Teste que morde | Resultado | [nao verificado]
|---|---|---|---|
| B1 — Segunda geração | `app/folha/export.py:1119` | `test_segundo_txt_e_previa_ainda_retem_a_he_da_primeira_geracao`, linha 318 | Cura o caso nominal, sujeita aos atuais B4–B5. |
| B2 — Medição × retrato | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:260` | `test_medicao_confere_o_builder_de_quem_sai_da_retencao_na_relavra`, linha 328 | Cura durante a medição. Permanece o atual B1. |
| B3 — Batida × POST | `app/ponto/registro_batida.py:264` | `test_relavra_por_evento_entre_medicao_e_post_retem_sem_novo_carimbo`, linha 372 | Cura sequencial. Permanece a corrida do atual B2. |
| B4 — Ranking sem link | `app/templates/relatorios/ranking_furos.html:79` | `test_leitores_publicam_titulo_dono_e_destino_da_gestao`, linha 530 | HTML curado. PDF com atual B7. |
| B5 — Prévia vazia | `app/folha/previa.py:117` | `test_previa_da_proposta_mostra_he_com_jornada_completa`, linha 409 | Cura presente no HTML e CSV. |

Os cinco testes estão em `app/folha/tests/test_he_retem_so_o_colab.py`. Morte individual dos mutantes [nao verificado].

### 11. Chave do registro 10

A normalização é a mesma. O juiz faz `strip()` e `zfill(10)`, o gerador escreve esse código e o parser devolve as posições 2 a 12. `app/folha/export.py:957`, `app/folha/export.py:1125`, `app/folha/export.py:841`, `app/folha/export.py:251`.

- Código vazio sai antes da HE por `sem_codigo_dominio`. `app/folha/export.py:989`.
- Matrícula repetida entre empresas fica isolada pela consulta do TXT vigente da empresa. `app/folha/export.py:698`.
- Repetição ou reutilização dentro da mesma empresa produz o B5.

### 12. Exceção e custo da relavra na batida

Uma exceção comum da relavra é capturada dentro do callback e convertida em warning. Falhas de importação, assinatura ou agendamento também são capturadas. Por esse caminho, a batida permanece gravada. `app/ponto/registro_batida.py:223`, `app/ponto/registro_batida.py:244`, `app/ponto/services/fechamento.py:2205`, `app/ponto/services/fechamento.py:2217`.

O acréscimo de custo inclui trava do snapshot, consulta das decisões, montagem de um espelho completo e atualização da coleção do retrato por competência efetivamente recalculada. `app/ponto/services/he_pendente_lavrado.py:292`, `app/ponto/services/he_pendente_lavrado.py:298`, `app/ponto/services/he_pendente_lavrado.py:82`.

Latência adicional medida e comportamento sob contenção [nao verificado].

### 13. Segunda mudança do retrato

O `RuntimeError` é capturado pelo comando. A tentativa passa a `FALHOU`, com o motivo registrado. Na tela, o usuário recebe a mensagem genérica de falha, com orientação de nova tentativa e suporte se repetir. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:270`, `app/folha/porta_export.py:1091`, `app/folha/porta_export.py:939`.

As duas atualizações do retrato podem ter sido efetivadas, pois cada `continue` sai normalmente do `atomic`. O novo carimbo não é gravado, porque `concluir` não é alcançado. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`.

### 14. Dublê da c5

O selo da c5 testa a agregação da saída do comando. A simulação de `atomic` e `_atualizar_retrato_he=False` evita a fronteira de escrita naquele `SimpleTestCase`. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:111`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134`.

Há cobertura com banco, comando, transação, medição e escritores reais nos testes das linhas 328, 348 e 364. Os fornecedores da apuração são simulados. `app/folha/tests/test_he_retem_so_o_colab.py:106`.

A c5 não constitui bloqueio independente. A falha de cobertura relevante está na liberação posterior ao carimbo, B1.

## Extra c6 — Censo de `recalcular_por_evento`

Encontrei uma definição de produção. Ela aceita `apos_lavra=None`. `app/ponto/services/fechamento.py:2145`.

Chamadores e wrappers de produção:

| Caminho | Local |
|---|---|
| Batida e alteração de batida, `_fechamento_por_evento` | `app/ponto/registro_batida.py:254` |
| Exclusão de batida | `app/ponto/registro_batida.py:433` |
| Decisão de HE | `app/ponto/portas/he.py:250` |
| Revogação da recusa do sistema | `app/ponto/portas/he.py:549` |
| Agenda mensal das células | `app/ponto/portas/celula.py:1387` |
| Lavra de célula | `app/ponto/portas/celula.py:1546` |
| Aceite de folga | `app/chamados/services/validacao.py:635` |
| Validação da pergunta | `app/chamados/services/validacao.py:816` |
| Wrapper do callback mensal | `app/ponto/services/fechamento.py:2214`, `app/ponto/services/efeito_mensal.py:6` |

Dublês e wrappers específicos encontrados:

- `app/ponto/tests/test_resolver_passa_na_frente.py:461` aceita `apos_lavra` e verifica o valor recebido.
- `app/ponto/tests/test_feriado_l097_c11.py:376` aceita `apos_lavra` no cenário específico de revogação.
- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80` carrega a função real.
- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:178` carrega a função real.
- `app/chamados/tests/test_e4b_c4v7_memoria.py:212` carrega a função real.
- `app/ponto/tests/test_f4e_ordem_batida.py:483` utiliza `wraps` da função real.
- `app/ponto/tests/test_resolver_f1a.py:141` utiliza `Mock`, com efeito que aceita argumentos arbitrários na linha 268.

Nenhum incompatível de produção encontrado no censo da cópia. A assinatura nova da c6 está correta. Execução da inteira [nao verificado].

## Fila

1. Medir o custo adicional por batida, inclusive com o cadastro desligado. `app/ponto/services/he_pendente_lavrado.py:298`.
2. Conferir transferência concorrente entre empresas durante a relavra. A busca dos colaboradores desatualizados utiliza IDs sem confirmar novamente a empresa original. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:57`.
3. Conferir o DIFF da medição com cadastro desligado, especialmente a exclusão de colaboradores desligados. `app/folha/porta_export.py:541`.
4. Certificar a inteira, os mutantes individualmente e o PRONTO das três empresas com os 18 dias exigidos pelo aval. `app/docs/CORTES.md:690`. [nao verificado].

O recorte fornecido registra 101 testes verdes e RED combinado de 7 falhas e 24 erros. Esse resultado não individualiza a morte dos mutantes. A comprovação da suíte inteira e da sonda nominal de produção permanece [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos oito bloqueios.** `CLAUDE.md:162`.

## 17/12 23:56 · sessao 174a164dfa41 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t6 | onde: app/ponto/tests/test_contract_no_batida_date.py:401

Removida exclusivamente a entrada obsoleta do contrato.

**Causa:** a expressão desapareceu de `parear_turnos`. As chamadas restantes estão em `ponto/turnos.py:1221`, `:1229` e `:1253`. O índice depende da expressão AST, conforme `ponto/tests/test_contract_no_batida_date.py:121-128`.

**RED:** `test_registro_por_sitio` reproduziu a falha antes da remoção e passou depois dela, usando `unittest.TestCase` em memória. Execução com Django [nao verificado]. [nao verificado]

**Mutante aplicável:** restaura o registro obsoleto e derruba o mesmo teste. [nao verificado]

```diff
--- a/app/ponto/tests/test_contract_no_batida_date.py
+++ b/app/ponto/tests/test_contract_no_batida_date.py
@@ -400,2 +400,3 @@
 P | parear_turnos._vespera | 1 | data_local(t.saida.timestamp) | Geometria, elegibilidade de marcos ou tetos internos do pareador.
+P | parear_turnos | 1 | timezone.localdate(cur['entrada'].timestamp) | Geometria, elegibilidade de marcos ou tetos internos do pareador.
 P | papel_por_minuto_da_ata | 1 | timestamp__date__range=(ini, fim) | Carga de ata, batidas ou turnos com borda, dentro da autoridade.
```

Mensagem preparada para o commit único, cuja execução está proibida pelo brief. [nao verificado]

```text
Retira registro obsoleto do contrato de data da batida

LEI-AKITA: padrao=n/a (instrumento)
OBRA: MOTOR-LE-O-TURNO
```

## 17/12 23:53 · sessao 167b7f3ef603 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: identificar o dono da trava e medir com commit real | onde: app/folha/export.py:612

## 1. Quem é o PID 810576?

**É uma sessão bloqueadora externa ao conjunto conhecido do roteiro.** Seu programa de origem permanece [nao verificado]. Foram 527,1 s estimados de bloqueio em 16 aquisições, com `application_name` vazio. Os PIDs conhecidos do roteiro são 811670 e 811673. (`x_1_bloqueadores_v4.md:9,82-93`)

### Pela porta da batida

| Caminho | Constatação |
|---|---|
| `registrar_batida` | Criação ORM seguida do agendamento do fechamento. `app/ponto/registro_batida.py:222-262` |
| Cartório | Executado sincronamente pelo `post_save`. `app/ponto/signals.py:97-114,167-171` |
| Mensal | `on_commit(_rodar)` chama diretamente o recálculo. `app/ponto/services/fechamento.py:2178-2216` |
| Travas | Empresa → colaborador, na conexão transacional corrente. `app/ponto/services/cartorio.py:1064-1091`, `app/ponto/services/fechamento.py:2243-2263` |

Nenhuma abertura de outra conexão escritora foi encontrada nesses caminhos. O `threading.local()` do cartório guarda contexto local. O `atomic(using=...)` do signal contempla savepoint na conexão existente. A configuração SaaS declara apenas o alias `default`. (`app/ponto/services/cartorio.py:37`, `app/ponto/signals.py:97-114`, `app/config/settings/saas.py:83-93`)

### Pelo envelope e instrumento

- `--rodar` executa sequencialmente a guarda, a importação da lavra e o roteiro. (`bin/sombra.sh:136-167,618-628`)
- Preparo, porta e drenagem manual dos callbacks compartilham o atomic exterior, encerrado por rollback. (`decomp_c4.py:2143-2232`)
- O observador possui conexão independente, declarada somente leitura, com seu PID registrado no conjunto conhecido do roteiro. (`x_2`, função `Observador.abrir`, linha [nao verificado]; `x_1_bloqueadores_v4.md:9`)

**Há um candidato concreto a concorrência na sombra.** `bin/r5_idempotencia_frota.sh:7-27` abre diretamente um container sem adquirir o `flock` da sombra e executa cartório e fechamento mensal, alcançando a trava da Empresa. Sua execução durante a v4 e sua identidade com 810576 são [nao verificado]. (`bin/r5_idempotencia_frota.py:104-119`, `app/ponto/services/cartorio.py:1064-1091`)

**Os `xact_start` coincidem com o início das batidas?** [nao verificado]. O extrato agrega seis timestamps distintos em 16 aquisições, sem associação temporal absoluta por batida. O roteiro utiliza relógio monotônico e tempos relativos. (`x_1_bloqueadores_v4.md:13-93`, `decomp_c4.py:2112,2352`)

## 2. A espera acontece em PROD?

A v4 demonstra bloqueio **na sombra**.

| Fase | Segundos |
|---|---:|
| Aquisição da trava da Empresa | 529,38 |
| Bloqueio estimado pelo PID 810576 | 527,1 |
| Mensal | 47,15 |
| Cartório | 30,19 |

Fonte: `x_1_bloqueadores_v4.md:7,82-93`.

O SQL registrado do bloqueador é recortado. A identidade do escritor, o comando que originalmente adquiriu a trava e sua cadeia de bloqueio permanecem [nao verificado].

O mecanismo de disputa existe no código vivo, pois cartório e mensal adquirem a mesma trava da Empresa. Sua contribuição causal à latência em PROD permanece [nao verificado]. (`app/ponto/services/cartorio.py:1067`, `app/ponto/services/fechamento.py:2256`, `app/folha/export.py:612-613`, `x_1_bloqueadores_v4.md:9`)

**Faltam três passos:**

1. Repetir em sombra isolada, com fotografia anterior e commit efetivo. Identificar todas as conexões, registrar início absoluto de cada batida e capturar a posse e a espera em `pg_locks`. (`decomp_c4.py:2143-2232`) [nao verificado]
2. Correlacionar em PROD, por sonda de leitura, PID, empresa, request ou comando, aquisição e liberação da trava. Causa em PROD [nao verificado]. (`app/folha/export.py:599-627`)
3. Estratificar o alcance causal por colaborador e dia no universo integral, conferindo a competência anterior. O estrato lento continua incompleto. (`x_1_bloqueadores_v4.md:5,9`, `app/docs/CORTES.md:713`)

## 3. ENTRADA-DE-OBRA

**Obra registrada, abertura da cura pendente.** (`app/docs/BACKLOG.md:819`, `CLAUDE.md:233-239`)

| Pergunta | Resposta |
|---|---|
| **JÁ FAZ?** | O mensal recalcula e deduplica competências. A execução fora da pilha é candidata. `app/ponto/services/fechamento.py:2178-2216` |
| **QUANTO AFETA?** | Houve 68 batidas medidas entre 931 do universo. Alcance causal em PROD [nao verificado]. `x_1_bloqueadores_v4.md:5,9` |
| **CABE NA ORIGEM?** | Sítio candidato no agendamento de `recalcular_por_evento`, chamado pela porta da batida. Sua eficácia sobre a contenção depende da identificação do bloqueador. `app/ponto/registro_batida.py:254-262` |

O padrão candidato é **Transactional Outbox — O-OUTBOX**. Já existem `EventoCelula`, `pedido_recalculo`, `recalculado_em` e consumidor financeiro para regenerações. O reaproveitamento deve ser avaliado no contrato de entrada do padrão. (`app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10-22`, `app/escala/models.py:1987-2017`, `app/chamados/reconciliador.py:1635-1660`)

**Decisão pela lei viva:** medir a identidade e a posse do bloqueador antes de abrir a cura. (`CLAUDE.md:233-239`, `app/docs/CORTES.md:713`)

Somente leitura. Linhas do roteiro contadas a partir do anexo. Hash Git da cópia [nao verificado].

## 17/12 23:53 · sessao a0f498214b87 · - · - · origem=Ronald (tmux)

**PID 810576 permanece sem identidade confirmada.** O anexo identifica uma sessão externa aos PIDs conhecidos do roteiro, com 527,1 s estimados de bloqueio em 16 aquisições (`x_1_bloqueadores_v4.md:85-93`).

- A execução normal do envelope é sequencial. A guarda consulta `current_database()`, a lavra importa snapshots em processo separado e termina antes da execução do roteiro (`bin/sombra.sh:80,136-167,182-192,618-628`).
- O observador utiliza uma conexão independente identificada em `PIDS_ROTEIRO`, com autocommit e leitura exclusiva. O preparo, a porta e a drenagem executam no mesmo atomic exterior (`x_2`, `Observador.abrir`, linha [nao verificado], `decomp_c4.py:2143-2232`).
- Existe um caminho concorrente concreto na cópia, `bin/r5_idempotencia_frota.sh:7-27`, que executa diretamente na sombra sem adquirir o flock. Ele chama cartório e fechamento (`bin/r5_idempotencia_frota.py:104-119`), alcançando a trava da Empresa (`app/ponto/management/commands/processar_cartorio.py:55-70`, `app/ponto/services/cartorio.py:1064-1091`). Sua execução contemporânea ao roteiro e sua identidade com 810576 permanecem [nao verificado].
- A coincidência entre `xact_start` e os inícios das batidas está [nao verificado]. O extrato agrega os timestamps do bloqueador, enquanto o roteiro utiliza `perf_counter()` e emite tempos relativos (`x_1_bloqueadores_v4.md:14-93`, `decomp_c4.py:2112,2352`).

A próxima medida precisa identificar a origem da conexão, correlacionar ambos os lados da espera por timestamp absoluto e caracterizar a trava disputada. A ocorrência e frequência do mesmo fenômeno em produção continuam [nao verificado].

As referências de `decomp_c4.py` foram contadas a partir do texto fornecido e ancoradas na linha 2493 registrada no anexo. Não houve escrita em arquivos.

## 17/12 23:51 · sessao 0ccfa8e6471d · - · - · origem=Ronald (tmux)

- A porta `registrar_batida` executa a criação ORM e o agendamento mensal sequencialmente. O cartório roda síncrono no `post_save`, e o mensal usa `on_commit`, cujo callback chama o recálculo diretamente. (`app/ponto/registro_batida.py:222-230,254-262`, `app/ponto/signals.py:97-114,167-171`, `app/ponto/services/fechamento.py:2178-2216`)
- Os dois caminhos adquirem Empresa → Colaborador usando `transaction.atomic()` na conexão corrente. As sentinelas são registros nessa própria fila transacional. (`app/ponto/services/cartorio.py:1064-1091`, `app/ponto/services/fechamento.py:2243-2263`, `app/folha/export.py:599-627`, `app/chamados/models.py:3196-3203`)
- O `atomic(using=...)` dos signals condiciona-se a uma conexão previamente em atomic, e o signal da batida deixa esse argumento no padrão `None`. `threading.local()` do cartório guarda contexto local. A configuração SaaS tem somente `default`, cujo banco é substituído pela sombra. (`app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:34-37`, `app/config/settings/saas.py:83-93`, `app/config/settings/sombra.py:47-51`)
- Há subprocesso em `fechamento.py` para trancar período, acionado pela view administrativa, sem caminho encontrado a partir da batida. (`app/ponto/services/fechamento.py:1706,1725-1734`, `app/chamados/services/competencia_trancada.py:305-326`, `app/ponto/views.py:1391`)
- A busca e leitura da pilha nomeada não encontraram abertura de outra conexão escritora. Identidade funcional do PID 810576, SQL que adquiriu a trava e correlação temporal de seus `xact_start` com cada batida permanecem [nao verificado].

## 17/12 23:51 · sessao 11d0d3b4254a · - · - · origem=Ronald (tmux)

**Obra registrada, entrada da cura pendente.** O BACKLOG já identifica o fechamento inline como candidato ao O-OUTBOX e exige medir a latência real em produção antes de propor mudança. (`app/docs/BACKLOG.md:819`)

- **Já faz?** O fechamento mensal calcula e deduplica competências, mas ainda agenda a execução via `on_commit`. (`app/ponto/services/fechamento.py:2178-2216`)
- **Quanto afeta?** A espera em produção e o alcance causal por colaborador e dia permanecem [nao verificado]. A ENTRADA-DE-OBRA exige alcance medido, e o corte vigente exige estratificação causal no universo integral, com conferência na competência anterior. (`CLAUDE.md:233-239`, `app/docs/CORTES.md:713`)
- **Cabe na origem?** O sítio candidato é o agendamento em `recalcular_por_evento`, chamado pela porta da batida e também pela lavra da célula. (`app/ponto/registro_batida.py:254-262`, `app/ponto/services/fechamento.py:2178-2216`, `app/ponto/portas/celula.py:1526-1546`)

O padrão é **Transactional Outbox — O-OUTBOX**. Já existem o escritor `emitir_evento_celula`, os campos `pedido_recalculo` e `recalculado_em`, e o consumidor financeiro de regenerações, que reaproveita `recalcular_fechamento_mes`. A migração do fechamento da batida para esse mecanismo é candidata, com identidade do fato, atomicidade e idempotência a demonstrar. (`app/docs/GLOSSARIO.md:17`, `app/ponto/portas/celula.py:1488-1514`, `app/escala/models.py:1987-2017`, `app/chamados/reconciliador.py:1591-1592,1635-1660`)

O plano exige contrato de entrada com tabela, chave de idempotência, consumidores e vigias, custo antes/depois pela porta real e capacidade de processamento. (`app/docs/PLANO-PADROES.md:10,15-22`)

## 17/12 23:50 · sessao 1e7c1425df69 · O122-ETAPA-2 · construtor · origem=Code

**O122-ETAPA-2 c9 — cura entregue na cópia.**

- **B1:** busca pelo nome canônico, descritor do desenho e horários das pausas, mantendo a proteção do cadastro legado. `app/core/templatetags/hasner_filters.py:212`
- **B2:** aviso com os tipos inalcançáveis, suas pessoas e respectivos contadores. `app/escala/views.py:236` · `app/templates/escala/_tipos_resultado.html:66`

**RED-CERTO**

- `m18_busca_sem_texto_exibido_e_canonico` restaura a busca reduzida da c8. Selo em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:398`.
- `m19_omitir_tipos_inalcancaveis` suprime o aviso, mantendo a divergência do contador. Selo em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:251`.

A sonda em memória reproduziu ambos os defeitos na c8 e nos respectivos mutantes. Os dois diffs passaram no `git apply --check`. `app/r.md:11`

A suíte Django, os REDs executados e a aplicação de m01–m17 permanecem **[nao verificado]**. `app/r.md:9`

Mutantes e mensagem do commit único com `LEI-AKITA` entregues em [r.md](/home/ronald/wt-codex-o122-etapa-2-234358/app/r.md). [nao verificado]

## 17/12 23:44 · sessao 131b3e307dd4 · O122-ETAPA-2 · sonda · origem=Code

RESUMO: verde | proximo: registrar zero afetados | onde: CLAUDE.md:235 [nao verificado]

**Catálogo:** 408 tipos. **Universo hoje:** 573 colaboradores.

| Ocorrência | Tipos | IDs tipos | Colabs hoje | IDs colabs |
|---|---:|---|---:|---|
| Hierarquia cíclica | 0 | [] | 0 | [] |
| Inalcançáveis por ciclo | 0 | [] | 0 | [] |
| Dias fora de 0..6 | 0 | [] | 0 | [] |
| CSV ilegível | 0 | [] | 0 | [] |
| **Total afetados** | **0** | **[]** | **0** | **[]** |

Fonte de todos os números: saída raspada fornecida. Reexecução em produção [nao verificado].

**L-099:** Sim. Abaixo de 10 colabs e sem dinheiro errado já exportado, o cadastral segue para correção ou lista do admin/DP (`CLAUDE.md:235-236`, `app/docs/ESTRUTURAL.md:38-39`). Dinheiro exportado [nao verificado].

## 17/12 23:43 · sessao 67e26363a1b8 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: reduzir escopo e colher sonda | onde: app/escala/views.py:98

## 1. Origem dos bloqueios

| Bloqueio | Veredito | Prova na main |
|---|---|---|
| B1 — Busca perde termos pesquisáveis | Regressão da obra. A c8 acrescentou uma perda à que já existia na c7. | `app/templates/escala/tipos_lista.html:116` e `:218` |
| B2 — Hierarquia cíclica invisível | Defeito cadastral preexistente. | `app/escala/models.py:383` e `app/templates/escala/tipos_lista.html:82` |
| B2 — Contador diverge da árvore | Regressão de apresentação introduzida pela obra. | `app/escala/views.py:91` (main) e `:232` (c8, x_6) |

**B1.** Na main, as filhas eram pesquisadas pelo nome canônico, enquanto as raízes eram pesquisadas pelo texto do cabeçalho. A c8 perde composições como `Equipe · Semanal`, além de continuar omitindo o descritor do desenho e os horários das pausas. `app/templates/escala/tipos_lista.html:116` e `:218` · `app/static/js/hasner-filter.js:37` · `app/core/templatetags/hasner_filters.py:108` e `:218`

Há uma distinção importante. `Equipe · Semanal` era uma composição pesquisável do nome canônico. O rótulo visual apresenta primeiro a pílula do ciclo e depois o apelido. `app/escala/models.py:436` · `app/core/templatetags/hasner_filters.py:85`

**B2.** A main já omitia tipos pertencentes a ciclos porque começava exclusivamente pelas raízes sem pai. A c8 passou a incluir essas pessoas no contador universal, criando a divergência da L1. `app/templates/escala/tipos_lista.html:82` e `:114` · `app/escala/views.py:168` e `:232` (c8, x_6) · `app/docs/LEIS-UI.md:12`

O dono do cadastro cíclico é **CADASTRO**, pela L-099. A origem permite o contraexemplo porque `_validar_hierarquia()` verifica o ciclo e o nível do pai, porém omite a comparação de PK. A porta do admin chega a `save()`. Reprodução efetiva pelo admin [nao verificado]. `app/escala/models.py:383` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:379` · `app/docs/LEIS.md:124`

## 2. QUANTO AFETA?

| Medida | Resultado |
|---|---|
| Mudança geral de contagem da obra | 5 colabs e 5 tipos (`app/docs/BACKLOG.md:1916`) |
| Tipos com hierarquia cíclica | [nao verificado] |
| Tipos com dias fora de 0..6 | [nao verificado] |
| Colabs atingidos pelos bloqueios | [nao verificado] |
| Minutos de folha alterados diretamente pelos GETs, por competência | 0 (`app/escala/views.py:187` e `:274`, c8, x_6) |
| Dinheiro anteriormente exportado errado por esses cadastros | [nao verificado] |

Os cinco colabs medidos correspondem à mudança geral de contagem da obra. A exposição específica aos dois bloqueios permanece [nao verificado]. `app/docs/BACKLOG.md:1916`

**Sonda avulsa, somente leitura.** Conta membros dos ciclos, tipos cuja cadeia de pais termina em ciclo e dias inválidos. Mede a população pela mesma juíza utilizada pela obra. `app/escala/models.py:146` e `:410` · `app/escala/alimentacao.py:332`

```python
from django.utils import timezone
from colaboradores.models import Colaborador
from escala.models import TipoEscala
from escala.alimentacao import vinculos_do_dia_carregado

tipos = list(TipoEscala.objects.values_list(
    "pk", "template_pai_id", "dias_trabalho_semana"
))
pais = {pk: pai for pk, pai, _ in tipos}

ciclos = set()
inalcancaveis = set()
fora = set()
ilegiveis = set()

for pk, _, csv in tipos:
    caminho = []
    visitados = {}
    atual = pk

    while atual in pais and atual not in visitados:
        visitados[atual] = len(caminho)
        caminho.append(atual)
        atual = pais[atual]

    if atual in visitados:
        ciclos.update(caminho[visitados[atual]:])
        inalcancaveis.add(pk)

    for trecho in (csv or "").split(","):
        if not trecho.strip():
            continue
        try:
            dia = int(trecho)
        except ValueError:
            ilegiveis.add(pk)
            continue
        if not 0 <= dia <= 6:
            fora.add(pk)

vinculos = vinculos_do_dia_carregado(
    Colaborador.objects.values_list("pk", flat=True),
    timezone.localdate(),
)

def resumo(ids):
    colabs = {
        cid for cid, v in vinculos.items()
        if v is not None and v.tipo_escala_id in ids
    }
    return {
        "tipos": len(ids),
        "ids_tipos": sorted(ids),
        "colabs_hoje": len(colabs),
        "ids_colabs": sorted(colabs),
    }

print({
    "total_catalogo": len(tipos),
    "universo_hoje": sum(v is not None for v in vinculos.values()),
    "membros_de_ciclo": resumo(ciclos),
    "inalcancaveis_por_ciclo": resumo(inalcancaveis),
    "dias_fora_0_6": resumo(fora),
    "csv_ilegivel": resumo(ilegiveis),
    "total_afetados": resumo(inalcancaveis | fora | ilegiveis),
})
```

Resultado da sonda [nao verificado].

## 3. Decisão pela lei viva

**Reduzir o escopo.** O terceiro laço deve aplicar a MENOS-E-MAIS e devolver os defeitos cadastrais ao seu dono. O corte quantitativo depende da sonda. A c8 permanece bloqueada até a medida e a resolução das regressões de apresentação. `CLAUDE.md:162`, `:168`, `:175` e `:233` · `app/docs/CORTES.md:706`

- **B1 fica na obra.** A busca deve incluir o texto efetivamente exibido da escala e preservar as composições anteriormente pesquisáveis. A fonte é `nome_canonico_partes()`, pelo leitor protegido `rotulo_escala_texto()`, incluindo os descritores de `rotulo_do_desenho()` e os horários de `pausas_cadastradas()`. Preservar a captura de exceção e o retorno do nome cadastrado ou descrição. `app/core/templatetags/hasner_filters.py:79`, `:108` e `:209` · `app/escala/servico_jornada.py:167` · `app/escala/models.py:271`
- **B2 cadastral sai da obra.** IDs encontrados seguem para a lista do admin pela L-099. Registrar no BACKLOG a trava na origem, com recusa de `self.pk == self.template_pai_id` em `_validar_hierarquia()`. A mesma destinação vale para a regularização dos CSVs legados. `app/docs/LEIS.md:124` · `CLAUDE.md:175` · `app/escala/models.py:383`
- **B2 estrutural fica restrito à L1.** Um aviso simples com os tipos inalcançáveis e suas pessoas, lidos do agrupamento existente, basta para preservar a igualdade entre contador e universo, dispensando reconstrução cadastral da hierarquia pela tela. `app/docs/LEIS-UI.md:12` · `app/escala/views.py:199` e `:232` (c8, x_6)

A redução de escopo decorre da origem cadastral demonstrada. A aplicação do limite de dez colabs exige a medida ainda pendente, conforme o aval. `app/docs/CORTES.md:706` · `CLAUDE.md:233`

**DECIDIDO PELA LEI 7b: reduzir | contestavel**

Fundamento também na L-099 e na L-117. `app/docs/LEIS.md:124` e `:140`

Conferência exclusivamente em leitura. A cópia corresponde aos trechos anteriores às alterações do diff x_6. Identidade criptográfica do hash [nao verificado].

## 17/12 23:39 · sessao 1ebb0beb616d · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: preservar a busca pelo texto visível e fechar a divergência da árvore | onde: app/escala/views.py:98

## 1. Veredito da c8

**O bloqueio específico da c7 está curado.** A busca passou a chamar `rotulo_escala_texto()`, que captura a exceção de `nome_canonico_partes()` e recupera o nome cadastrado ou a descrição. A proteção alcança lista, fragmento e JSON pelo agrupador comum. `app/escala/views.py:98` · `app/core/templatetags/hasner_filters.py:209` · `app/escala/views.py:276`

O RED fornecido registra 32 testes verdes na candidata e três erros ao retirar a cura, todos no teste do cadastro legado. O contraexemplo corresponde ao acesso a `_WD[7]` da implementação anterior. Tracebacks completos e reexecução independente [nao verificado]. `x_9_red.txt:1` · `app/escala/models.py:434` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`

### BLOQUEIO 1 — A busca perdeu texto pesquisável que continua visível

O construtor está correto quanto à mudança de composição:

| Consulta | Antes, c7 | c8 |
|---|---|---|
| `Equipe · Semanal` | Casa | Pode deixar de casar |
| `12x36 · 08:00-12:00` | Casa | Pode deixar de casar |
| `Seg/Dom 08:00-12:00` | Casa | Continua casando |
| `AUTO-GERENCIADA` | Ausente do nome canônico padrão | Passa a casar |

`app/escala/models.py:436` · `app/escala/models.py:495` · `app/core/templatetags/hasner_filters.py:218`

A perda das duas primeiras composições decorre da decisão expressa do laço. Há, porém, uma regressão adicional da obra inteira contra a main.

A busca antiga das **raízes** recorria ao texto visível do cabeçalho. A candidata pesquisa código, nome, descrição, apelido, ciclo e `rotulo_escala_texto()`. Esse leitor omite o descritor do desenho e os horários das pausas. `x_1_diff.txt:1` (hunk de `tipos_lista.html`, função `buscaGlobalEscalas`) · `app/static/js/hasner-filter.js:37` · `app/escala/views.py:96` · `app/core/templatetags/hasner_filters.py:218`

Contraexemplo com uma raiz cujo nome cadastrado seja `Equipe`:

- A tela mostra `Jornada continua`, produzido pelo desenho do turno.
- A busca antiga encontrava esse texto no cabeçalho.
- A busca atual por `Jornada continua` deixa de encontrar a escala quando seus campos cadastrais não contêm a expressão.

O mesmo acontece com o horário de pausa exibido no rótulo. A c8 acrescenta a palavra `PAUSA`, mas omite seus horários. `app/escala/servico_jornada.py:167` · `app/templates/escala/_tipos_resultado.html:17` · `app/core/templatetags/hasner_filters.py:98` · `app/core/templatetags/hasner_filters.py:218`

Essa perda já estava na c7 e permanece na c8. Cabe preservar a proteção do cadastro legado e selar os termos visíveis que anteriormente eram pesquisáveis. `CLAUDE.md:162`

### Ainda existe caminho para 500?

- Nas três leituras examinadas, não encontrei chamada direta desprotegida de `nome_canonico()`. O nome visual e o textual protegem a leitura das partes. `app/core/templatetags/hasner_filters.py:79` · `app/core/templatetags/hasner_filters.py:214`
- O dia semanal legado `7` já não derruba essas leituras pelo erro da c7. `app/escala/views.py:98`
- O quadro DP captura erros de validação e de interpretação do CSV, apresentando o problema cadastral. `app/relatorios/pendencias.py:150`
- Permanece a chamada desprotegida em `TipoEscala.__str__()`, fora do caminho identificado das três leituras. `app/escala/models.py:937`
- Há possibilidade de `KeyError` se um posto desaparecer entre o carregamento dos vínculos e o dos postos. A referência é protegida e o admin de postos é somente leitura. Porta de produção que concretize essa corrida e ocorrência de 500 na frota [nao verificado]. `app/escala/views.py:118` · `app/escala/views.py:125` · `app/escala/models.py:1009` · `app/colaboradores/admin.py:33`

## 2. Universo de pessoas

O universo corresponde ao contrato da obra, que é a existência de vínculo decidido pela juíza do dia. `app/docs/BACKLOG.md:1913` · `app/escala/views.py:115`

| Caso | Resultado |
|---|---|
| Desligado | Conta enquanto houver vínculo decidido para hoje. |
| Afastado | Conta se houver vínculo decidido. |
| Sem vínculo | Fica fora. |
| Dois vínculos, sem geradora | Vence o maior par `(ativa, data_inicio)` entre os vigentes. |
| Célula com outra escala geradora válida | Conta na escala da geradora. |
| Geradora pertencente a outra pessoa | A juíza devolve `None`. |
| Vínculo futuro | Fica fora. |
| Encerrado antes de hoje | Fica fora. |
| Encerrado hoje | Ainda conta. |

`app/escala/views.py:115` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:224` · `app/escala/alimentacao.py:281` · `app/escala/alimentacao.py:294`

O desligamento normalmente encerra os vínculos iniciados, preservando eventuais vínculos futuros para correção cadastral. A tela, corretamente, continua perguntando à juíza. `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853`

A medida fornecida registra **5 pessoas e 5 tipos com contagem alterada**. Causas individuais, situação dessas pessoas e universo total da frota [nao verificado]. `x_4_medida.txt:3`

## 3. Filtro

Praça E posto do vínculo decidido E `q`. O recorte utiliza o aplicador universal. `app/escala/views.py:126` · `app/escala/views.py:135` · `app/core/filtro.py:181`

| Entrada | Comportamento |
|---|---|
| Posto inexistente ou inválido | Zero pessoas. |
| Praça incompatível com posto | Zero pessoas. |
| `q` com acento | Comparação em maiúsculas, preservando acentos. |
| Apenas espaços | Filtro descartado. |
| Aspas | Caracteres literais, sem interpretação especial. |
| Um ou dois dígitos até 23 | Faixa da hora inicial exclusivamente. |
| Dois termos separados | Exige trecho contínuo na busca textual. |

`app/core/filtro.py:68` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/escala/views.py:140`

A busca antiga dobrava acentos e aceitava termos separados. A semântica textual atual acompanha o aplicador universal. A interpretação horária conserva a decisão da c3 e a faixa do JS anterior. `app/static/js/hasner-filter.js:4` · `app/escala/views.py:101` · `x_2_brief.md:18`

## 4. Partial compartilhado

Localizei três consumidores:

- Plano de Escalas — `app/templates/escala/tipos_lista.html:71`
- Drawer do Holerite — `app/templates/holerite/_drawer_celula.html:49`
- Retrato da Folha — `app/templates/folha/retrato_folha.html:50`

Somente o Plano fornece as chaves novas para ocultação dos campos e alteração do rótulo. As outras telas conservam os valores padrão pelo próprio template. Comparação renderizada independente [nao verificado]. `app/escala/views.py:230` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/templates/core/_filtro_campos.html:101`

## 5. JS, IDs e funcionalidades retiradas

A busca na árvore não encontrou outro leitor executável de `toggleRaiz`, `toggleForm`, `buscaGlobalEscalas`, `filtrarFilhos`, `abrirColabs`, `ativarLinha` ou `_escalaAbaColabs`. Os testes conhecidos que dependem de `form-raiz-*` e `filho-row-*` continuam atendidos. `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/_tipos_resultado.html:31`

| Funcionalidade | Estado na c8 |
|---|---|
| Lembrar grupos abertos | Preservada, com a mesma chave de armazenamento. |
| Busca por horário | Preservada. |
| Busca dentro do grupo | Retirada por decisão expressa da c3. |
| Dica visível sobre busca horária | Retirada. |
| Clique genérico na linha | Retirado. O contador fornece a navegação. |

`app/templates/escala/tipos_lista.html:89` · `app/escala/views.py:101` · `app/templates/escala/_tipos_resultado.html:33` · `app/templates/core/_filtro_campos.html:107` · `x_2_brief.md:20`

## 6. Gestos com e sem JS

| Controle | Com JS | Sem JS |
|---|---|---|
| Contador | Solicita fragmento e conserva o estado dos grupos. | Navega pelo `href`. |
| Lápis | Interrompe propagação e abre o wizard. | Navega pelo `href`. |
| `+` | Interrompe propagação e abre o wizard. | Inerte. |
| Lixeira | Executa a confirmação da casa. Fica fora do `summary`. | Navega diretamente ao GET de exclusão. |
| `summary` | Expansão nativa com memória. | Expansão nativa. |

`app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/templates/escala/tipos_lista.html:108`

Os selos do contador verificam grupos abertos, fechados, recarga e troca HTMX. Prova independente dos gestos de lápis, `+`, lixeira e execução sem JS [nao verificado]. `app/escala/tests/test_o122_etapa2_clique.py:194`

## 7. Permissões e dados pessoais

As três leituras exigem `ver_escalas`. Para autenticado sem a ação, lista e JSON comuns retornam 302, enquanto a requisição HTMX retorna 204 com aviso de acesso negado. `app/escala/views.py:187` · `app/escala/views.py:274` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159`

O JSON acrescentou o **posto do vínculo decidido**. O painel apresenta ID, nome, matrícula, empresa e posto. O CPF serve de critério de busca, podendo o valor digitado reaparecer no input, chip e URL do contador. O CPF cadastrado não integra a serialização da pessoa. `app/escala/views.py:279` · `app/templates/escala/_tipos_resultado.html:81` · `app/templates/core/_filtro_campos.html:107` · `app/escala/views.py:226`

## 8. Custo e hierarquia

| Leitura | Consultas de dados previstas |
|---|---:|
| Lista e fragmento | Até 7 |
| Lista DP | Até 8 |
| JSON sem texto | Até 5 |
| JSON textual | Até 6 |

São tetos deduzidos do carregamento em lote, com consultas de catálogo e blocos, além da eventual busca suplementar de geradoras. Os testes excluem consultas da casca. `app/escala/alimentacao.py:354` · `app/escala/views.py:115` · `app/escala/views.py:195` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:480`

A memória cresce com colaboradores, células do dia, vínculos candidatos, postos, tipos e blocos. Mesmo o JSON de uma única escala carrega a população inteira. Quantidade efetiva de consultas, duração e memória em bytes na frota [nao verificado]. `app/escala/views.py:116` · `app/escala/views.py:276`

### BLOQUEIO 2 — L1 violada por hierarquia cíclica

A recursão começa exclusivamente nos tipos com pai nulo. Um ciclo fica inalcançável, portanto não provoca recursão infinita nesse percurso. `app/escala/views.py:168`

Entretanto, um tipo cíclico com uma pessoa vinculada entra em `uso` e em `fu.n`, sem produzir linha na árvore. O contador universal pode mostrar uma pessoa e a árvore mostrar zero. `app/escala/views.py:199` · `app/escala/views.py:225` · `app/escala/views.py:232`

Há ainda uma fragilidade na origem que impede presumir a impossibilidade desse cadastro. `_validar_hierarquia()` compara ciclo e nível do pai, mas não compara seu PK com o PK do próprio tipo. Um tipo raiz pode receber como pai uma instância separadamente carregada dele próprio, ainda com nível zero. O admin oferece o cadastro pela porta que chama `save()`. `app/escala/models.py:382` · `app/escala/models.py:913` · `app/escala/admin.py:24`

A execução desse contraexemplo pelo admin e a existência de ciclos na frota [nao verificado].

Reclassifico a FILA 8 da c7 como bloqueio de consistência da obra. A invisibilidade da hierarquia defeituosa já existia. A divergência com o novo contador universal é introduzida pela candidata. `app/docs/LEIS-UI.md:10` · `app/escala/views.py:232`

## 9. Selos e mutantes

O caderno c8 fornece RED executado para a retirada da proteção do cadastro legado. Para os demais testes, a leitura dos asserts permite identificar os mutantes que devem derrubar. Seus resultados individuais nesta volta [nao verificado]. `x_9_red.txt:1` [nao verificado]

| Teste ou grupo | Mutação combatida | [nao verificado]
|---|---|
| Cadastro legado | Restaurar chamada direta a `nome_canonico()`. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413` |
| Validação dos dias | Retirar recusa de valores fora do domínio ou ilegíveis. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` |
| Wizard | Permitir gravação inválida ou recusar o CSV válido com espaços. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376` |
| Vigência e geradora | Restaurar contagem por `ativa=True` ou ignorar a geradora. `app/escala/tests/test_escala_roster.py:49` |
| Paridade das leituras | Usar posto cadastral ou recortes diferentes. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:118` |
| Criação concorrente | Materializar catálogo antes dos vínculos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:148` |
| Exclusão concorrente | Conservar tipos excluídos na população, no painel ou no total. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` |
| Só em uso | Eliminar raiz que tenha uso próprio ou de filha. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:251` |
| Busca de pessoa e tipo | Retirar abertura de painel, destaque ou pesquisa por código/nome. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:274` |
| Horários | Buscar fim do turno, igualdade de hora ou texto numérico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:309` |
| Dias e horários no nome | Retirar o rótulo pesquisável. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:359` |
| Praça e posto | Retirar uma das condições cumulativas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:441` |
| Virada local | Usar data UTC em lugar da data local. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:451` |
| Lixeira | Decidir exclusivamente pelo uso filtrado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:463` |
| Consultas | Reintroduzir consultas individuais de vínculos ou blocos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:480` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:532` |
| Permissão e URL | Retirar a proteção, fragmento ou endereço navegável do contador. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:560` |
| Seis testes de clique | Retirar memória, preservação durante swap, tratamento de grupo fechado ou condicional de abertura do painel. `app/escala/tests/test_o122_etapa2_clique.py:194` |

**Mutantes e contraexemplos faltantes:**

- Retirar da busca o descritor visível de uma raiz e os horários da pausa, como ocorre atualmente. `app/core/templatetags/hasner_filters.py:148` · `app/escala/views.py:98`
- Manter no total uma pessoa de tipo inalcançável pela árvore. `app/escala/views.py:168` · `app/escala/views.py:232`
- Descartar silenciosamente a pessoa da escala legada inválida. O RED atual busca a escala válida, deixando a legada com contador zero. Falta buscar a própria legada pelo código e exigir sua pessoa. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- Excluir concorrentemente a única pessoa de praça/posto distintos. O cenário atual usa o mesmo posto. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:190`

## 10. Classes de falha e FILA

A contagem diária utiliza a juíza existente, e o relógio é lido na borda. A interpretação numérica de `q` foi expressamente decidida na c3. L1 permanece com o bloqueio acima. L6 usa o aplicador universal e L8 usa o diálogo da casa. L5 depende de medição de duração [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:140` · `app/escala/views.py:190` · `app/escala/views.py:276` · `app/templates/escala/_tipos_resultado.html:50`

**FILA — sete itens:**

1. **Juiz duplicado, L2 e L4.** Elegibilidade da lixeira calculada na apresentação e reconsultada na porta. Controles de escrita continuam visíveis para leitores sem edição. Filha de sistema oferece lápis que recebe 400. `app/escala/views.py:195` · `app/escala/views.py:309` · `app/escala/views_wizard.py:67` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS.** `+` inerte e GET de exclusão sem confirmação, herdados. `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `x_1_diff.txt:1`
3. **L7 e L10.** Legenda embarcada e emojis de lua, cópia e lixeira, herdados. `app/templates/escala/_tipos_resultado.html:42` · `app/templates/escala/_tipos_resultado.html:65`
4. **Relógio legado.** Desvínculo ainda utiliza `datetime.date.today()`. `app/escala/views.py:422`
5. **CSV com leitores divergentes.** A validação aceita vírgula final, enquanto `eh_dia_trabalho()` pode lançar `ValueError`. O campo permanece oculto no wizard, dificultando a correção de legado inválido. `app/escala/models.py:410` · `app/escala/models.py:969` · `app/templates/escala/wizard_tipo_escala.html:21`
6. **Derivação paralela de rótulo no modelo.** Continua existindo diferença entre `nome_canonico()` e `nome_canonico_partes()` para personalizadas sem blocos. A c8 resolveu essa divergência na busca do Plano. `app/escala/models.py:449` · `app/escala/models.py:517` · `app/escala/views.py:98`
7. **Opções fora da população final.** Praça e posto podem sobreviver à exclusão concorrente do último tipo que lhes fornecia pessoa. `app/escala/views.py:120` · `app/escala/views.py:132`

## 11. Portas de gravação de TipoEscala

| Porta | Escrita |
|---|---|
| Wizard, criação e edição | `app/escala/views_wizard.py:108` → `app/escala/services/cadastro_tipo.py:309` |
| Correção de folgas pelo chamado | `app/chamados/services/limbo_folgas.py:92` |
| Admin | `app/escala/admin.py:24` → `app/escala/services/cadastro_tipo.py:379` |
| Cópia | `app/escala/services/cadastro_tipo.py:393` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:84` → `app/escala/services/cadastro_tipo.py:440` |
| Reclassificação | `app/escala/services/cadastro_tipo.py:136` |

Todas essas gravações chegam a `TipoEscala.save()`, que executa `full_clean()`, incluindo `clean()` e `_validar_semanal()`. `app/escala/models.py:356` · `app/escala/models.py:837` · `app/escala/models.py:934`

| Cadastro | Resultado |
|---|---|
| Dias válidos com espaços | Aceito. |
| Dias válidos com vírgula sobrando | Aceito, mantendo o problema do leitor legado. |
| Campo vazio em ciclo não semanal | Aceito. |
| Campo herdado com dias válidos | Aceito em qualquer ciclo. |
| Campo herdado inválido em ciclo não semanal | Recusado, inclusive em edição de outro atributo. |
| Escala antiga com CSV inválido | Edição, cópia e derivação podem ser recusadas. |
| CSV contendo apenas vírgulas | Ainda pode passar pela validação, pois produz conjunto vazio. |

`app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:265` · `app/escala/services/cadastro_tipo.py:406`

O wizard preserva o CSV num campo oculto, portanto a recusa de um CSV inválido legado pode exigir outra porta de correção cadastral. A existência de escala legítima na frota atingida por esse caso [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/views_wizard.py:46`

`update()`, `bulk_create()`, `bulk_update()` e carregamento bruto de fixtures podem contornar `save()`. O próprio RED c8 demonstra a possibilidade por `update()`. Nenhuma porta normal de produção que grave esse CSV por esses caminhos foi identificada na leitura. Fixtures, sementes e quantidade de cadastros afetados [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:423` · `app/escala/tests/test_chokepoint_escala_gate.py:56`

---

Conferência realizada somente em leitura, em série e sem subagentes. A cópia contém a cura e o RED da c8. `app/escala/views.py:98` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`

Identidade criptográfica do HEAD, suíte geral da c8, medidas reais da frota e smoke final do usuário [nao verificado]. [nao verificado]

## 17/12 23:38 · sessao a183e01924f5 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 17/12 23:27 · sessao 02d2d4b3fd9f · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: medir novamente com identificacao do bloqueador e commit real | onde: app/folha/export.py:612

## 1. O que a fase `trava_empresa` mede

**Os 453 segundos estão na aquisição da trava, praticamente todos dentro da execução do SQL.** A função `travar_entrega` executa `Empresa.objects.select_for_update(no_key=True)`, registra a sentinela transacional e retorna. O trabalho do cartório e do fechamento ocorre depois desse retorno. (`app/folha/export.py:599-627`)

O roteiro distingue três tempos:

| Medida | O que cronometra | Referência no anexo x_2 |
|---|---|---|
| `trava_empresa` | Execução de `travar_entrega` | `decomp_c3.py:545-556` |
| `select_for_update_s` | Execução do SQL `FOR NO KEY UPDATE` | `decomp_c3.py:400-415` |
| `posse_empresa_ate_rollback_s` | Do retorno do SQL até o término da transação experimental | `decomp_c3.py:562-565,1430-1436` |

A prova numérica está na batida **183841**:

| Medida | Segundos |
|---|---:|
| Fase `trava_empresa` | 97,220 |
| Primeiro `SELECT FOR NO KEY UPDATE` | 97,219 |
| Reentrada | 0,000575 |
| Posse até rollback | 0,825 |
| Mensal | 0,398 |
| Cartório | 0,262 |

Fonte: `x_1_saida_c3.md:49`.

No agregado, 452,765 dos 452,832 segundos atribuídos à trava estão dentro do executor SQL, correspondendo a **99,985% da fase**. (`x_1_saida_c3.md:74`)

### Quem provocou a demora?

- **Trabalho do cartório ou mensal contabilizado como aquisição:** hipótese descartada. O cronômetro da trava encerra antes desse trabalho e a medição das fases desconta as chamadas internas. (`decomp_c3.py:351-380,545-556`)
- **Transação do próprio preparo:** o `UPDATE` da batida e a medição utilizam o mesmo atomic externo. A lista de travas registradas no preparo está vazia. A reentrada posterior na mesma transação é praticamente imediata. (`decomp_c3.py:1173-1177,1243-1275`, `x_1_saida_c3.md:49`)
- **Cron concorrente da sombra:** [nao verificado]. A porta `--rodar` adquire o `flock` da sombra antes de executar o roteiro, serializando os processos que respeitam essa porta. (`bin/sombra.sh:618-627`, `bin/sombra_trava.sh:21-39`)
- **Bloqueador identificado no PostgreSQL:** [nao verificado]. O cronômetro mede a duração da chamada SQL pelo cliente. Faltam PID bloqueador, `pg_blocking_pids`, `wait_event` e dados de execução do servidor. (`decomp_c3.py:382-417`)

Portanto, a localização da demora está provada. Sua natureza exata, incluindo a hipótese de espera por outro escritor, permanece **[nao verificado]**.

## 2. Validade da v3

### O que vale

- Usa a mesma porta de escrita utilizada pela API. (`decomp_c3.py:1186-1205`, `app/api/views.py:658-674`)
- Corrigiu a repetição instrumental dos callbacks. A prova registra quatro execuções, recomposição das tuplas do Django e drenagem completa. Foram 68 execuções mensais em 68 batidas, sem repetição mensal. (`decomp_c3.py:987-1143`, `x_1_saida_c3.md:3,74`)
- O preparo passou a consumir somente 0,36 s, aproximadamente 0,06% do custo integral. (`x_1_saida_c3.md:74`) [nao verificado]
- As fases exclusivas permitem identificar onde o tempo foi gasto durante o ensaio. (`decomp_c3.py:351-380`)

### Limitações do instrumento

- **Preparo:** estaciona a batida original mediante `UPDATE`, preservando sua PK. Isso permite contornar a deduplicação e a FK protegida. As materializações anteriores continuam na fotografia utilizada pelo ensaio. A equivalência histórica permanece [nao verificado]. (`decomp_c3.py:1146-1183`, `app/ponto/registro_batida.py:185-201`, `app/chamados/models.py:2961`, `app/ponto/signals.py:45-48,167-171`)
- **Transações:** a drenagem manual mantém as sentinelas e a trava da Empresa até o rollback externo. O mensal reentra na trava do cartório. Em autocommit, os dois escopos transacionais podem adquirir e liberar a trava independentemente. (`decomp_c3.py:987-1035,1243-1332`, `app/ponto/services/cartorio.py:1064-1093`, `app/ponto/services/fechamento.py:2243-2263`)
- **Estados:** `tempo_classificavel` admite `ok` e `recusa_oraculo`. O critério verifica a drenagem e determinadas falhas instrumentais. A equivalência funcional com o resultado histórico de produção permanece [nao verificado]. (`decomp_c3.py:82,1382-1401`)
- **Push e logs:** o roteiro substitui os envios e intercepta o logger. Seus custos reais em produção permanecem [nao verificado]. (`decomp_c3.py:850-963`) [nao verificado]
- **Amostra:** 68 de 931 batidas, cobertura de 7,30%. Apenas três das 70 medições lentas da v1 foram recuperadas. Os outros 65 registros são controles sistemáticos, selecionados a cada 14 posições, sem confirmação prévia de rapidez. (`x_1_saida_c3.md:4,8,78`, `decomp_c3.py:1555-1583,1708-1742`)

### `melhor_filtro`

O filtro `dias_com_celula <= 7` apresenta TP=0, FP=1, FN=10 e TN=57. Sensibilidade de **0%**. Classificar todas as batidas como rápidas acertaria 58 casos, contra 57 desse filtro. (`x_1_saida_c3.md:77`)

O algoritmo minimiza `FP + FN` sobre limiares dos atributos disponíveis, medidos na fotografia posterior. Sua seleção não demonstra causalidade. A validação integral e a conferência na competência anterior permanecem pendentes. (`decomp_c3.py:1450-1542,1910-1971`, `app/docs/CORTES.md:713`)

## 3. As 18 recusas do oráculo

`dia_pago.lavrar` exige procedência declarada para os campos de cada dia. Calcula `_sem_dono` pela diferença entre os campos exigidos e os campos cuja autoridade foi declarada. Se sobrar algum, levanta `RecusaDeProcedencia`. (`app/ponto/services/dia_pago.py:50-76,344-353`)

Nas 18 ocorrências, o campo recusado foi `horas_trabalhadas`. A razão específica pela qual faltou sua declaração em cada dia permanece [nao verificado]. (`x_1_saida_c3.md:74`)

A lavratura do oráculo acontece em savepoint próprio, após a lavratura do motor. O fechamento captura a recusa, contabiliza-a e prossegue, podendo incrementar `processados`. A porta da batida retornou `criada` nos 18 casos. (`app/ponto/services/fechamento.py:1468-1527`, `x_1_saida_c3.md:5-73`)

**Existe viés potencial no custo do oráculo completo.** A recusa interrompe sua lavratura antes da persistência integral. O tempo necessário para concluir esses casos permanece [nao verificado]. (`app/ponto/services/dia_pago.py:344-354`)

Somando os tempos das linhas fornecidas:

| Estado | Batidas | Total | Trava |
|---|---:|---:|---:|
| `ok` | 50 | 345,14 s | 270,45 s |
| `recusa_oraculo` | 18 | 220,22 s | 182,38 s |

Fonte: cálculo sobre `x_1_saida_c3.md:5-74`.

Mesmo considerando somente as 50 `ok`, a aquisição representa **78,36%** do tempo observado. O achado principal sobrevive à exclusão das recusas. (`x_1_saida_c3.md:5-74`)

## 4. Fonte do custo e próximo passo

| Fase | Total medido | Participação |
|---|---:|---:|
| Trava Empresa | 452,83 s | 80,10% |
| Mensal | 47,05 s | 8,32% |
| Cartório/célula | 30,51 s | 5,40% |
| Demais | 34,98 s | 6,19% |

Fonte: `x_1_saida_c3.md:74`.

Subtraindo a aquisição, restam 112,53 s de execução medida. Nesse subtotal, o mensal representa 41,8% e o cartório 27,1%. Dentro do cartório, `montar_grade_prevista_periodo` consome 14,99 s exclusivos e `dias_encerrados`, 6,78 s. (`x_1_saida_c3.md:74`, `app/ponto/services/cartorio.py:1329,1370`)

O código prova dois caminhos que disputam a mesma trava de Empresa:

- Cartório, acionado pelo `post_save` da batida. (`app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:1064-1093`)
- Mensal, acionado por `recalcular_por_evento`, via `on_commit`, na própria pilha em autocommit. (`app/ponto/registro_batida.py:254-262`, `app/ponto/services/fechamento.py:2178-2216,2243-2263`)

A participação causal de cada escritor na espera de produção permanece [nao verificado].

### ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **Já faz?** | O mensal já recalcula e deduplica competências. A execução fora da pilha da batida continua pendente nesse caminho. (`app/ponto/services/fechamento.py:2178-2216`) |
| **Quanto afeta?** | Dez batidas acima de 5 s, de dez colaboradores distintos, em um dia de recepção na amostra. Alcance causal em produção [nao verificado]. (`x_1_saida_c3.md:5-74`) |
| **Cabe na origem?** | Há candidato estrutural no agendamento do fechamento. Causa específica que justifique a mudança [nao verificado]. (`app/ponto/registro_batida.py:254-262`, `app/docs/BACKLOG.md:819`) |

O padrão candidato é **Transactional Outbox — O-OUTBOX**, previsto expressamente para essa obra. Já existem `EventoCelula`, `pedido_recalculo`, `recalculado_em` e um consumidor financeiro para regenerações. São os sítios a avaliar para reaproveitamento. (`app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10-22`, `app/escala/models.py:2000-2017`, `app/chamados/reconciliador.py:1635-1660`)

### Próxima medida (v4)

1. Cronometrar cada aquisição com PID, bloqueadores, `wait_event` e duração da posse real. Identificar o sítio chamador. (`app/folha/export.py:612`)
2. Executar em sombra descartável com fotografia anterior e commit efetivo, reproduzindo os limites transacionais dos callbacks. (`decomp_c3.py:1146-1183,1243-1332`) [nao verificado]
3. Recuperar integralmente o estrato lento e os controles comprovadamente rápidos. Medir por empresa, colaborador e dia. (`decomp_c3.py:1555-1583`, `app/docs/CORTES.md:713`)
4. Apurar a procedência das 18 recusas e comparar os tempos do oráculo completo. (`app/ponto/services/dia_pago.py:344-353`)
5. Validar a causa no universo integral e na competência anterior, com FP=FN=0. (`app/docs/CORTES.md:713`)

**Decisão pela ENTRADA-DE-OBRA:** repetir a medida. A abertura da cura aguarda a identificação da causa e do seu alcance, conforme `CLAUDE.md:233-239`.

Somente leitura. Hash Git da cópia [nao verificado]. As linhas dos anexos foram contadas a partir do conteúdo fornecido.

## 17/12 23:21 · sessao f41fa95cf4b2 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e suite larga | onde: chamados/tests/test_selo_f3_celula_soberana.py:128

**K9 entregue.** O selo exige a guarda `if esta_desligado(disputa.colaborador):` no código sem comentários. A segunda asserção foi preservada. [Teste:128](/home/ronald/wt-codex-desligado-porta-do-chamado-231804/app/chamados/tests/test_selo_f3_celula_soberana.py:128) [nao verificado]

- Selo corrigido passou. [nao verificado]
- `k9_m_sem_guarda_desligado` morreu na primeira asserção.
- **13 testes passaram** nas verificações locais, detalhadas no [r.md:30](/home/ronald/wt-codex-desligado-porta-do-chamado-231804/app/r.md:30). [nao verificado]

O [r.md](/home/ronald/wt-codex-desligado-porta-do-chamado-231804/app/r.md) contém o diff do mutante, o censo dos demais selos e os resultados.

Suite Django integral k9 [nao verificado]. [nao verificado]

## 17/12 23:20 · sessao 599f0f0cc1f5 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: medida v4 com identificação do bloqueador SQL | onde: app/folha/export.py:612

**Limite da leitura:** o x_2 recebido termina no início de `caminho_fonte`. A implementação dos cronômetros e os anexos x_3 e x_4 estão [nao verificado]. As linhas de x_1 abaixo são numeradas relativamente ao conteúdo colado, começando por `100 objects imported`.

## 1. O que `trava_empresa` mede

A trava de produção está em `travar_entrega`. Ela executa um `select_for_update(no_key=True)` sobre a linha da Empresa, dentro da transação do chamador. A função termina após registrar a aquisição na conexão. (`app/folha/export.py:599-627`)

Os próprios números da v3 localizam o custo:

| Batida ID | Fase trava | SQL de aquisição | Posse até rollback |
|---|---:|---:|---:|
| 183841 | 97,220 s | 97,219 s | 0,825 s |
| 183827 | 94,990 s | 94,989 s | 1,114 s |
| 184093 | 71,745 s | 71,744 s | 1,925 s |
| 184135 | 68,068 s | 68,067 s | 1,121 s |

Fonte: `x_1_saida_c3.md:48-49,67,70`.

Na soma, **99,985% do tempo atribuído à fase trava corresponde ao tempo declarado de aquisição SQL**. A interpretação de que os 97 segundos correspondem ao trabalho posterior dentro da seção travada é incompatível com esses números e com o corpo de `travar_entrega`. (`x_1_saida_c3.md:74-75`, `app/folha/export.py:611-618`)

### Quem provocou a espera?

| Hipótese | Veredito |
|---|---|
| Trabalho do mensal contado como aquisição | Descartado pelo corpo da função. `app/folha/export.py:599-618` |
| Concorrência com produção | Banco da sombra configurado em servidor próprio. `app/config/settings/sombra.py:47-51` |
| Cron normal da sombra | `--bloco`, `--refazer` e `--rodar` disputam o mesmo flock. `bin/sombra.sh:573,586,622`, `bin/sombra_trava.sh:28` |
| Preparo ou transação anterior | O JSON registra rollback confirmado e nenhuma Empresa previamente travada no preparo. `x_1_saida_c3.md:49,70` |
| Outra conexão, outro bloqueador ou latência de execução SQL | [nao verificado] |

**O tempo do `SELECT FOR UPDATE` está localizado. A natureza da espera e o processo bloqueador permanecem [nao verificado].** O cronômetro exato do roteiro também está [nao verificado].

## 2. Validade da v3

A v3 vale como decomposição do caminho exercitado na sombra, com as seguintes limitações.

| Fase | Segundos | Queries |
|---|---:|---:|
| Trava Empresa | 452,83 | 136 |
| Mensal | 47,05 | 14.007 |
| Cartório | 30,51 | 7.451 |
| DiaPago | 0,86 | 590 |
| Demais | 34,12 | 23.256 |

Fonte: `x_1_saida_c3.md:74-75`.

**O que vale**

- A porta real agenda um mensal serializado pelos dias afetados. O mensal resolve a competência e chama `recalcular_fechamento_mes`. (`app/ponto/registro_batida.py:221-230,254-262`, `app/ponto/services/fechamento.py:2178-2216`)
- Foram observadas 68 execuções mensais, uma por batida, todas em dezembro, sem repetição. A hipótese de multiplicação de competências perdeu sustentação nesta amostra. (`x_1_saida_c3.md:75`)
- A prova de drenagem confirma quatro callbacks executados e a recomposição das tuplas após savepoint. (`x_1_saida_c3.md:3`)

**Limitações do instrumento**

- O estacionamento retratado reconstrói uma situação posterior ao fato. A fotografia anterior exata continua [nao verificado]. (`x_1_saida_c3.md:5-73`)
- A transação externa com drenagem manual prolonga a posse da Empresa até o rollback. No caminho normal, o cartório abre seu contexto transacional e o mensal abre outro. A duração e a quantidade efetiva de aquisições em produção permanecem [nao verificado]. (`app/ponto/services/cartorio.py:1064-1068,2479-2494`, `app/ponto/services/fechamento.py:2254-2263`)
- Apenas 3 das 70 lentas anteriores foram recuperadas. As outras 65 medidas são controles sistemáticos cuja rapidez anterior está [nao verificado]. Foram cobertas 68 de 931 batidas, 7,3% do universo. (`x_1_saida_c3.md:4,8,79`)
- O `melhor_filtro` tem TP=0, FP=1, FN=10 e TN=57. Recupera zero lentas e produz um falso positivo. Não serve para selecionar a cura. (`x_1_saida_c3.md:78`)

A atribuição dos 80% ao custo da trava **em produção** permanece [nao verificado].

## 3. As 18 recusas do oráculo

A recusa é de **procedência de `horas_trabalhadas`**. `lavrar` exige um dono declarado para cada campo do dia antes de persistir as rubricas. (`app/ponto/services/dia_pago.py:50-76,344-353`)

O mensal lavra primeiro a versão motor. A versão oráculo roda em savepoint próprio, e a `RecusaDeProcedencia` é capturada, contabilizada e registrada. (`app/ponto/services/fechamento.py:1424-1476,1489-1525`)

As 18 batidas tiveram porta bem-sucedida e mensal processado, com recusa da lavratura aditiva. (`x_1_saida_c3.md:5-73`)

Reagrupando os registros individuais:

| Estado | Batidas | Total | Trava | Mensal |
|---|---:|---:|---:|---:|
| `ok` | 50 | 345,14 s | 270,45 s | 33,21 s |
| `recusa_oraculo` | 18 | 220,22 s | 182,38 s | 13,84 s |

Fonte: cálculo sobre `x_1_saida_c3.md:5-73`.

As recusas alteram a quantidade de trabalho concluído pelo oráculo e, portanto, enviesam a comparação do mensal completo. Mesmo considerando somente as 50 `ok`, a trava responde por **78,4% do tempo observado**. A causa específica da ausência de procedência nesses dias permanece [nao verificado].

## 4. Fonte do custo e próximo passo

Há três sítios comprovados.

- **Trava:** aquisição SQL da Empresa, responsável pela cauda extrema da v3. (`app/folha/export.py:612-613`, `x_1_saida_c3.md:75`)
- **Mensal:** recalcula uma competência inteira do colaborador por batida, incluindo leitura das batidas, apuração e lavraturas. Foram 47,05 s, aproximadamente 0,69 s por batida. (`app/ponto/services/fechamento.py:833-850,965-968,2195-2196`, `x_1_saida_c3.md:75`)
- **Cartório:** julgamento síncrono no `post_save` da batida. Grade prevista e dias encerrados respondem juntos por 71,4% do tempo exclusivo dessa fase. (`app/ponto/signals.py:112-114,167-171`, `app/ponto/services/cartorio.py:1326-1330,1370`, `x_1_saida_c3.md:75`)

Descontada a fase de aquisição, sobram 112,53 s observados. O mensal representa 41,8% desse saldo e o cartório 27,1%. A distribuição correspondente em produção está [nao verificado]. (`x_1_saida_c3.md:75`)

### Próxima medida — v4

- Registrar PID da conexão, `pg_blocking_pids`, `wait_event_type` e `wait_event` durante cada aquisição lenta. Sítio: `app/folha/export.py:612`.
- Reproduzir os limites reais das transações e separar aquisição, posse, commit e callback. Sítios: `app/ponto/services/cartorio.py:1064-1068`, `app/ponto/services/fechamento.py:2254-2263`.
- Recuperar o estrato das 70 lentas e usar fotografia anterior verificável. (`x_1_saida_c3.md:4,79`)
- Publicar agregados por estado, fase e empresa, com percentis e recusas discriminadas. (`x_1_saida_c3.md:74-78`)

### ENTRADA-DE-OBRA

| Pergunta | Parecer |
|---|---|
| **Já faz?** | Calcula e deduplica por competência. O mensal continua na pilha síncrona do `on_commit`. `app/ponto/services/fechamento.py:2178-2216` |
| **Quanto afeta?** | Universo de 355 colaboradores em um dia, com 68 batidas medidas de 65 colaboradores distintos e 10 lentas na reprodução. Alcance em produção [nao verificado]. `x_1_saida_c3.md:4-75` |
| **Cabe na origem?** | O desacoplamento cabe na porta do evento mensal. O problema é estrutural, de execução e serialização. `app/ponto/registro_batida.py:254-262`, `CLAUDE.md:233-238` |

**Cura candidata:** Transactional Outbox (`O-OUTBOX`), já prevista especificamente para esta obra no `app/docs/BACKLOG.md:819` e no `app/docs/GLOSSARIO.md:17`.

Existe infraestrutura reaproveitável, inclusive um pedido de recálculo persistente para regeneração e sua execução pelo consumidor. (`app/escala/models.py:2008-2009`, `app/chamados/reconciliador.py:1635-1660`)

A cura deve passar pelo contrato de entrada do padrão, com custo antes/depois e prova de vazão. (`app/docs/PLANO-PADROES.md:15-22`)

**Decisão: medir novamente antes de abrir construtor.** O mensal inline é comprovado, mas ainda falta identificar quem ou o que consome os segundos da aquisição SQL. (`app/folha/export.py:612`, `x_1_saida_c3.md:75`)

## 17/12 23:20 · sessao e3565db52940 · UI-SETAS-CLASSE · construtor · origem=Code

**s11 entregue.** O [novo teste](folha/tests/test_volta_do_fechamento.py:275) percorre ambas as setas sem empresa selecionada e confere a volta ao Retrato com os filtros originais.

| Mutante | RED esperado |
|---|---|
| [s11_m_seta_ant.diff](s11_m_seta_ant.diff:7) | Seta anterior, 08/2025 |
| [s11_m_seta_prox.diff](s11_m_seta_prox.diff:7) | Seta próxima, 10/2025 |

Ambos devem falhar na asserção `len(hrefs) == 1`, pela ausência do link `Voltar`. `app/folha/tests/test_volta_do_fechamento.py:89`.

O [r.md](r.md:1) contém a justificativa dos REDs e registra os dois itens mantidos na fila.

Sintaxe e diffs conferidos. Suíte e execução dos mutantes **[nao verificado]**, pendentes de certificação pelo Code. [nao verificado]

## 17/12 23:17 · sessao 90b11c9bbd6c · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar a prova da heranca nas setas sem empresa | onde: app/templates/ponto/fechamento.html:39

## BLOQUEIO

1. **A herança da origem nas setas de competência ainda tem um ramo sem prova.** O teste troca competência com empresa selecionada. O caso de todas as empresas confere a volta imediata do Retrato, sem trocar competência. Um mutante que retire `herdar=True` exclusivamente das linhas 39 ou 40 perderá a origem nesse percurso, sem atingir as asserções atuais. Falta percorrer ambas as setas sem empresa e seguir a volta. Resultado integrado desse mutante [nao verificado]. `app/templates/ponto/fechamento.html:35-40`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/folha/tests/test_volta_do_fechamento.py:250`

O primeiro bloqueio da s9 está curado. O segundo avançou com as provas do trio do POST e os mutantes descritos, mas permanece incompleto pelo ramo acima. `app/core/respostas.py:115`, `app/folha/tests/test_volta_do_fechamento.py:116`

## 1. Redução e restos

A redução determinada no x_4 foi cumprida no código.

- `_selecao_competencia`, `periodo_escolhido` e o contexto de pré-seleção das duas telas desapareceram. `app/folha/views.py:86`, `app/folha/views.py:433`, `app/templates/folha/index.html:19`
- `origem_fechamento` permanece legitimamente no Retrato, com escritor e leitor. `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`
- O `empresa_id` conferido no teste pertence ao Fechamento. O trio da Prévia pertence à ida e ao formulário do TXT. Os filtros já presentes na URL do pai são preservados na volta. `app/folha/tests/test_volta_do_fechamento.py:204`, `app/folha/tests/test_volta_do_fechamento.py:208`, `app/folha/tests/test_volta_do_fechamento.py:271`
- A lista legada do DP ficou fora do diff. A rota efetivamente utilizada renderiza `matriz_dp.html`. `app/holerite/views.py:95`

## 2. Folha, Exportar e TXT

**Equivalência com a main do x_1 confirmada por leitura estática**, considerando 25/12/2026.

| GET de entrada | Empresa inicial | Mês/ano inicial |
|---|---|---|
| Vazio | Vazia | 12/2026 |
| Só empresa | Vazia | 12/2026 |
| Só mês ou só ano | Vazia | 12/2026 |
| Empresa e metade do período | Vazia | 12/2026 |
| Par completo, com ou sem empresa | Vazia | 12/2026 |
| Empresa inválida | Vazia | 12/2026 |

As duas views ignoram o GET para o preenchimento inicial. Os templates consomem o mês e ano civis. `app/folha/views.py:92`, `app/folha/views.py:444`, `app/templates/folha/index.html:75`, `app/templates/folha/exportar.html:26`

O formulário da Folha conserva o trio dos seletores. A Prévia conserva os três campos ocultos derivados do GET efetivamente recebido. Para um mesmo POST, permanecem os saneadores, a recusa de campos inválidos, a consulta da empresa e o portão de exportação. `app/templates/folha/index.html:76`, `app/folha/views.py:306`, `app/folha/views.py:419`, `app/folha/views.py:104`

A s10 passou a conferir os valores dentro dos formulários por cardinalidade. A geração efetiva do TXT em produção fica [nao verificado]. `app/folha/tests/test_volta_do_fechamento.py:116`, `app/folha/tests/test_volta_do_fechamento.py:204`

## 3. Folha → Fechamento → Folha

Em 25/12/2026, com E representando uma empresa visível, a tabela resulta da leitura do atalho e do juiz da competência. Toda ida leva o envelope com destino `/folha/`. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`

| Entrada ou ação | Ida sem JS | Ida com JS | Volta |
|---|---|---|---|
| Qualquer GET da tabela anterior, sem alterar seletores | 01/2027 | 01/2027 | Folha limpa |
| Escolhe E | 01/2027 | E, 12/2026 | Folha limpa |
| Altera período com E | 01/2027 | E, 08/2025 | Folha limpa |
| Limpa E | 01/2027 | 01/2027 | Folha limpa |
| Altera período sem E | 01/2027 | 01/2027 | Folha limpa |
| Reescolhe E | 01/2027 | E, 07/2024 | Folha limpa |

A volta limpa significa empresa vazia e período civil 12/2026. A sequência JS agora inclui a reescolha e confere a seta e a página reaberta em cada etapa. Sem JS, o servidor fornece sempre o mesmo `href` inicial. `app/core/tests/test_setas_voltar_origem.py:149`, `app/core/tests/test_setas_voltar_origem.py:207`, `app/core/tests/test_setas_voltar_origem.py:226`

## 4. Juiz do destino

**O defeito funcional da s9 está curado.** A checagem alcança a query efetiva depois da mescla e o caminho sem mescla. O padrão devolvido também passa pela mesma condição. `app/core/respostas.py:93-119`

| Último `partial` efetivo | Resultado |
|---|---|
| Ausente ou vazio | Preserva destino |
| `0`, `1` ou outro texto preenchido | Usa padrão permitido |
| Padrão também com valor preenchido | `/` |
| Repetido | Decide pelo último valor |

A precedência de `filtros` sobre a query original coincide com o consumo da Busca. As chamadas sem `recusar_fragmento` conservam o retorno cedo e a mescla da main. `app/core/respostas.py:73`, `app/core/respostas.py:94`, `app/core/respostas.py:100`, `app/holerite/views.py:1136`

Destino externo direto é recusado pelo juiz existente. Autorretorno interno continua possível no juiz genérico. O mapa do Holerite exclui o próprio visualizador. Laço automático nos percursos fornecidos [nao verificado]. `app/core/respostas.py:51`, `app/holerite/views.py:1345`

## 5. Holerite por perfil

| Perfil admitido | Destinos acessíveis |
|---|---|
| Titular sem `ver_folha` | Meus |
| Titular com `ver_folha` | Meus, Matriz, Busca inteira |
| Gestor sem cadastro de colaborador | Matriz, Busca inteira |
| Gestor com cadastro de colaborador | Meus, Matriz, Busca inteira |

As condições do mapa correspondem às guardas das três views. A abertura sem titularidade e sem `ver_folha` recebe 404. A origem inválida cai em Meus para documento próprio e Matriz para documento alheio. `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/holerite/views.py:1236`, `app/holerite/views.py:1340`

Busca inteira, busca parcial e célula têm provas de `href` de volta. Há provas adicionais que seguem os destinos, conferem filtros, permissões e a casca app simulada. Aparelho real [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:326`, `app/core/tests/test_setas_voltar_origem.py:354`, `app/core/tests/test_setas_voltar_origem.py:397`, `app/core/tests/test_setas_voltar_origem.py:421`

## 6. Asserções, REDs e mutantes

| Percurso | Asserção que acusa a perda |
|---|---|
| Padrão com fragmento | Igualdade com `/` ou padrão inteiro. `app/core/tests/test_destino_volta.py:47` |
| Folha sem JS e com JS | Envelope, competência, seta e reabertura. `app/core/tests/test_setas_voltar_origem.py:149`, `:226` |
| Histórico | Destino, HTTP 200 e template por permissão. `app/core/tests/test_setas_voltar_origem.py:237` |
| Inteligência, alerta e tabela | URL filtrada exata em cada subcaso. `app/core/tests/test_setas_voltar_origem.py:266`, `:281` |
| Retrato inteiro e OOB | Volta ao template inteiro e filtros exatos. `app/folha/tests/test_volta_do_fechamento.py:148`, `:164` |
| Prévia e Raio-X | Trio na ida e URL do pai na volta. `app/folha/tests/test_volta_do_fechamento.py:195`, `:219`, `:227` |
| Holerite | `href` exato, acesso ao destino e `partial` efetivo. `app/core/tests/test_setas_voltar_origem.py:310`, `:372` |

O x_9 fornecido registra 3.440 testes verdes e quatro falhas no teste do padrão. A causa detalhada dessas falhas, a execução dos demais mutantes do x_7 e a vinculação da suíte ao hash solicitado ficam [nao verificado]. [nao verificado]

**Mutantes adicionais que faltam conferir:**

- Retirar herança de cada seta exclusivamente no ramo sem empresa. É o bloqueio acima. `app/templates/ponto/fechamento.html:39`
- Acrescentar um campo de texto com `name="mes"` ao formulário do TXT. O leitor novo captura somente `select` e `input hidden`, permitindo que esse controle adicional escape da comparação de cardinalidade. `app/folha/tests/test_volta_do_fechamento.py:36`, `app/folha/tests/test_volta_do_fechamento.py:116`
- Acrescentar um segundo atalho ao Fechamento, com outro rótulo, apenas no parcial do Retrato. A contagem de rotas renderizadas cobre a página inicial. O parcial verifica o atalho por rótulo. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:369`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374`

**Houve estreitamento além da pré-seleção.** O leitor estrutural O48 passou de rota para rótulo. A checagem renderizada compensa essa mudança no caso completo exercitado. No parcial falta a contagem equivalente. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:94`, `:219`, `:369`, `:374`

A caracterização dos seletores civis deve passar também na main. O selo de includes e o leitor de PDF têm contraexemplos próprios. `app/folha/tests/test_volta_do_fechamento.py:125`, `app/core/tests/test_setas_voltar_origem.py:48`, `app/holerite/tests/test_selo_ha_download_attachment.py:77`

## 7. Classes de regressão e leis de UI

- **Juiz duplicado.** A validação de destino continua concentrada em `destino_volta`. O Holerite consome o juiz e declara as permissões dos destinos. `app/core/respostas.py:80`, `app/holerite/views.py:1345`
- **Derivação paralela.** O Retrato reutiliza a mesma query do recorte para PDF, Raio-X e volta. A Folha reutiliza os valores dos seletores. `app/folha/views_retrato.py:321`, `app/templates/folha/index.html:25`
- **Relógio.** As duas views passaram a ler o instante civil uma vez cada, na borda. `app/folha/views.py:92`, `app/folha/views.py:444`
- **Selo sem mordida.** Existe a lacuna concreta descrita no bloqueio. `app/folha/tests/test_volta_do_fechamento.py:250`
- **Leis de UI.** Os PDFs tocados continuam consumindo o componente único de L9. A Busca repete a leitura de `partial` no template e na view, com semântica coincidente. Outra violação nova de L2 demonstrada [nao verificado]. `app/templates/holerite/_busca_resultado.html:7`, `:29`, `app/holerite/views.py:1136`, `app/templates/holerite/_celula_lista.html:148`

## FILA

1. Ausência de `Referer` válido cai no padrão Folha ou Matriz. `app/core/respostas.py:82`, `app/templates/holerite/_celula_lista.html:11`
2. O formulário Filtrar do Fechamento perde o envelope. `app/templates/ponto/fechamento.html:48`
3. L4 na exportação legada. Gerar TXT e Exportar aparecem para perfil de consulta. Exportar mantém a volta para Rubricas. `app/templates/folha/index.html:120`, `app/templates/ponto/fechamento.html:86`, `app/templates/folha/exportar.html:6`
4. Inteligência mantém interpolação de células em HTML, filtro de fim do período e permissão de Detalhe separada. `app/templates/inteligencia/index.html:255`, `:315`, `app/colaboradores/views.py:502`
5. Holerite recompõe a página pai. A reabertura do drawer, o PDF legado de Meus e os emojis permanecem na fila. `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`
6. K8 permanece aberto. A escolha manual da empresa envia o período civil exibido, conforme a main. `app/core/juizes.py:837`, `app/folha/views.py:92`, `app/templates/folha/index.html:38`

**Identidade e limite da verificação.** Os 18 hashes de conteúdo dos arquivos alterados coincidem com os identificadores finais do x_1. A identidade Git do commit fica [nao verificado]. A verificação foi em somente leitura. Três janelas de leitura excederam aproximadamente 120 linhas, em `app/folha/tests/test_volta_do_fechamento.py:1`, `:143` e `app/core/tests/test_setas_voltar_origem.py:100`.

## 17/12 23:14 · sessao 63d8aea2a50f · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: verde 42 (local) | proximo: Code certificar RED e VOLTA | onde: app/ponto/tests/test_resolver_passa_na_frente.py:476

**Causa confirmada.** O parâmetro `apos_lavra` provocava um `TypeError` nas duas chamadas, deixando a lista vazia. `app/ponto/registro_batida.py:262-264`.

**Cura:** o dublê aceita o parâmetro nomeado e verifica a entrega de `relavrar_colaborador` nas duas batidas. Todas as asserções anteriores foram preservadas. A fronteira de importação também foi dublada para garantir o isolamento do teste. `app/ponto/tests/test_resolver_passa_na_frente.py:457-479`.

**RED-CERTO:** removi em memória `apos_lavra=relavrar_colaborador` da chamada. O teste falhou na nova asserção, recebendo `[None, None]`. `app/ponto/tests/test_resolver_passa_na_frente.py:476`.

**Censo:** nenhum outro dublê com a mesma assinatura antiga encontrado. Os vizinhos usam `Mock` ou já aceitam `apos_lavra`. `app/ponto/tests/test_resolver_f1a.py:79,268`, `app/ponto/tests/test_e4b_c5_sem_banco.py:990`, `app/ponto/tests/test_feriado_l097_c11.py:376`.

**FILA:** sim, em produção o `TypeError` também é engolido perante o chamador. Há emissão de `warning` com `exc_info=True`. Ocorrência efetiva em produção [nao verificado]. `app/ponto/registro_batida.py:244-251`.

Diagnóstico local com 42 testes aprovados. VOLTA pós-cura [nao verificado]. [nao verificado]

Diff de arquivo único, com a mensagem preparada para o commit pela porta, conforme a proibição inicial de executar `git commit`. [nao verificado]

LEI-AKITA: origem=app/ponto/registro_batida.py:264, testemunha=app/ponto/tests/test_resolver_passa_na_frente.py:476, RED=remover apos_lavra derruba a asserção, quem-mais-le=app/ponto/services/fechamento.py:2145, juizes novos=0, padrao=n/a (instrumento)

## 17/12 23:14 · sessao fee5fb75a010 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/portas/regen_exportada.py:303

**B6 implementada.** A REGEN dá baixa no pedido coberto dentro da transação da lavra, utilizando o escritor único também chamado pelo consumidor. [celula.py:1516](ponto/portas/celula.py#L1516)

R5 conserva sua exigência de lavra única. R13 verifica a baixa anterior ao commit e a reapuração de um novo pedido após a alteração da CCT. [test_o317_b1_lavra_unica.py:568](chamados/tests/test_o317_b1_lavra_unica.py#L568)

O [r.md](/home/ronald/wt-codex-o317-225919/app/r.md) contém os seis mutantes, os REDs esperados e a linha LEI-AKITA.

Sintaxe e aplicabilidade dos diffs conferidas. Suite, RED efetivo e morte dos mutantes [nao verificado]. [nao verificado]

O commit fica para o Code, conforme a proibição expressa no brief. [nao verificado]

## 17/12 23:10 · sessao e0c73b0a8781 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar recorte, mutantes e volta | onde: app/ponto/motor_calculo_v2.py:2059

### Quatro curas entregues

| Falha | Cura |
|---|---|
| Mypy | Dois dicionários anotados e `_intervalo_preparado` declarado `Optional`. `motor_calculo_v2.py:2767,2868,2922` |
| Juíza da escala | A geradora alimenta `vinculo_do_dia`, que decide sua vigência. Censo externo medido em zero. `motor_calculo_v2.py:2080` |
| Catraca | Registradas três funções legitimamente incorporadas pela c53. Composição de 54 para 57 funções, com contadores mantidos em 9 e 54. `core/tests/test_medida_turno_do_par.py:147` |
| API | Foto gravada de 11,0 para 10,0. A célula respondeu 11,0 na volta c56 devido ao desconto de 60 minutos. Preservadas as duas asserções exatas. `api/tests/test_espelho_app_fonte_e_geometria.py:96,121,124` |

A regra dos 240 minutos permanece idêntica à c56, conferida por AST. `ponto/motor_calculo_v2.py:2128`

### RED-CERTO

Sete testes passaram localmente com dublês, sem banco. O teste novo apresentou duas falhas na base e duas com o mutante que restaura a seleção direta da geradora, ambas por aceitar vínculo fora da vigência. `ponto/tests/test_intervalo_pre_assinalado.py:295`

**Mutante `c57_geradora_sem_juiza`:**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2074,17 +2074,10 @@
             else:
                 celula = celulas.get((cid, dia))
             geradora = getattr(celula, 'escala_geradora_id', None)
             if geradora is not None:
-                # Alimenta a candidata nomeada pela célula, reaproveitando a que já veio na mão.
-                # A juíza decide se o carimbo vale para o dia, inclusive em vínculo hoje encerrado.
-                vinculo = vinculo_do_dia(
-                    cid, dia,
-                    [vinculo] if geradora == getattr(vinculo, 'pk', None) else (
-                        EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
-                        .select_related('tipo_escala')
-                    ),
-                    celulas={(cid, dia): celula},
+                vinculo = (
+                    EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
+                    .select_related('tipo_escala').first()
                 )
                 if vinculo is None:
                     raise ValueError(f'Vínculo gerador indisponível para a pausa de {cid} em {dia}.')
```

Mypy, execução Django da API, volta inteira e correspondência com a lista m01–m14 [nao verificado]. Os hunks dessa lista não vieram no anexo.

### Mensagem para o commit único pelo Code [nao verificado]

```text
INTERVALO-PRE-ASSINALADO-CONTRATO c57: cura os quatro vermelhos da volta c56

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_cadastro_intervalo_da_jornada, testemunha=escala/alimentacao.py::vinculo_do_dia, RED=test_cadastro_da_pausa_obedece_ao_vinculo_julgado, quem-mais-le=test_contract_juiz_escala e test_medida_turno_do_par, juizes novos=0, padrao=Single Writer Principle
```

Patch entregue na cópia, sujeito à certificação do Code e à verificação final do Opus. Nenhum commit executado, conforme a restrição do construtor. [nao verificado]

## 17/12 23:04 · sessao b12e1cff6883 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: rodar decomp_c3 na sombra | onde: app/ponto/registro_batida.py:185-230

**Preparo:** a fotografia imediatamente anterior a cada batida está [nao verificado]. O `--rodar` utiliza a sombra existente (`bin/sombra.sh:618-628`). Os efeitos das batidas já estão materializados pelo núcleo, cartório e reconciliador (`app/ponto/signals.py:45-62,167-176,245-276`).

O preparo alternativo estaciona temporariamente a batida original em outro instante e a marca como retratada, mediante `update()` dentro do atomic. Preserva sua PK e a FK protegida. A mudança do instante é necessária porque a porta também deduplica batidas retratadas pela chave exata (`app/chamados/models.py:2957-2962`, `app/ponto/models.py:107-113`, `app/ponto/registro_batida.py:185-201`). A equivalência histórica desse preparo permanece [nao verificado].

**Porta real:** sim. O roteiro chama diretamente `registrar_batida`, a mesma função utilizada pela API (`app/api/views.py:658-674`, `app/ponto/registro_batida.py:171-230`). Os argumentos são recuperados da batida persistida. A correspondência integral com a requisição HTTP original está [nao verificado].

**Amostra:** a v1 abrangeu 15 e 16/12 e encontrou 70 medições lentas (`app/docs/RELATO.md:9556,9590,9592`). A lista integral está [nao verificado]. O roteiro procura `/sombra/x_1_fases.tsv` e aceita também `/sombra/decomp_c3_lentas.json`, contendo uma lista de IDs internos ou um objeto com `lentas`, `medicoes_lentas` e, opcionalmente, `rapidas`. Na ausência desses dados, utiliza os três IDs recuperáveis e declara a cobertura incompleta. O diretório `/sombra` corresponde a `logs/sombra` (`bin/sombra.sh:182-192`).

A execução do roteiro abaixo, seu custo efetivo e o hash Git da cópia estão [nao verificado].

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# decomp_c3.py
#
# Sombra exclusivamente. Uma transacao desfeita por medida.
# Executabilidade e duracao efetiva: [nao verificado].
#
# bin/sombra.sh:618-628
# bin/sombra.sh --rodar decomp_c3.py decomp_c3

import ast
import csv
import io
import os
import sys
import json
import math
import signal
import inspect
import logging
import django

from pathlib import Path
from collections import Counter, defaultdict
from contextlib import (
    contextmanager, ExitStack, redirect_stdout, redirect_stderr,
)
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

INICIO = perf_counter()
TETO = 1500
ATE_MEDIR = INICIO + 1470

from django.conf import settings
from django.db import connection, transaction

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro, turnos, supra_juiz
from ponto.services import fechamento, dia_pago, cartorio, cluster_espurio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from escala import utils as escala_utils
from folha import export
from chamados.services import disputa_emissao, fabrica_da_celula
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]

DIA = date(2026, 12, 16)
FUSO = ZoneInfo("America/Sao_Paulo")
NV = "[nao verificado]"
LIMIAR_S = 5.0

# app/docs/RELATO.md:9592
ESPERADAS_LENTAS_V1 = 70

# x_1 fornecido: x_1_fases.tsv:283,287,408.
# Disponibilidade da lista integral: [nao verificado].
CONHECIDAS_V1 = {183393, 183395, 183456}

TSV_V1 = Path("/sombra/x_1_fases.tsv")
MANIFESTO_V1 = Path("/sombra/decomp_c3_lentas.json")

# Referencia conservadora inicial, antes das medidas do novo preparo.
# x_1_saida_c2.md:78 (reproduzido no anexo x_3).
CUSTO_INICIAL_S = 1470.0927230808884 / 43
MAX_CONTROLES = 70

FASES = (
    "trava_empresa", "mensal", "dia_pago", "cartorio_celula",
    "emissao", "push_mock", "resto", [nao verificado]
)

ESTADOS_VALIDOS = {"ok", "recusa_oraculo"}
SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)

SAIDA = sys.stdout
ATUAL = None
EMPRESAS = {}

TEMPLATE_RECUSA = (
    "dia_pago oraculo: lavratura falhou colab=%s "
    "%02d/%s total_recusas=%d motivo=%s"
)


class Prazo(BaseException):
    pass


class FalhaInstrumento(BaseException):
    def __init__(self, mensagem, original=None):
        super().__init__(mensagem)
        self.original = original


class ErroCallbackReal(Exception):
    def __init__(self, original):
        super().__init__("callback real propagou excecao")
        self.original = original


def expirar(*args):
    raise Prazo()


def conferir_prazo():
    if perf_counter() >= ATE_MEDIR:
        raise Prazo()


@contextmanager
def instrumentacao():
    try:
        yield
    except Exception as exc:
        raise FalhaInstrumento(
            "falha na instrumentacao", exc
        ) from exc


def serializar(valor):
    if isinstance(valor, (date, datetime)):
        return valor.isoformat()
    raise TypeError("tipo inesperado na saida JSON")


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=serializar,
    ), file=SAIDA, flush=True)


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def caminho_fonte(arquivo):
    if arquivo == "<string>":
        return "decomp_c3.py"
    if arquivo.startswith("/app/"):
        return "app/" + arquivo[len("/app/"):]
    if "/site-packages/" in arquivo:
        return arquivo.split("/site-packages/", 1)[1]
    if arquivo.startswith("app/"):
        return arquivo
    return os.path.basename(arquivo)


def localizacao(exc):
    tb = exc.__traceback__
    ultimo = None

    while tb is not None:
        ultimo = tb
        tb = tb.tb_next

    if ultimo is None:
        return NV

    return (
        caminho_fonte(ultimo.tb_frame.f_code.co_filename)
        + ":" + str(ultimo.tb_lineno)
    )


def erro_seguro(exc):
    # Texto livre de excecoes pode conter nomes, documentos,
    # coordenadas ou representacoes de objetos do aplicativo.
    # app/ponto/models.py:115-116
    # app/ponto/services/fechamento.py:1533-1534

    if isinstance(exc, (FalhaInstrumento, ErroCallbackReal)):
        if exc.original is not None:
            return erro_seguro(exc.original)

    if isinstance(exc, FalhaInstrumento):
        mensagem = str(exc)
    elif isinstance(exc, Prazo):
        mensagem = "orcamento temporal atingido"
    elif type(exc).__name__ == "ProtectedError":
        mensagem = "referencia protegida impediu operacao"
    elif type(exc).__name__ == "IntegrityError":
        mensagem = "restricao de integridade"
    elif type(exc).__name__ == "OperationalError":
        mensagem = "falha operacional do banco"
    elif type(exc).__name__ == "TypeError":
        mensagem = "argumento ou tipo incompativel"
    else:
        mensagem = "[texto livre suprimido por privacidade]"

    return {
        "classe": type(exc).__name__,
        "mensagem": mensagem,
        "arquivo_linha": localizacao(exc),
    }


def recusa_segura(exc):
    # app/ponto/services/dia_pago.py:34-40,345-353
    # Extrai apenas os nomes declarados no codigo.
    # O texto livre original nunca sai na resposta.

    permitidos = set(dia_pago.CAMPOS_DIA)
    campos = None
    dia = None
    tb = exc.__traceback__

    while tb is not None:
        frame = tb.tb_frame

        if (
            frame.f_globals.get("__name__") == dia_pago.__name__
            and frame.f_code.co_name == "lavrar"
        ):
            valores = frame.f_locals.get("_sem_dono")
            data = frame.f_locals.get("_d")

            if isinstance(valores, (set, frozenset)):
                campos = sorted(valores & permitidos)

            if type(data) is date:
                dia = data.isoformat()

        tb = tb.tb_next

    # Alternativa para uma excecao sem traceback disponivel.
    if campos is None:
        marcador = " com campos sem dono declarado: "
        texto = str(exc)

        if texto.startswith("lavrar(rubricas=...): ") and marcador in texto:
            try:
                lista = ast.literal_eval(
                    texto.split(marcador, 1)[1]
                )
                if isinstance(lista, list):
                    campos = sorted(
                        x for x in lista
                        if isinstance(x, str) and x in permitidos
                    )
            except (ValueError, SyntaxError):
                pass

    return {
        "classe": "RecusaDeProcedencia",
        "mensagem": (
            "lavrar(rubricas=...): "
            + (dia or "[dia suprimido]")
            + " com campos sem dono declarado: "
            + (repr(campos) if campos is not None else NV)
        ),
        "campos_sem_dono": campos if campos is not None else NV,
        "arquivo_linha": "app/ponto/services/dia_pago.py:352",
        "captura": "app/ponto/services/fechamento.py:1510-1514",
    }


def exigir_sombra():
    # app/config/settings/sombra.py:47-63
    # app/ponto/registro_batida.py:458-470
    registro.exigir_banco_de_ensaio("decomp_c3")

    condicoes = (
        os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
        and settings.HASNER_SOMBRA
        and settings.BANCO_DE_ENSAIO
        and connection.settings_dict["NAME"] == "sombra"
        and connection.settings_dict["HOST"] == "sombra_db"
        and connection.schema_name == "juliani"
        and not connection.in_atomic_block
        and connection.get_autocommit()
        and not connection.run_on_commit
    )

    if not condicoes:
        raise FalhaInstrumento("guarda da sombra recusou o ensaio")

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise FalhaInstrumento("banco ou schema inesperado")


def macro_fases(valores):
    return {
        "trava_empresa": valores.get("trava_empresa", 0),
        "mensal": valores.get("mensal", 0),
        "dia_pago": valores.get("dia_pago", 0),
        "cartorio_celula": valores.get("cartorio_celula", 0),
        "demais": sum(
            valores.get(f, 0)
            for f in ("emissao", "push_mock", "resto") [nao verificado]
        ),
    }


class Medidor:
    def __init__(self, cid=None):
        self.cid = cid
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []

        self.cartorio_exclusivo = Counter()
        self.cartorio_inclusivo = Counter()
        self.cartorio_queries = Counter()
        self.cartorio_chamadas = Counter()

        self.competencia = None
        self.competencias = []
        self.execucoes = Counter()
        self.eventos = []
        self.eventos_ato = []

        self.dias_salvamento = set()
        self.dias_cartorio = set()
        self.dias_ato = set()
        self.dias_cartorio_ato = set()

        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []

        self.push = Counter() [nao verificado]
        self.erros = Counter()
        self.erros_registrados = []
        self.recusas = []
        self.avisos = 0

        self.callbacks = []
        self.callback_atual = None
        self.callbacks_restantes = 0
        self.callbacks_guardados_atomic = 0
        self.drenagem_completa = False

    @contextmanager
    def fase(self, nome, funcao=None):
        with instrumentacao():
            inicio = perf_counter()
            quadro = [nome, funcao, 0.0]
            competencia = self.competencia

            self.pilha.append(quadro)
            self.chamadas[nome] += 1

            if nome == "cartorio_celula":
                self.cartorio_chamadas[funcao] += 1

        try:
            yield
        finally:
            with instrumentacao():
                duracao = perf_counter() - inicio
                exclusivo = max(0.0, duracao - quadro[2])
                self.pilha.pop()
                self.segundos[nome] += exclusivo

                if nome == "cartorio_celula":
                    self.cartorio_exclusivo[funcao] += exclusivo
                    self.cartorio_inclusivo[funcao] += duracao

                if competencia is not None:
                    competencia["segundos_fases"][nome] += exclusivo

                if self.pilha:
                    self.pilha[-1][2] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        conferir_prazo()

        with instrumentacao():
            fase, funcao, _ = (
                self.pilha[-1] if self.pilha
                else ("resto", None, 0)
            )

            self.queries[fase] += 1

            if fase == "cartorio_celula":
                self.cartorio_queries[funcao] += 1

            if self.competencia is not None:
                self.competencia["queries_fases"][fase] += 1

            # app/folha/export.py:612-613
            aquisicao = (
                fase == "trava_empresa"
                and "FOR NO KEY UPDATE" in str(sql).upper()
            )

            inicio = perf_counter()

        try:
            resultado = execute(sql, params, many, context)
        except Exception as exc:
            self.erros[type(exc).__name__] += 1
            raise

        if aquisicao:
            fim = perf_counter()
            self.sql_trava.append((fim - inicio, fim))

        return resultado

    def repeticoes(self):
        return [
            {
                "empresa_id": emp,
                "ano": ano,
                "mes": mes,
                "colaborador_id": cid,
                "execucoes": n,
            }
            for (emp, ano, mes, cid), n in self.execucoes.items()
            if n > 1
        ]

    def funcoes_cartorio(self):
        return [
            {
                "funcao": nome,
                "exclusivo_s": segundos,
                "inclusivo_s": self.cartorio_inclusivo[nome],
                "queries": self.cartorio_queries[nome],
                "chamadas": self.cartorio_chamadas[nome],
            }
            for nome, segundos in sorted(
                self.cartorio_exclusivo.items(),
                key=lambda item: (-item[1], item[0]),
            )
        ]

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {
                f: self.segundos[f] for f in FASES
            },
            "queries_fases": {
                f: self.queries[f] for f in FASES
            },
            "segundos_macro_fases": macro_fases(self.segundos),
            "queries_macro_fases": macro_fases(self.queries),
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),

            "cartorio_funcoes": self.funcoes_cartorio(),
            "cartorio_exclusivos_conferem": math.isclose(
                sum(self.cartorio_exclusivo.values()),
                self.segundos["cartorio_celula"],
                abs_tol=0.000001,
            ),
            "cartorio_queries_conferem": (
                sum(self.cartorio_queries.values())
                == self.queries["cartorio_celula"]
            ),

            "competencias": self.competencias,
            "execucoes_mensais_por_competencia": [
                {
                    "empresa_id": emp,
                    "ano": ano,
                    "mes": mes,
                    "colaborador_id": cid,
                    "execucoes": n,
                }
                for (emp, ano, mes, cid), n in self.execucoes.items()
            ],
            "repeticoes_mensais": self.repeticoes(),
            "eventos_mensais": self.eventos,
            "eventos_ato": self.eventos_ato,
            "dias_julgados": len(self.dias_ato),
            "dias_julgados_cartorio": len(self.dias_cartorio_ato),

            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(
                s for s, _ in self.sql_trava
            ),

            "push_mock": dict(self.push), [nao verificado]
            "erros": sum(self.erros.values()),
            "classes_erro": dict(self.erros),
            "erros_registrados": self.erros_registrados,
            "recusas_oraculo": self.recusas,
            "avisos": self.avisos,

            "callbacks": self.callbacks,
            "callbacks_total": len(self.callbacks),
            "callbacks_mensais": sum(
                c["mensal"] for c in self.callbacks
            ),
            "callbacks_restantes": self.callbacks_restantes,
            "callbacks_guardados_atomic": self.callbacks_guardados_atomic,
            "drenagem_completa": self.drenagem_completa,
        }


def cronometrar(funcao, fase, nome=None, somente_interno=False):
    @wraps(funcao)
    def executar(*args, **kwargs):
        m = ATUAL

        if m is None:
            return funcao(*args, **kwargs)

        if somente_interno and (
            not m.pilha or m.pilha[-1][0] != "cartorio_celula"
        ):
            return funcao(*args, **kwargs)

        with m.fase(fase, nome):
            return funcao(*args, **kwargs)

    return executar


def instalar_wraps(patches):
    def instalar(objeto, nome, fase, rotulo=None, interno=False):
        original = getattr(objeto, nome)

        patches.enter_context(patch.object(
            objeto, nome,
            cronometrar(original, fase, rotulo, interno),
        ))

    # app/folha/export.py:599-627
    original_trava = export.travar_entrega

    @wraps(original_trava)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return original_trava(empresa_id)

        with instrumentacao():
            reentrada = empresa_id in export.entregas_travadas()
            indice = len(m.sql_trava)
            inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = original_trava(empresa_id)

        with instrumentacao():
            fim = perf_counter()
            sqls = m.sql_trava[indice:]

            if not reentrada:
                m.inicio_posse[empresa_id] = (
                    sqls[-1][1] if sqls else fim
                )

            m.travas.append({
                "empresa_id": empresa_id,
                "reentrada": reentrada,
                "aquisicao_s": fim - inicio,
                "select_for_update_s": sum(s for s, _ in sqls),
                "selects": len(sqls),
            })

        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    original_escopo = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(cid):
        m = ATUAL
        inicio = perf_counter()
        indice = len(m.sql_trava) if m is not None else 0
        entrada = None

        try:
            with original_escopo(cid) as colab:
                entrada = perf_counter()
                EMPRESAS[colab.pk] = colab.empresa_id
                yield colab
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice:]

                m.escopos_mensais.append({
                    "colaborador_id": cid,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - entrada if entrada is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fec

[truncado em 20000 de 71224 caracteres]

_4022 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
