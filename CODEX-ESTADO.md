# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 00:56** · publicado em **28/12/2026 00:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 00:56 · sessao fcaf88b809c0 · - · - · origem=Ronald (tmux)

**Causa das duas quedas de custo:** produto do pedido 5. `_mais` consulta todos os chamados do colaborador (`app/chamados/services/resolver_caso.py:313`, `app/chamados/services/fio.py:861-867`) e paga um `.exists()` por chamado (`app/chamados/services/disputa_emissao.py:860`). A fixture tem categoria e subcategoria `x`, rejeitadas somente depois dessa consulta (`app/chamados/tests/test_resolver.py:69-82`, `app/chamados/services/disputa_emissao.py:873-886`).

Correção mínima proposta, em `fio.py:862-867`:

```diff
-    from chamados.models import chamado_orfao_e_regularizavel
+    from django.db.models import Prefetch
+    from chamados.models import PerguntaDisputa, chamado_orfao_e_regularizavel
-    return [ch for ch in ChamadoColaborador.objects.filter(colaborador=colaborador).order_by('pk')
+    campos = PerguntaDisputa.objects.only('chamado_destino_id', 'materializada_em')
+    chamados = (ChamadoColaborador.objects.filter(colaborador=colaborador).select_related('celula', 'colaborador')
+                .prefetch_related(Prefetch('perguntas_que_resolvem', queryset=campos, to_attr='_perguntas_do_lote'))
+                .order_by('pk'))
+    return [ch for ch in chamados
             if chamado_orfao_e_regularizavel(ch) and not dia_na_lista_do_admin(colaborador, ch)]
```

Em `disputa_emissao.py:860`:

```diff
-    if chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists():
+    perguntas = getattr(chamado, '_perguntas_do_lote', None)
+    if (any(p.materializada_em is not None for p in perguntas) if perguntas is not None
+            else chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists()):
```

Produto 11 linhas novas/substitutas e 4 retiradas. Teste 0. O prefetch paga uma consulta por lote, preservando o juízo original e a guarda da lâmpada. Previsão 62/62, execução [nao verificado]. Permanecem os tetos de 75 e a leitura única (`test_resolver.py:688-713`, `test_resolver_decide.py:448-468`), o selo de vitalidade (`test_contract_leitores_vitalidade.py:68,347-367`) e os testes de lâmpada (`test_o261_fabrica_le_a_lampada.py:59-83`). [nao verificado]

Os leitores do lote são a gaveta e as releituras antes/depois da trava (`resolver_caso.py:313`, `fio.py:994,998`). O fecho usa PKs (`disputa_emissao.py:1064-1093`). O executor consulta novos objetos (`acoes_disputa.py:249-252`), portanto mantém a leitura viva.

Órfãos efetivamente elegíveis também podem consultar turno e célula (`disputa_emissao.py:806,1040`), com custo constante geral [nao verificado].

## 28/12 00:55 · sessao 201ce4e86745 · - · - · origem=Ronald (tmux)

- E08, quatro testes, regressão de registro do pedido 4. O escritor permanece em `processar_post_fio`, com 47 espaços na continuação da chamada, contra 39 no manifesto. Atualizar `original_atual` e `novo`, sem mudar `funcao`, `original` ou `linha_base`. A comparação literal e a mutação explicam a quebra, inclusive sob a base congelada. `app/chamados/services/fio.py:1274-1275`, `app/chamados/tests/e4b_c12_sitios.json:436-442`, `app/chamados/tests/e4b_c12_verificar.py:87-98,139-160`.
- A cerca e trilha seguem presentes em vínculo, RBAC, releitura, coletor e evento estrito. `app/chamados/services/fio.py:1209,1222,1253-1275,1290`, `app/chamados/services/fecho_runtime.py:146-185`. Os leitores são fio/modal e Resolver. `app/chamados/views.py:785,1079`, `app/chamados/views_resolver.py:571,578`.
- C6, pedido 4, dublês anteriores às novas dependências. Mover `from chamados.models import AvisoResolver` de `fio.py:1214` para dentro de `if origem:` em `fio.py:1230`; acrescentar dublês de `AtoDoPlantioMudou` e `lista_resolver_lavrada` ao preparo em `test_e4b_c6_memoria.py:162`. As provas de pauta e pushes permanecem em `test_e4b_c6_memoria.py:175-177`; aviso real e trilha em `test_resolver_conversa.py:166-219`. [nao verificado]
- OS6, pedido 5, import de `FollowupChamado` dispensável na carga do módulo. Retirá-lo do import de `fio.py:234` e importá-lo no ramo de aplicação de declaração em `fio.py:1024`, onde tem uso exclusivo em `1029`. O teste histórico permanece integral em `test_os6_relogio_memoria.py:336-380`; a aplicação da nota segue cobrada em `test_resolver_mais_fio.py:164,199`. [nao verificado]

Total proposto para estes seis testes, 4 linhas de produto e 5 de teste tocadas. O pedido 6 pode ter mexido nos três locais de `fio.py`. [nao verificado]

## 28/12 00:55 · sessao 4e9401798128 · - · - · origem=Ronald (tmux)

**M4 e M17 — preparo contraditório introduzido no pedido 5.** `furos()` executa o cartório com `--apply` antes da confirmação, e o cartório já chama a fábrica de perguntas. [test_resolver_mais_fio.py:44–61] [ponto/management/commands/processar_cartorio.py:69–71] [ponto/services/cartorio.py:1172–1191]

- M4 espera aviso `ABRIR_PERGUNTA`, mas a pergunta existente é reutilizada. O sinal distingue nascimento (`created=True`) de alteração. [test_resolver_mais_fio.py:75–77] [models.py:3587–3590,3673–3675] [signals.py:429–438]
- M17 tenta inserir outra pergunta para a mesma identidade. O helper usa `.create()` e a restrição de unicidade corretamente recusa a duplicata. [test_resolver_mais_fio.py:184–185] [test_resolver.py:76–81] [models.py:4442–4447]

**Correção comum**, em `test_resolver_mais_fio.py:48–49`, mantendo todas as asserções:

```diff
-        gerar_celulas_periodo(min(dias), max(dias), hoje=timezone.localdate(), colaborador_id=self.ana.pk)
-        call_command('processar_cartorio', '--empresa', str(self.sul.pk), '--apply', verbosity=0)
+        with patch('chamados.services.fabrica_da_celula.perguntar_pela_celula', return_value=[]):
+            gerar_celulas_periodo(min(dias), max(dias), hoje=timezone.localdate(), colaborador_id=self.ana.pk)
+            call_command('processar_cartorio', '--empresa', str(self.sul.pk), '--apply', verbosity=0)
```

Antes de `return chamados`, acrescentar:

```python
self.assertFalse(PerguntaDisputa.objects.filter(colaborador=self.ana, data_evento__in=dias).exists())
```

A fábrica volta ao funcionamento real antes do POST. Sua emissão automática e idempotência continuam cobradas em `test_fabrica_por_evento.py:34–43,60–74`. Outros leitores da fixture são M5, M6, M16 e M18. [test_resolver_mais_fio.py:79–99,164–177,199–213]

**Tamanho:** zero linhas de produto, quatro linhas no trecho novo de teste, duas substituídas. Resultado de execução [nao verificado]. [nao verificado]

## 28/12 00:52 · sessao 762abdabf137 · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: achado | blocos 6 | produto 3170 testes 5020 | perguntas ao Ronald 0 | proximo: fechar o contrato e aguardar a vez | onde: app/docs/BACKLOG.md:3090

## 1. Contrato consolidado

O desenho está aprovado. Os achados desta leitura são dependências do código guardado ausentes na main, o censo incompleto dos arquivos guardados e uma prova adicional registrada posteriormente. Nenhum exige nova decisão de Ronald. app/docs/CORTES.md:2892-2912; app/docs/BACKLOG.md:3090.

- **RESPONDIDA por TRES-RESPOSTAS-2712-2125.** A medida aceita é 29/30, mediana 1,47 s, prazo 2,9 s. A terceira conferência verde encerra D1 e D2. app/docs/RELATO.md:14,26194; app/docs/CORTES.md:2977.
- A construção espera F4, TXT, chave das Contas, F5 e Folha etapa 3. Miolo e tela das Contas seguem independentemente. app/docs/CORTES.md:2906,2944,2965.
- A main registra ainda 50 perguntas reais do DP e da supervisão, sem nomes, que Ronald fornecerá para prova antes do pouso. Seus textos estão [nao verificado]. app/docs/BACKLOG.md:3090; app/docs/RELATO.md:26372.
- A cópia recebida é um arquivo exportado, sem `.git`. HEAD, limpeza da árvore e conteúdo integral de `refs/guardado/haiku-operador-pergunta` estão [nao verificado].

### As 15 observações incorporadas

| Nº | Obrigação do contrato |
|---|---|
| 1 | Haiku interpreta intenção. Autoridades de domínio permanecem as existentes. CLAUDE.md:14-16,74-76. |
| 2 | Preservar intake, proposta, lembrete e tratamento de `capacidade_ausente`. app/core/views_ia.py:129,292,347,912-950; mensageria/nucleo/views.py:149. |
| 3 | Retirar os classificadores guardados. Recuperar seletivamente o restante. app/docs/CORTES.md:2896. |
| 4 | Escolha com escritor único, código, referência e conferência no servidor. CLAUDE.md:26-28; app/docs/CORTES.md:2899. |
| 5 | Abertura pelo pedido validado, declarando também o universo somado. app/docs/CORTES.md:2148,2900. |
| 6 | Dia da resposta para todos os assuntos, auditoria de recusa uniforme. app/docs/CORTES.md:2268,2901. |
| 7 | Chamada curta com modelo configurado e prazo aceito. mensageria/nucleo/ia.py:79-99; app/docs/RELATO.md:26194. |
| 8 | Exame por entrada no contêiner, sem diário, nomes reais ou chave exposta. CLAUDE.md:158-159; app/docs/CORTES.md:2903. |
| 9 | RED, mutantes, volta intermediária, verificador, inteira, host, Opus e árvore certificada. CLAUDE.md:150-153; .claude/skills/raias-e-pouso/SKILL.md:42-49. |
| 10 | Quatro origens, três combinações inéditas, tipo médico cadastrado, raízes, períodos inteiros e tempos antes/depois. app/docs/CORTES.md:2145-2160,2265-2281. |
| 11 | Dispensa específica da ENTRADA-DE-OBRA, impacto zero informado, duas voltas. CLAUDE.md:255-283; app/docs/CORTES.md:2143,2905. |
| 12 | Escritores atuais, confirmação recebida, auditoria estrita e smoke das duas cascas. app/core/views_ia.py:894-907; .claude/skills/front-ui/SKILL.md:15-17. |
| 13 | Diário com confirmação efetiva, idempotência e hora original. Dispensa apenas para mensageria antiga/inacessível. mensageria/nucleo/diario.py:128-147; app/docs/CORTES.md:2977. |
| 14 | Compatibilidade nas duas ordens de deploy, com mensageria preparada primeiro. bin/deploy.sh:335-351; app/docs/CORTES.md:2156. |
| 15 | F5 e Folha etapa 3 acrescentadas à vez. app/docs/CORTES.md:2944,2965. |

### Arquivos em comum e precedência

| Obra | Arquivos identificados ou previstos pelo corte |
|---|---|
| F4 | `app/chamados/views_resolver.py:251`, `app/chamados/services/resolver.py:64,128`, novo `resolver_lavrado.py`, cron e testes. app/docs/RELATO.md:26308-26311. |
| TXT | `app/folha/export.py:54,1391`, `app/folha/views_rescisao.py:90`, `app/folha/services/rescisao.py:91`, `app/folha/urls.py:13-19`, `app/colaboradores/admin.py:27`, cadastro de empresa. app/docs/RELATO.md:26315,26336,26376. |
| Chave | `app/core/views_usuarios.py:191,239,309,324,356`, `app/core/views_setores.py:16`, `app/core/views_quadro.py:13`, `app/core/credenciais.py:126`, `app/colaboradores/views.py:1727`, administração Django e respectivos templates/testes. app/docs/CORTES.md:2875. |

O conjunto exato dos diffs futuros das três obras está [nao verificado]. Particular atenção a `core/urls.py`, administração de contas e leitores de permissão. Repetir o censo sobre o HEAD de abertura. app/core/urls.py:18,82-101.

Também conferir `eval/golden.py` com CONTADOR-ELEGIVEIS-DA-11 e `app/relatorios/views.py` com O30-F3-CONSTRUIR. São os dois cruzamentos já identificados anteriormente. app/docs/RELATO.md:24817.

## 2. O que fica e o que sai do guardado

As referências desta tabela marcadas **G** são posições da tentativa guardada, demonstradas pelo anexo x_a1 ou pelo laudo x_7. Os demais apontamentos são da cópia atual.

| Arquivo | Funções e decisão |
|---|---|
| `app/core/busca.py` | **Ficam** `parecidos` e `qs_colaborador` com universo `visiveis` opcional. Busca geral conserva o comportamento atual. Catálogo aceita nome ou CPF, veta matrícula/ref digitada. app/core/busca.py:93-149; G:116-157. |
| `app/core/ia_acoes.py` | **Fica** `ACOES_CATALOGO`, seis entradas correspondentes aos quatro direitos. Preservar `pode_usar_a_ia` atual. app/core/ia_acoes.py:69-71; G:50-62. |
| `app/core/ia_catalogo.py` | **Ficam** `resolver_periodo`, `_periodo_json`, `_periodos_json`, `_situacao`, `_texto_valor`, `_valor_da_tabela`, `_projetar`, `_pessoa`, `_quem`, `_quando`. G:45-179. |
| Mesmo arquivo | **Ficam** `_projetar_ausencia`, `_ler_ausencias`, `_ler_ferias`, `_nome_escala`, `_ler_escalas`, `_ler_cadastro`. G:180-484. |
| Mesmo arquivo | **Ficam** `_conselho_escala`, `_colegas_por_dia`, `_conselho_ferias`, `_tipos_de_ausencia`, `CATALOGO`, `descritor`. G:485-780. |
| Mesmo arquivo | **Ficam** `marca_da_consulta`, `_tabela_saldos`, `texto_da_consulta`, `formatos_da_consulta`, `tabelas_da_consulta`. Acrescentar abertura pelo pedido validado. G:781-824; app/docs/CORTES.md:2900. |
| Mesmo arquivo | **Ficam, corrigidos**, `_recusa`, `_lista_de_textos`, `_validar`, `_auditar`, `_reconhecidos`, `_recorte_auditavel`, `recusar`, `_recusar_pedido_invalido`, `_pedido_canonico`, `faltam_acoes`, `_buscar_pessoas`, `consultar`. Separar validação de execução, corrigir B04, identidade e `dia_leitura`. G:825-1141. |
| `app/core/intake.py` | **Fica** extração compartilhada `defaults_ferias`. **Saem** `_FLEXOES_COM_ANEXO`, `pede_relatorio` e sua chamada em `intencao_da_frase`. app/core/intake.py:191-210; app/core/views_ia.py:502-532; G:193-249. |
| `app/core/views_ia.py` | **Ficam, adaptados**, envelopes de catálogo, guarda dos parâmetros do arquivo, pedido anterior e referência resolvida. **Sai** `_escolher_pessoa_catalogo` nominal. Guardas de sim e intake provêm da main. G:906-1140; app/core/views_ia.py:881-950. |
| `app/templates/core/_copiloto.html` | **Saem** armazenamento, retirada por índice e remendos B02 do guardado. Usa-se o painel atual com botões de escolha e arquivo. G:142-164,228-252; main:130-251. |
| `app/relatorios/views.py` e `app/core/urls.py` | Recuperar porta de arquivo autorizada e apresentação compartilhada. G:1551-1573; main app/relatorios/views.py:1431,1539-1561; app/core/urls.py:18. Implementação integral guardada [nao verificado]. |
| `app/core/censo_pergunta2.py` | Aplicar troca singular/plural somente se a refatoração do leitor oficial for recuperada. app/core/censo_pergunta2.py:52. |
| `mensageria/nucleo/catalogo.py` | **Saem** `e_do_catalogo`, todas as listas de destino, extração de nome da frase, `diz_os_assuntos`, `continua_o_pedido`. Recuperar apenas transporte/interpretação estruturada aproveitável. G:22-272; app/docs/CORTES.md:2896. |
| `mensageria/nucleo/views.py`, `copiloto.py` | Aproveitar integração com diário e contrato do pedido. A porta curta será separada. app/mensageria/nucleo/views.py [nao verificado]; mensageria/nucleo/views.py:122-149; mensageria/nucleo/copiloto.py:624-640. |
| `eval/` | Aproveitar quatro pedidos esperados e validação determinística de período. A prova agora mede destino e descritor. Cura do exame noturno permanece em obra própria. G:eval/juiz.py:252-318; app/docs/BACKLOG.md:1422. |
| Testes guardados | `test_ia_catalogo.py` (1524 linhas), `test_ia_catalogo_arquivo.py` (626), `test_ia_catalogo_chat.py` (935 no cabeçalho do patch). Preservar provas de domínio; substituir as de roteamento lexical, escolha nominal e histórico armazenado. G:x_a1; os últimos trechos estão [nao verificado]. | [nao verificado]

**Achado de integração.** O catálogo guardado importa `situacoes_de_ferias`, `avisos_de_agendamentos` e `celulas_do_periodo(..., campos=...)`. A main tem os leitores singulares e a assinatura sem `campos`. Também possui CSV inline e `_pdf_colaboradores`, enquanto o guardado usa geradores genéricos. app/ferias/situacao.py:138,309; app/escala/alimentacao.py:54; app/relatorios/views.py:1431,1539-1561.

Recuperar a implementação guardada desses auxiliares, se identificada, ou adaptar pelos leitores existentes, com provas de equivalência e carga. A implementação integral desses auxiliares está [nao verificado].

**Mudança do painel:** o copiloto atual apaga armazenamento legado, vive na página, limpa no encerramento e exige `respondeu=1` para confirmar. Preservar os comportamentos dos testes R1–R10. app/templates/core/_copiloto.html:130-200; app/core/views_ia.py:894-907; app/core/tests/test_copiloto_nao_guarda.py:103-283.

## 3. Entrada e transições

Porta atual: POST `core:ia_perguntar`, autenticação, `pode_usar_a_ia`, proposta, intake, mensageria e envelope de resposta. app/core/urls.py:18; app/core/views_ia.py:879-950.

A seguinte é a tabela contratada para a construção. Os testes são pedidos futuros [nao verificado]. [nao verificado]

| Estado/entrada | Destino e resposta esperada | Teste | [nao verificado]
|---|---|---|
| Sem autorização | Recusa antes de qualquer serviço. | T01, POST sem gate. views_ia.py:885. |
| Sim, proposta viva, resposta recebida | Escritor atual executa uma vez. | T02, sim repetido. views_ia.py:894-907. |
| Sim sem recebimento | Recusa; zero escrita. | T03, omitir `respondeu`. views_ia.py:897-899. |
| Cancelar ação | Cancela pela porta atual. | T04. views_ia.py:919-924. |
| Botão válido | Consulta pela referência oferecida. | T05, Haiku não chamado. CORTES.md:2899. |
| Número sozinho com escolha aberta | Resolve a lista, se foi a última pergunta. | T06, escolha posterior à ação. CORTES.md:2899. |
| Número, CPF ou data sozinho com ação aberta | Completa intake se a ação pediu por último. | T07. views_ia.py:347-384. |
| Demais frases, inclusive com ação aberta | Chamada curta com estado aberto informado. | T08, chamada obrigatória. CORTES.md:2896. |
| `consultar`, pedido válido | Core consulta, abre assunto/pessoas/período, lista e arquivos. | T09. CORTES.md:2897,2900. |
| Consulta inválida | Segunda tentativa; persistindo erro, esclarecimento e assuntos. | T10, nenhuma chamada ao chat. CORTES.md:2897. |
| Consulta sem permissão ou pessoa invisível | Recusa terminal auditada. | T11, leitor não chamado. CORTES.md:2904. |
| Consulta mais ação | Consulta responde, pede ação em outra frase, preserva ação aberta e lembrete. | T12. CORTES.md:2897; intake_conversa.py:70. |
| `acao` com ação aberta | Tenta completar a existente; segue prévia e sim atuais. | T13. views_ia.py:347,438. |
| `acao` sem complemento reconhecido | Intake atual; se recusar, chat atual. | T14. views_ia.py:292-310,930-937. |
| `chat`, intake completa ou reconhece | Prevalece ação atual. | T15, proposta e nenhuma escrita. CORTES.md:2897. |
| `chat`, intake recusa | Chat atual; se `capacidade_ausente`, acrescentar assuntos. | T16. mensageria/nucleo/views.py:149. |
| Chamada curta inicial falha ou prazo acaba | Diário da queda na mensageria nova; intake/chat atuais. | T17, timeout controlado. CORTES.md:2977. |
| IA desligada ou sem chave | Mesmo caminho anterior, motivo próprio no diário. | T18. mensageria/nucleo/copiloto.py:643-650. |
| Mensageria antiga ou inacessível | Log core com hora/motivo; segue caminho anterior. | T19, 404, conexão e prazo. CORTES.md:2977. |
| Nova frase com escolha aberta | Encerra escolha, leva pedido pendente como anterior. | T20, nome digitado vira nova pergunta. CORTES.md:2899. |

Uma consulta já escolhida conserva esse destino durante a correção. Erro na segunda chamada não autoriza fuga ao chat. app/docs/CORTES.md:2897.

## 4. Chamada curta e diário

**Contrato proposto da porta** `POST /api/escolher/`, em `mensageria/nucleo/catalogo.py`, autenticada pela mesma autoridade de `/api/perguntar/`. mensageria/nucleo/views.py:111-149; mensageria/config/urls.py:14-15. Implementação [nao verificado].

- `consultar` recebe o descritor do core. Campos `assunto`, `pessoas`, `recorte`, `periodo`, `saida`, `colunas` opcional, indicador explícito de mesmas pessoas e indicador de ação também pedida. Referências internas permanecem no core. G:app/core/ia_catalogo.py:750-889; app/docs/CORTES.md:2896-2897.
- `acao` e `chat` têm objetos vazios. API exige exatamente uma ferramenta, por `tool_choice` obrigatório. O modelo permanece o configurado. mensageria/nucleo/ia.py:79-99; app/docs/CORTES.md:2896,2907.
- Enviar pergunta, descritor, estado de ação aberta, pedido anterior e últimas frases do admin. Reusar o limite do fio de seis turnos de até 400 caracteres, mascarando CPF anterior independentemente da bolha vizinha. app/core/views_ia.py:69-83; G:views_ia.py:92-108.
- CPF da frase atual pode identificar a pessoa conforme os testes guardados. Pedido canônico, histórico seguinte, diário e auditoria ficam sem CPF cru. G:test_ia_catalogo_chat.py:404-426; mensageria/nucleo/diario.py:68.
- Core verifica nomes palavra por palavra, sem acento e caixa, nas fontes admitidas. Usa `palavras_do_nome`. A busca parcial oficial entra depois dessa prova textual. app/core/busca.py:59-64,143.
- Mesma pessoa exige última resposta de catálogo naquele fio e referência resolvida, com recorte atual. Nome inventado termina em pergunta de quem se trata; nunca vira consulta geral. app/docs/CORTES.md:2896.
- Prazo absoluto de 2,9 s na mensageria por chamada, com folga de rede proposta de 0,5 s no core. A segunda tentativa tem prazo próprio. Manter os 60 s do chat atual. app/docs/CORTES.md:2977; app/core/views_ia.py:37-47. Folga proposta [nao verificado].

**Diário:** uma chave por POST, reutilizada na segunda tentativa e no chat que sucede a queda. O escritor continua `diario.gravar`. Consulta grava assuntos e metadados seguros; queda grava motivo antes do ACK. O chat subsequente conserva essa linha e a hora original. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/copiloto.py:624-640.

Decisão técnica proposta sem migration: identificador de correlação na faixa negativa da PK inteira existente, por POST, com unicidade da PK, conferência do cliente e `get_or_create` transacional no escritor. Atualização de metadados da mesma linha preserva `em`. A confirmação ocorre após escrita efetiva. Colisão é erro explícito. mensageria/nucleo/migrations/0012_conversadochat.py:17; mensageria/nucleo/models.py:217,237-240. Implementação e prova concorrente [nao verificado].

Provar perda do ACK, reenvio, duas perguntas textualmente iguais, retry inválido/válido e timeout. Consulta legítima repetida não pode contar como falha do digest. mensageria/nucleo/diario.py:89-125,150-211.

## 5. Os seis bloqueios e os botões

| Bloqueio | Guarda e prova determinística pela porta | Defeito literal a plantar |
|---|---|---|
| Pessoa errada | Referência exata ofertada, consulta sempre restrita ao universo atual. Mover candidata de nome curto para fora do alcance, manter nome longo. G:app/core/ia_catalogo.py:1072-1115. | Trocar `escolhida = next((p for p in candidatos if p.pk == escolhas[chave]), None)` por `escolhida = candidatos[0] if candidatos else None`. |
| Vazamento | `tem_acao` para todos os assuntos antes de leitores; `get_colaboradores_visiveis` antes do nome. app/colaboradores/mixins.py:238,322. | `visiveis = Colaborador.objects.all()`. |
| Conta divergente | Congelar dia da resposta para todos os assuntos; reconferir PDF/CSV na virada com mesmos dados. G:app/core/ia_catalogo.py:1128-1133. | Restaurar `dia_leitura = (dia_da_resposta if dia_da_resposta and (a == 'ausencia' or (a == 'escala' and periodos[a] is None)) else hoje)`. |
| Arquivo sem auditoria | Falha de `observ.evento` impede qualquer bytes/attachment. app/core/observ.py:94-110. | `estrito=False`. |
| Saúde | Projeção de tipo, dias, situação e existência de documento. Sentinelas de CID, texto e nome de arquivo ausentes no JSON/PDF/CSV. G:app/core/ia_catalogo.py:180-188,252-296. | `'documento': lambda: representante.documento.name`. |
| Ação sem sim | Modelo, prévia e clique de pessoa jamais escrevem ação; sim recebido e proposta viva escrevem uma vez. app/core/views_ia.py:894-907; app/core/tests/test_ia_escreve_com_sim.py:73-195. | `if proposta and _e_um_sim(pergunta):` → `if proposta:`. |

A exceção cadastral permite dado novo no download quando a origem mudou. app/docs/CORTES.md:2268.

**Botões.** Cada oferta tem código opaco e referências, vinculados ao usuário, sessão e identificador da página. A página guarda sua identidade em memória. Cada nova oferta invalida o código anterior. O servidor mantém somente o estado necessário do pedido. app/docs/CORTES.md:2899,2901; app/templates/core/_copiloto.html:130-200.

| Prova | Resultado escrito antes do código |
|---|---|
| 2 a 8 candidatos | Botões com nome e posto, sem CPF. |
| 9 candidatos | Pedir nome completo. |
| Código anterior, outra aba, ref adulterada ou clique repetido | Recusa auditada, nenhum modelo ou leitor de resultado. |
| Candidata saiu do alcance | Recusa, nenhuma substituição pela outra. |
| Número isolado | Mesma referência do botão, inclusive recusa de zero e fora da lista. |
| Escolha e ação abertas | Número atende a última pergunta. |
| Nome digitado ou frase com ordinal | Nova pergunta, pendência anterior segue no descritor. |

Todos esses resultados decorrem de app/docs/CORTES.md:2899. Implementação [nao verificado].

## 6. Prova das aproximadamente 150 frases

| Fonte disponível | Quantidade e situação |
|---|---|
| `eval/golden.py:5-347` | 68 entradas, preservar antigos destinos corretos. |
| x_7, último laudo | 4 frases explícitas dos contraexemplos B01/B07; demais são cenários temporais e de estado. |
| V2 | 4 origens. app/docs/CORTES.md:2145. |
| Testes guardados | 13 bases de relatórios e 20 entradas da matriz de ações, antes da deduplicação. G:test_ia_catalogo_chat.py:115-185. | [nao verificado]
| Medida das 30 frases | Contagem e resultado disponíveis. Textos [nao verificado]. app/docs/RELATO.md:26194. |
| Outros dois laudos | Conteúdo integral e quantidade [nao verificado]. |
| Fernando | Frases ainda não fornecidas [nao verificado]. app/docs/CORTES.md:2903. |
| Ronald | 50 reais prometidas; textos [nao verificado]. app/docs/BACKLOG.md:3090. |

Com as 68 do golden, 4 do último laudo e 4 origens, há 76 entradas brutas. Com as 50 de Ronald, 126. Completar com 24 casos distintos derivados das matrizes, continuidade e contraexemplos; deduplicar e completar eventual diferença. Sem as 50, seriam necessárias 74 entradas adicionais. Quantidade efetivamente distinta [nao verificado].

**Gabarito prévio:** `id | fonte:linha | frase | fio | pedido_anterior | acao_aberta | escolha_aberta | ferramenta_esperada | destino_final | pessoas | periodo | assuntos | saida`. Fixar antes das rodadas. Resultado acrescenta rodada, observado, duração e erro. app/docs/CORTES.md:2903.

Execução futura pela sessão, usando a fonte nova de escolha e o gabarito enviados pela entrada:

```bash
docker exec -i -e PYTHONDONTWRITEBYTECODE=1 mensageria python -B -c '<executor de eval/escolha.py>' < pacote-escolha.json
```

O executor inicializa Django, lê a configuração do cliente em memória, carrega a função nova recebida por stdin e chama exclusivamente o intérprete. Nenhum POST de produto, diário, arquivo publicado, impressão de cliente/chave ou traceback com credenciais. docker-compose.mensageria.yml:2-24; mensageria/nucleo/ia.py:79-99. O harne

[truncado em 20000 de 32442 caracteres]

## 28/12 00:49 · sessao 4f2041aa9a55 · - · - · origem=Ronald (tmux)

- 68 entradas em `eval/golden.py:5-347`, quatro origens no V2, quatro frases explícitas no laudo x_7, 13 consultas e 20 casos de ação no patch x_a1, além de 50 perguntas prometidas pelo Ronald, registradas em `app/docs/BACKLOG.md:3090`. Textos das 50, dos laudos anteriores e das 30 chamadas medidas [nao verificado]. A amostra precisa ser deduplicada antes de completar aproximadamente 150 casos.
- Chamada curta em `/api/escolher/`, com as três ferramentas obrigatórias, prazo absoluto de 2,9 s e o modelo configurado hoje. Reutilizar a autenticação de `mensageria/nucleo/views.py:111-119` e credencial de `mensageria/nucleo/ia.py:79-99`.
- Diário pelo escritor oficial `mensageria/nucleo/diario.py:128-147`, com correlação idempotente por POST, confirmação de escrita e preservação da hora. A PK existente permite propor uma faixa de identificadores separada da sequência, sem migration (`mensageria/nucleo/migrations/0012_conversadochat.py:17`). Implementação e compatibilidade concorrente [nao verificado].
- Prova futura por `docker exec -i ... python -B`, recebendo código e gabarito pela entrada, chamando a função de escolha diretamente. O `eval/harness.py:13-27,67-83` atual dispara POST de produto e grava, portanto sua execução é inadequada para este exame.
- Teto proposto da sessão: 220 linhas de produto e 320 de testes para mensageria, 90 de produto e 100 de testes para eval. Duas rodadas com `100*certas >= 95*N`, contabilizando destino após intake. Resultado futuro [nao verificado]. [nao verificado]

Nenhum arquivo criado ou modificado.

## 28/12 00:49 · sessao 315aca489f35 · - · - · origem=Ronald (tmux)

Apuração da entrada e do painel entregue ao agente principal, com referências, transições, testes e mutantes. [nao verificado]

Achado que afeta o desenho da prova: os testes proibidos de alterar em `ponto/` exigem que a ação não chame `_chamar_servico`. A chamada curta deve ter adaptador próprio, compartilhando o transporte HTTP com o chat. `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:44-51`; `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:131-139`; `app/core/views_ia.py:37-47`.

O painel vigente guarda o fio apenas na página, já remove o armazenamento legado e exige aviso de recebimento para confirmar propostas. `app/templates/core/_copiloto.html:130-200`; `app/core/views_ia.py:894-907`.

A main também registra a prova adicional de 50 perguntas reais trazidas por Ronald e a precedência de F5 e Folha etapa 3. `app/docs/BACKLOG.md:3090`; `app/docs/RELATO.md:26372`.

## 28/12 00:48 · sessao 604d4f241db3 · - · - · origem=Ronald (tmux)

**Catálogo e arquivos:** reaproveitar os leitores, validação, projeção, formatação, auditoria e testes do material guardado. Adaptar identidade, data de referência e colunas das recusas. CORTES.md:2896-2902. [nao verificado]

**Achados da main**

- Os leitores plurais de férias usados no código guardado não estão na cópia. Existem os leitores singulares em app/ferias/situacao.py:138,309. A implementação guardada dos plurais está [nao verificado].
- `celulas_do_periodo` ainda não aceita `campos=`. O carregador oficial de vínculos está em app/escala/alimentacao.py:54,346.
- PDF e CSV hoje são produzidos pelo Gerador em app/relatorios/views.py:1431,1495,1539-1561. Os auxiliares genéricos guardados não aparecem integralmente no anexo.
- A permissão e visibilidade permanecem nos leitores de app/colaboradores/mixins.py:238,322.
- O escritor estrito permanece em app/core/observ.py:94-110.

**Teto proposto:** catálogo 1.650 linhas de produto e 1.900 de teste, arquivos 350 de produto e 800 de teste, incluindo as duas voltas. Estimativa de planejamento [nao verificado]. [nao verificado]

Inventário dos símbolos, censo de arquivos, seis guardas e mutantes literais enviados ao agente principal. A verificação independente da referência guardada não foi possível [nao verificado].

## 28/12 00:48 · sessao 18e60baa279a · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | lotes 2 | produto 400 testes 400 | perguntas ao Ronald 0 | proximo: despachar E3a | onde: app/folha/services/rescisao_emissao.py:35-101

Os números do resumo são tetos de inclusões. Estimativa E3a de 190/190 e E3b de 170/185 [nao verificado].

## 1. Mapa da gaveta

A entrada atual já serve às duas telas. Falta ligá-la ao veredito e ao escritor.

| Componente | Situação atual |
|---|---|
| Abertura, lista e busca | Escopo de pessoas visíveis, permissão `ver_folha`. `app/folha/views_rescisao.py:26-47` |
| Posição individual | Empresa e estado do desligamento carregados. `app/folha/views_rescisao.py:49-57` |
| Lista | 20 pessoas por página, mais sentinela. `app/folha/services/rescisao.py:35-51` |
| Espelho, faltas, férias, banco | Leitura existente conservada. `app/folha/services/rescisao.py:91-139` |
| Histórico | Emissões de PDF, com escopo individual. `app/folha/services/rescisao.py:54-70` |
| Prévia TXT | Acrescentar bloco próprio à posição existente. `app/templates/folha/_rescisao_posicao.html:1-21` |

### O que cada resposta mostra

Nos caminhos abaixo, `V` significa `app/folha/services/rescisao_veredito.py` e `M` significa `app/folha/services/rescisao_txt.py`.

| Estado | Conteúdo da gaveta | Autoridade |
|---|---|---|
| Parcial | “Parcial, até dd/mm”, motivo, linhas disponíveis e exclusões | `momento`, `motivos`, `montagem.data_final`, `montagem.linhas`. V:42-53,208-219 |
| Agendada ou somente data registrada | Estado cadastral, prévia parcial, indisponibilidade dos dias sem decisão quando aplicável | `app/colaboradores/services/desligamento.py:104-121`, M:70-71 |
| Nenhum dia encerrado | Mensagem explícita | `montagem.recusas`, M:87-89 |
| Final | Linhas traduzidas e Gerar TXT quando autorizado | `momento`, `pode_gerar`, V:209-219 |
| Já gerada | Arquivo, data, autor, conteúdo guardado e download | `rescisao_vigente`, `historico`, V:133-146,195-202 |
| Não gera | Motivos e diagnósticos disponíveis | `motivos`, `montagem.recusas`, V:127-132,176-192,217 |
| Confirmação | Mensal identificado ou incerteza, confirmação e motivo escrito | `exige_confirmacao`, `mensais`, `transferencia_empresa`, V:173-186 |
| Corrigir | Cópia anterior, prévia nova, motivo e aviso de retirada do lançamento anterior na Domínio | V:195-219, `app/folha/services/rescisao_emissao.py:79-95` |
| Outra saída na competência | Data anterior, arquivo guardado e intervalo a acertar | `rescisao_vigente`, `dias_a_acertar`, V:143-145,195-201 |
| Nada a pagar | “Não há evento a lançar”, sem geração | `sem_evento_a_lancar`, M:123-124 |
| Competência anterior | Encaminhamento ao mensal ou identificação do mensal vigente | `destino`, `mensais`, V:139-142,192-194 |
| Reativada | Aviso de rescisão anterior existente, mesmo sem data atual de saída | `historico`, V:127-136 |

A prévia mostra também `he_de_fora`, `dias_sem_decisao`, `avisos` e diagnósticos com data. O informativo da saída sem célula já chega pela leitura existente. `app/folha/services/rescisao_txt.py:101-110`, `app/folha/export.py:1409-1422,1480-1490`.

### Achados que precisam entrar no pedido

1. **Confirmação altera a fotografia.** O veredito sem confirmação ou motivo difere do veredito autorizado. Um formulário que simplesmente acrescentasse esses campos no clique final receberia `previa_mudou`. `app/folha/services/rescisao_veredito.py:72-98,184-185,205-219`, `app/folha/services/rescisao_emissao.py:51-70`.

2. **O download TXT ainda não tem rota.** A rota rescisória existente entrega PDF. A mensal consulta outra entidade. `app/folha/urls.py:13-19,28-29`, `app/folha/views_rescisao.py:105-111`, `app/folha/views.py:665-680`.

3. **O episódio efetivo continua indistinguível em determinados casos.** A unicidade atual é pessoa/competência e há fallback para outra data nessa competência. A correção de data é expressamente testada, mas dois desligamentos efetivos distintos após reativação não têm discriminador. A ocorrência em produção está [nao verificado]. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:143-146`, `app/folha/tests/test_rescisao_emissao.py:84-94`.

4. A remissão específica ao corte da rescisão continua faltando ao lado do DINHEIRO item 3. É pendência do fechamento da fatia, pela porta própria da sessão. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/CORTES.md:2216`.

## 2. Tradução da linha

O menor encaixe é acrescentar `*, pessoa=None` a `traduzir_texto`. Quando fornecida, preencher o nome com `pessoa.nome`, dispensando a consulta de matrícula. Preservar o caminho padrão do PDF. `app/folha/pdf_export.py:63-69,144-153`.

- Prévia nova: `conteudo_do_txt(montagem['linhas'])`, empresa da pessoa e pessoa já carregada. `app/folha/export.py:557-570`, `app/folha/services/rescisao_txt.py:115-127`.
- Já gerada: linhas do conteúdo guardado pelos `indices_linhas`, empresa usada na participação e pessoa do cadastro. `app/folha/models.py:261-283`.
- Exibir rubricas, quantidades, datas e diagnósticos do tradutor. Conservar registros 11 posicionais e linhas sem interpretação. `app/folha/pdf_export.py:111-142,159-169`.

## 3. Fotografia e POST

O precedente exato é `signing.dumps`/`signing.loads` do Resolver, com sal próprio e conferência do alvo. `app/chamados/views_resolver.py:124-137`.

Proposta de envelope:

```python
[ator_id, colaborador_id, opcoes, fotografia_rescisao(veredito)]
```

Assinar com `salt='folha.rescisao.previa'`, verificar assinatura, ator, pessoa e opções. A rota fornece seu próprio `agora` e delega ao escritor. `app/folha/services/rescisao_veredito.py:72-105`, `app/folha/services/rescisao_emissao.py:35-70`.

Para confirmação ou correção, usar um passo de preparação sem gravação. Recebe motivo e confirmação, apresenta a prévia produzida com essas opções e assina o conjunto. O clique Gerar TXT transmite o envelope daquela prévia. `app/folha/services/rescisao_veredito.py:108-116,184-219`.

| Resposta do escritor | Tratamento |
|---|---|
| `previa_mudou` | Renderizar foto/veredito devolvidos na própria gaveta, com “A prévia mudou. Confira novamente antes de gerar.” |
| `recusa` | Exibir os motivos devolvidos |
| `emissao` / `copia` | Exibir arquivo guardado e link de download |
| `PermissionDenied` | Recusar acesso, sem conteúdo da pessoa |

Autoridade dessas respostas: `app/folha/services/rescisao_emissao.py:35-101`. O precedente de comparação transacional está em `app/ponto/services/autorizacao_he_periodo.py:330-357`.

## 4. HE na própria gaveta

O leitor já entrega uma entrada por dia, com minutos e motivo. A autorização posterior ainda sem lavratura também já aparece. `app/folha/services/rescisao_txt.py:22-43`.

A rota Folha deve conferir, antes da decisão:

- Pessoa visível, efetivamente desligada e abrangida pela data inicial da empresa. `app/colaboradores/mixins.py:231-259`, `app/folha/services/rescisao_veredito.py:117-132`.
- Dia dentro do recorte encerrado, com pendência relida e minutos iguais aos exibidos. `app/folha/services/rescisao_txt.py:50-82,106-107`.
- Acima do limite pela função existente e competência fora da guarda. `app/ponto/portas/he.py:297-314`, `app/ponto/services/fechamento.py:39-53,2010-2017`.
- `ver_folha` e `autorizar_he` conferidos separadamente. `tem_acao` com duas ações responde OU. `app/colaboradores/mixins.py:315-340`.

A porta HE aceita os minutos fornecidos e não os mede novamente. A validação pelo leitor relido é indispensável. `app/ponto/portas/he.py:178-229`.

Reaproveitar `veredito_rescisao_travado` no ato HE, com callback de acesso e modo de correção para obter a montagem inclusive quando já existe arquivo. A trava da pessoa é reentrante. `app/folha/services/rescisao_veredito.py:203-219,226-247`, `app/chamados/models.py:3246-3263`.

Após `decidir_he`, concluir a transação e refazer a prévia. A porta já agenda o recálculo. Enquanto não houver lavratura correspondente, a HE continua entre as exclusões, com o motivo existente. `app/ponto/portas/he.py:230-251`, `app/folha/services/rescisao_txt.py:32-41`.

## 5. Marca na lista

A leitura pertence a `rescisao.lista`, aplicada aos IDs efetivamente paginados. `app/folha/services/rescisao.py:35-51`.

| Consulta | Conteúdo |
|---|---|
| 1, existente | Página de desligados |
| 2 | Participações vigentes dessas pessoas, exclusões e `arquivo.gerado_em` |
| 3 | Decisões HE vigentes, autorizadas, dos pares pessoa/dia pertinentes |

Cruzar em memória por pessoa e dia, verificando autorização posterior à emissão e dia presente nas exclusões guardadas. O template recebe `precisa_correcao`. `app/folha/models.py:261-289`, `app/ponto/models.py:1301-1320,1342-1369`.

Teto proposto: duas consultas quando não há participações pertinentes, três quando há. Histórico conserva uma. O custo efetivo está [nao verificado]. A guarda atual exige exatamente uma por lista e histórico, em 10 e 200 pessoas. `app/folha/tests/test_rescisao.py:841-879`.

## 6. Nome, cascas e download

Alterar somente `gaveta('Rescisão', 'folha:rescisao_drawer')` para `gaveta('Gerar rescisão', ...)`. A função usa o mesmo texto no rótulo e título. `app/folha/views_gestao.py:127-132`.

O clique de navegador correto está em `app/folha/tests/test_smoke_gestao_folha.py:243`. Os cliques em :548-554 são da pílula Rescisão, conservada. A tela antiga mantém seu atalho. `app/templates/folha/index.html:14-16`.

As duas cascas incluem o drawer genérico, que limita a largura e processa HTMX. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:4-40`.

Usar formulários com CSRF, `hx-post`, alvo `#rescisao-conteudo`, desabilitação do submit durante a requisição e resultado na própria gaveta. Download por GET normal. O JavaScript mensal existente intercepta exclusivamente seu próprio formulário. `app/templates/folha/gestao.html:78-127`.

A extensão mínima da rota de arquivo rescisório é um caminho TXT explicitamente tipado, com PK da participação, reutilizando `ver_folha` e o filtro por pessoas visíveis da view atual. Conteúdo e nome vêm do registro guardado. `app/folha/views_rescisao.py:105-111`, `app/folha/models.py:261-289`.

Duplo clique e resposta perdida devem repetir o mesmo envelope. A garantia de cópia está no escritor, inclusive após mudança para `ja_gerada`. `app/folha/services/rescisao_emissao.py:51-77`, `app/folha/services/rescisao_veredito.py:147-159`.

---

## 7. Pedido pronto — E3a

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1f, E3a — prévia, emissão, correção e cópia.

APETITE: até 200 linhas de produto e 200 de teste, somente inclusões. Estimativa 190/190 [nao verificado]. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

x_1 contrato aprovado; x_2 emenda da prévia; x_3 decisões da sessão; x_4 entrega E2b; x_5 seção “O que fica para B1f”.

CASO-DE-ORIGEM: desligado elegível fora do mensal vigente → prévia final → Gerar TXT → arquivo guardado → mesma cópia ao repetir → correção motivada integral, com anterior preservado. `app/folha/tests/test_rescisao_emissao.py:54-94`.

ARQUIVOS:

- `app/folha/views_rescisao.py:49-57,105-111`.
- `app/folha/urls.py:13-19`.
- `app/folha/pdf_export.py:69-169`.
- `app/templates/folha/_rescisao_posicao.html:1-101`.
- `app/templates/folha/_rescisao_previa.html` (novo, proposto).
- `app/folha/views_gestao.py:127-132`.
- `app/folha/tests/test_rescisao_gaveta_txt.py` (novo, proposto).
- `app/folha/tests/test_smoke_gestao_folha.py:243`.

leitores:

- Veredito e fotografia — `app/folha/services/rescisao_veredito.py:56-219`.
- Montagem única — `app/folha/services/rescisao_txt.py:46-127`.
- Tradutor e serialização — `app/folha/pdf_export.py:69-169`, `app/folha/export.py:557-584`.
- Arquivo e participação — `app/folha/models.py:261-289`.
- Escopo e permissões — `app/colaboradores/mixins.py:231-259,315-340`.

escritores:

- Único escritor do TXT individual — `app/folha/services/rescisao_emissao.py:35-101`.
- Travas chamadas pelo escritor — `app/folha/services/rescisao_veredito.py:226-247`.

decisoes:

- E3a-1. Abrir prévia pelo veredito, mantendo espelho e PDF existentes. Apresentar os estados, razões, exclusões e competência anterior pelos campos mapeados. `app/folha/views_rescisao.py:53-57`, `app/folha/services/rescisao_veredito.py:120-219`.
- E3a-2. Traduzir a pessoa pronta, com empresa correspondente. Preservar assinatura compatível e comportamento do PDF atual. `app/folha/pdf_export.py:69-153`.
- E3a-3. Ler já gerada pelo acervo, incluindo nome, autor, data, linhas, exclusões e substituição. Exibir acervo também após reativação. `app/folha/models.py:261-289`, `app/folha/services/rescisao_veredito.py:127-136`.
- E3a-4. Preparar confirmação/correção em leitura, mostrando cópia anterior e prévia nova lado a lado, responsivas. Exigir opções reais para assinar a fotografia emitível. Avisar sobre retirada do lançamento anterior na Domínio. `app/folha/services/rescisao_veredito.py:184-219`, `app/folha/services/rescisao_emissao.py:51-95`.
- E3a-5. Envelope assinado, vinculado a ator, pessoa, opções e foto integral. POST de geração exige edição e delega ao escritor, com relógio da borda. `app/chamados/views_resolver.py:124-137`, `app/folha/services/rescisao_emissao.py:35-70`.
- E3a-6. Tratar `recusa`, `previa_mudou`, `emissao` e `copia` na própria gaveta. Reassinar a foto devolvida. Se a mudança atingir condição que exige confirmação, colher nova confirmação. `app/folha/services/rescisao_emissao.py:61-101`.
- E3a-7. Download TXT pela extensão tipada da view de arquivo rescisória, com escopo individual relido. Entregar literal guardado e nome original. Rota PDF preservada. `app/folha/views_rescisao.py:105-111`, `app/folha/models.py:261-289`.
- E3a-8. Renomear atalho/título no literal único. Manter pílula, História e tela antiga. `app/folha/views_gestao.py:127-132`, `app/folha/tests/test_smoke_gestao_folha.py:243,548-554`.
- E3a-9. Exibir outra saída e dias a acertar segundo a autoridade existente. Registrar a lacuna de identidade do episódio e exigir sua conferência na certificação da fatia. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:143-146,195-206`.

RED:

Os trechos a seguir são âncoras propostas para os mutantes do código novo [nao verificado].

| Resposta pela regra | Defeito a plantar |
|---|---|
| Parcial no dia da saída, agendamento e turno vivo: sem gerar; final em folga ou dia sem célula/batida: pode gerar. `app/folha/services/rescisao_veredito.py:42-53,208-219` | `if veredito['pode_gerar']` → `if veredito['montagem']` |
| Prévia e TXT têm as mesmas linhas; rubrica e pessoa corretas mesmo com código duplicado. `app/folha/pdf_export.py:144-153` | Retirar `pessoa=colaborador` da chamada |
| Arquivo já gerado continua igual após mudança cadastral ou de lavratura. `app/folha/models.py:261-283` | `arquivo.conteudo` → `conteudo_do_txt(montagem['linhas'])` |
| Mensal vigente, legado, paga fora, corte inicial e vazio mostram motivos; anterior segue mensal. `app/folha/services/rescisao_veredito.py:127-219` | `veredito['motivos']` → `[]` |
| Confirmação e motivo são exigidos; prévia preparada gera sem falsa mudança. `app/folha/services/rescisao_emissao.py:51-70` | Assinar foto anterior à preparação |
| Token adulterado, outra pessoa, ator ou modo são recusados. `app/chamados/views_resolver.py:124-137` | Retirar `pessoa_id != colaborador_id` da validação |
| Mudança só nas exclusões ou situação retorna prévia nova e zero emissão. `app/folha/tests/test_rescisao_emissao.py:104-111` | Ignorar `status == 'previa_mudou'` e exibir sucesso |
| Clique repetido entrega mesmo PK e bytes. `app/folha/services/rescisao_emissao.py:72-77` | Substituir o envelope apresentado por uma prévia relida no POST |
| Conta sem edição não gera; download alheio recusa. `app/folha/views_rescisao.py:105-111`, `app/folha/services/rescisao_emissao.py:43-49` | Remover escopo individual do queryset de download |
| Abrir ou preparar prévia grava zero. `app/folha/tests/test_rescisao_veredito.py:315-320` | Chamar `emitir_rescisao` na preparação |

GUARDA: provas do escritor, veredito, fotografia, montagem única, PDF do TXT, bytes mensais, escopo individual e Histórico. `app/folha/tests/test_rescisao_emissao.py:46-197`, `app/folha/tests/test_rescisao_previa.py:42-160`, `app/folha/tests/test_lista_do_mensal.py:240-271`.

perguntas de lei: 0

PROIBIDO: motor_calculo_v2, escala/, conta ou alteração em ponto/, competência exportada, mudar linha ou byte do mensal, segunda montagem, conta na tela ou template, segunda porta de emissão, identificar pessoa pelo código Domínio, alterar regra de vigência, várias pessoas, py_compile, criar __pycache__, except que engula erro, afrouxar ou pular teste, relógio solto, import novo dentro de função, rodar suíte ou migrate, commit. [nao verificado]

ENTREGA: decisões com arquivo:linha e RED pela regra, mutantes literais, inclusões separadas, consultas antes/depois, pendências [nao verificado]. Manter E3a e E3b no mesmo pouso. Certificação do escritor e remissão DINHEIRO pela sessão antes de fechar a fatia. `app/docs/CORTES.md:2216`, `app/folha/tests/test_rescisao_emissao.py:104-197`.

---

## 8. Pedido pronto — E3b

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1f, E3b — decidir HE, marca de correção e navegador.

APETITE: até 200 linhas de produto e 200 de teste, somente inclusões. Estimativa 170/185 [nao verificado]. [nao verificado]

BASE: @H@ (E3a aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1 contrato; x_2 P-12; x_3 aval GAVETA-E-RESCISAO-2712-0700; x_4 escritor; entrega E3a.

CASO-DE-ORIGEM: HE de 30 minutos excluída → decisão individual na gaveta → lavratura pela porta existente → prévia refeita → correção integral ou primeira emissão. `app/folha/tests/test_rescisao_emissao.py:71-83`.

ARQUIVOS:

- `app/folha/views_rescisao.py:49-57`.
- `app/folha/urls.py:13-19`.
- `app/folha/services/rescisao.py:19-51`.
- `app/templates/folha/_rescisao_previa.html` (E3a).
- `app/templates/folha/_rescisao_lista.html:7-13`.
- `app/templates/folha/_rescisao_busca.html:1-4`.
- `app/folha/tests/test_rescisao_gaveta_he.py` (novo, proposto).
- `app/folha/tests/test_rescisao.py:841-879`.
- `app/folha/tests/test_smoke_gestao_folha.py:1186-1197`.

leitores:

- Exclusões por dia — `app/folha/services/rescisao_txt.py:22-43`.
- Espelho e predicado de limite — `app/folha/porta_export.py:157-220`, `app/ponto/portas/he.py:297-314`.
- Intervalo/travas — `app/folha/services/rescisao_veredito.py:226-247`.
- Competência protegida — `app/ponto/services/fechamento.py:39-53,2010-2017`.
- Decisões vigentes e acervo — `app/ponto/models.py:1301-1369`, `app/folha/models.py:261-289`.

escritores:

- `decidir_he` — `app/ponto/portas/he.py:177-251`.
- Recálculo acionado pela porta — `app/ponto/services/fechamento.py:2318-2430`.
- Emissão/correção conservada — `app/folha/services/rescisao_emissao.py:35-101`.

decisoes:

- E3b-1. Exibir dias, minutos, motivo e decisão diária. Controle HE somente para pendência decidível e conta autorizada. Na já gerada, decisões novas aparecem na prévia de correção. `app/folha/services/rescisao_txt.py:22-43`, `app/folha/services/rescisao_veredito.py:195-219`.
- E3b-2. POST com CSRF, acesso de folha e autorização HE. Sob travas existentes, reler pessoa, empresa, situação, data inicial, recorte, competência protegida e pendência. Exigir igualdade dos minutos e limite estrito. `app/folha/services/rescisao_veredito.py:226-247`, `app/ponto/portas/he.py:178-229,297-314`.
- E3b-3. Chamar somente `decidir_he`, com ator e motivo. Repetição sem pendência devolve prévia atual sem novo ato. Tratar recusa específica da porta. Refazer prévia depois da transação, mantendo aviso de autorização ainda sem lavratura. `app/ponto/portas/he.py:193-251`, `app/folha/services/rescisao_txt.py:32-41`.
- E3b-4. Marcar necessidade de correção com leitura de participações e decisões em lote. Cruzar pessoa, dia excluído e autorização posterior à emissão vigente. Não carregar conteúdo dos arquivos na lista. `app/folha/services/rescisao.py:35-51`, `app/folha/models.py:261-289`, `a

[truncado em 20000 de 25984 caracteres]

## 28/12 00:46 · sessao 28a69bfb8323 · - · - · origem=Ronald (tmux)

**HE e marca de correção — achados para E3b.**

- A montagem já fornece os minutos por dia, exclui pontas duplicadas e distingue autorização sem lavratura. A gaveta pode exibir diretamente `montagem.he_de_fora`. `app/folha/services/rescisao_txt.py:22-41,106-107`.
- Para decidir HE, reutilizar `veredito_rescisao_travado` em modo correção, dentro de `atomic`. Conferir pessoa visível, desligamento efetivo, data de início, recorte encerrado, competência fora da guarda, minutos relidos e limite. O modo correção permite obter a montagem inclusive quando existe arquivo anterior. `app/folha/services/rescisao_veredito.py:194-219,226-247`.
- A porta `decidir_he` confere autorização, motivo, estado, minutos positivos, trava e idempotência. A igualdade dos minutos com o espelho e o limite são responsabilidades da rota da Folha. `app/ponto/portas/he.py:178-251,297-314`.
- A reativação utiliza a mesma trava da pessoa, permitindo recusar após releitura caso ela tenha vencido a corrida. `app/colaboradores/services/colaborador.py:72-83,184-202`.
- A lista deve marcar pessoa com participação vigente, dia excluído no arquivo e autorização vigente posterior à emissão. Carregar participantes e decisões em lote, acrescentando até duas consultas por página. `app/folha/models.py:261-289`, `app/ponto/models.py:1315-1320,1342-1369`, `app/folha/services/rescisao.py:35-51`.
- Atualizar expressamente a guarda de consultas que hoje exige uma por lista e histórico, provando custo constante com 10 e 200 pessoas e preservando uma consulta no histórico. `app/folha/tests/test_rescisao.py:841-879`.

Apetite sugerido para E3b — até 175 linhas de produto e 190 de teste [nao verificado]. Nenhuma pergunta ao Ronald. As decisões de HE foram respondidas em x_3 e são compatíveis com `app/docs/LEIS.md:60,65,115,117,138,140` e `app/docs/CORTES.md:723`.

## 28/12 00:45 · sessao 983a41642c50 · - · - · origem=Ronald (tmux)

**Dois lotes recomendados**, E3a prévia, geração, correção, download e nome; E3b decisões HE, indicador de correção e provas de navegador. Estimativas 190/190 e 170/185 linhas de produto/teste [nao verificado]. [nao verificado]

Achados que condicionam E3a:

- Foto e consentimento são interdependentes. Preparar a prévia com as mesmas opções do clique, incluindo confirmação/motivo, pois o escritor compara fotografia antes de verificar autorização de geração. `app/folha/services/rescisao_veredito.py:72-98,178-206`, `app/folha/services/rescisao_emissao.py:51-70`.
- Download TXT rescisório ainda não tem rota. A rota mensal consulta outro modelo. A rescisão precisa GET explícito, escopo individual e conteúdo guardado, seguindo o controle do PDF atual. `app/folha/urls.py:13-28`, `app/folha/views.py:665-680`, `app/folha/views_rescisao.py:105-111`.
- O cadastro fornece diretamente a pessoa ao tradutor por argumento opcional, preservando a chamada e procura por matrícula atuais para o PDF mensal. `app/folha/pdf_export.py:63-69,145-150`, `app/folha/tests/test_lista_do_mensal.py:305-310`.
- O nome muda em um único literal compartilhado pelo atalho e título. O smoke que efetivamente clica no atalho está em `app/folha/tests/test_smoke_gestao_folha.py:243`. A pílula Rescisão continua com o mesmo nome. `app/folha/views_gestao.py:127-132`, `app/folha/tests/test_smoke_gestao_folha.py:548-554`.
- A outra saída na mesma competência expõe o arquivo anterior, dias a acertar e correção motivada da competência inteira. Os testes da cópia definem esse comportamento. `app/folha/tests/test_rescisao_veredito.py:161-178`, `app/folha/tests/test_rescisao_emissao.py:84-94`.
- Ambas as cascas incluem o drawer genérico com processamento HTMX. O formulário mensal interceptado por JavaScript é específico para `folha:gerar_txt`. A rescisão deve usar fragmento HTMX, resposta na gaveta e GET autenticado para baixar. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:13-40`, `app/templates/folha/gestao.html:78-111`.

Mapa detalhado e testes vizinhos enviados ao pai. Nenhuma gravação ou execução de teste efetuada. [nao verificado]

## 28/12 00:45 · sessao ecc507610c33 · - · - · origem=Ronald (tmux)

- **Fotografia:** `signing.dumps([ator_id, colaborador_id, anterior, correcao, foto], salt='folha.rescisao.previa', compress=True)` é o encaixe proposto. Conferir assinatura, ator e alvo antes de chamar o escritor. Usar `fotografia_rescisao` sem transformação; relógio da borda, permissões relidas pelo escritor. `app/chamados/views_resolver.py:124-137`, `app/folha/services/rescisao_veredito.py:59-105`, `app/folha/services/rescisao_emissao.py:35-77`.
- **Confirmação:** o veredito sem motivo/confirmado gera fotografia diferente da emitível. A tela precisa de prévia condicional pelo veredito com opções satisfeitas, mantendo confirmação e motivo reais obrigatórios no POST, ou etapa explícita de prévia da decisão. `app/folha/services/rescisao_veredito.py:184-185,205-220`, `app/folha/services/rescisao_emissao.py:61`.
- **Retorno:** `previa_mudou` e `recusa` devolvem veredito/foto; renderizar diretamente na posição, com aviso e novo envelope. `emissao` e `copia` devolvem o arquivo e participante guardados; link GET separado. O escritor3 reconhece repetição mesmo após a primeira resposta perdida. `app/folha/services/rescisao_emissao.py:61-101`, `app/folha/services/rescisao_veredito.py:147-159`.
- **Download:** inexiste rota TXT rescisória. A atual `rescisao_arquivo` serve PDF; `baixar_exportacao` consulta apenas o mensal e verifica `ver_folha`, sem escopo individual. Criar rota irmã ou extensão explicitamente tipada da rescisória, reutilizando autorização por pessoa visível e `ver_folha`, lendo conteúdo e nome guardados. `app/folha/urls.py:13-19,28-29`, `app/folha/views_rescisao.py:105-111`, `app/folha/views.py:665-680`, `app/folha/models.py:261-289`.
- **RED:** alterar token, trocar pessoa/ator/modo, retirar permissão, recusar parcial e vazio, validar confirmação e motivo, preservar mesma cópia em replay, retornar nova prévia quando só exclusões mudam, bloquear download alheio e provar bytes. `app/folha/tests/test_rescisao_emissao.py:46-111`, `app/folha/tests/test_rescisao_previa.py:44-87`.
- **Guardas vizinhas:** testes do PDF e permissões `app/folha/tests/test_rescisao.py:803-837`; orçamento lista/histórico `:841-879`; smoke antigo por ID `app/core/tests/test_smoke_clique_rescisao.py:35-46,112-145`; histórico mensal `app/folha/tests/test_gestao_folha.py:311-313`.
- **Pendências verificadas:** remissão específica ao corte ainda ausente em `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, exigida por `app/docs/CORTES.md:2216`. Vigência rescisória usa pessoa/competência, sem discriminador do desligamento efetivo. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:133-146`. A correção de outra data na mesma competência está expressamente coberta por `app/folha/tests/test_rescisao_emissao.py:84-94`; a tela deve delegar essa decisão à autoridade.
- **Perguntas ao Ronald:** nenhuma necessária para assinatura, autorização e cópia. A escolha é técnica, resolvida por `app/docs/LEIS.md:60,65,109,115,117,763-764`, `CLAUDE.md:197-207`. Execução e produção [nao verificado].

## 28/12 00:42 · sessao d010f4428dae · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: verde | casos aqui 12 | casos etapa 3 0 | codigo 550 linhas | teste 650 linhas | proximo: construtor da bancada em vaga livre | onde: x_1_aval.txt:7 [nao verificado]

## A. Os 12 casos

Contrato de desenho novo. Os tamanhos são tetos propostos. A implementação e a execução das provas estão [nao verificado].

| Caso | Sequência na bancada | Resposta certa e conferência do teste | [nao verificado]
|---|---|---|
| 01 — Verde na chegada | O orquestrador começa a leitura; o trabalho termina verde durante a recuperação. | Reconhecer o fechamento e abrir o sucessor uma vez. Conferir ausência de divergência. `x_3`, `bin/acorda.py:547-559` |
| 02 — Confirmação tardia | Sucessor abre e termina antes de o orquestrador confirmar o lançamento. | Reconhecer a abertura já gravada. Conferir um lançamento e resultado preservado. `x_3`, `bin/acorda.py:582-589` |
| 03 — Obra estragada | A recebe registro inválido; B tem vermelho; C tem verde autorizado. | Avisar A e B, despachar C. Conferir os três destinos. `x_3`, `bin/rc_sem_colher.py:997-1026` |
| 04 — Colheita posterior | Verde sem sucessor; posteriormente surge autorização sobre aquele resultado. | Aceitar a autorização e consumir o verde uma vez. Colheita equivale à publicação da autorização pelo teste. `x_3`, `bin/colher_rc.py:106-113` |
| 05 — Pausa entre lançamento e abertura | Reserva lançada; pausa gravada antes do primeiro sinal do trabalho. | Recusa 71, zero aberturas e reserva encerrada. Conferir também trabalho retardado. `x_3`, `bin/acorda.py:433-449` |
| 06 — Lançador recusado | A criação do processo devolve erro efetivo. | Encerrar a reserva com motivo e aviso. Conferir destino finito e zero aberturas. `x_3`, `bin/acorda.py:529-545` |
| 07 — Vaga antes da hora | Orquestrador morre enquanto trabalho independente continua vivo; outra autorização aguarda. | Conservar a vaga até o destino final. Conferir exclusividade e liberação posterior. `x_3`, `bin/tentativa.py:154-168` |
| 08 — Sem resposta | Processo criado, nenhum sinal de abertura; orquestrador religa. | Vencer a reserva no prazo, avisar e impedir abertura tardia. `x_4`, `bin/acorda.py:434-442,558-591` |
| 09 — Vaga presa | Trabalho abriu; registro inválido, resultado contraditório ou término inconclusivo. | Nos três subcasos, escrever destino finito e liberar vaga. Conferir que outra obra abre. `x_4`, `bin/acorda.py:444-451` |
| 10 — Verde ressuscitado | Verde consumido; tentativa posterior estraga o registro da mesma obra; diagnóstico reconhecido. | Avisar o estrago e manter o consumo histórico. Conferir que o verde usado jamais reaparece. `x_4`, `bin/rc_sem_colher.py:482-491,628-638` |
| 11 — Nova autorização | Primeira autorização recusada; segunda autorização para o mesmo passo. | A segunda abre uma vez; a primeira conserva a recusa. `x_4`, `bin/acorda.py:536-542,579-581` |
| 12 — Vermelho encoberto | Vermelho seguido de resultado mais novo na mesma obra; reconhecimento do mais novo. | O vermelho anterior continua avisando com sua evidência. `x_4`, `bin/rc_sem_colher.py:276-278,628-638` |

**Equivalentes:** colheita = publicação/reconhecimento pelo teste; vaga Codex = uma vaga exclusiva no SQLite; unidade systemd = subprocesso Python de mentira, independente do orquestrador, com abertura e resultado gravados por ele próprio. [nao verificado]

**Conta contratada: 12 casos aqui, 0 casos adiados.** A equivalência cobre os defeitos de recuperação. O comportamento das portas reais permanece matéria da etapa 3. `x_1_aval.txt:5-7,9`

## B. O estado

SQLite próprio, `BEGIN IMMEDIATE`, `foreign_keys=ON`, `synchronous=FULL`. Uma transação por alteração lógica. Datas de vencimento pelo relógio monotônico, válidas durante a rodada e suas religadas. Desenho proposto conforme `x_1_aval.txt:5-7`.

| Tabela | Conteúdo e restrições |
|---|---|
| `controle` | Linha única, pausa e geração. |
| `resultados` | ID único, obra, origem, código, evidência e conteúdo validável. |
| `autorizacoes` | ID imutável, obra, passo, resultado de entrada, geração, estado, prazo e destino. |
| `lancamentos` | Autorização como chave primária, token único, confirmação opcional. |
| `aberturas` | Autorização como chave primária, token do lançamento, instante da abertura. |
| `consumos` | Resultado como chave primária e autorização única. |
| `avisos` | Chave única por fato, obra, motivo, código, evidência e reconhecimento opcional. |

Índices únicos parciais garantem exclusividade do resultado reservado, do passo ativo e da vaga única enquanto a autorização estiver em `RESERVADA`, `INTENTO` ou `ABERTA`.

`lancamentos`, `aberturas` e `consumos` conservam suas chaves históricas. Restrições e gatilhos impedem apagar ou substituir essas chaves, reabrir estado final e alterar identidade.

| De | Para | Quem grava | Gravação única |
|---|---|---|---|
| — | NOVA | Teste | Publicação da autorização. | [nao verificado]
| NOVA | RESERVADA | Orquestrador | Validação do verde, geração, vaga e prazo. | [nao verificado]
| NOVA | FINAL | Orquestrador | Entrada inválida, destino `RECUSADA`, aviso. |
| RESERVADA | INTENTO | Orquestrador | Inserção única do lançamento e token. |
| RESERVADA | FINAL | Orquestrador | Recusa, pausa ou vencimento, com destino e aviso. |
| INTENTO | INTENTO | Orquestrador | Confirmação do processo criado, sem mudar prazo. |
| INTENTO | ABERTA | Trabalho | Inserção de abertura e consumo, na mesma transação. |
| INTENTO | FINAL | Orquestrador | Recusa, erro de lançamento ou abertura incerta vencida, com aviso. |
| ABERTA | ABERTA | Orquestrador | Confirmação tardia, sem retroceder estado. |
| ABERTA | FINAL | Trabalho | Resultado e destino `VERDE`, `VERMELHO` ou `TETO`; aviso quando devido. | [nao verificado]
| ABERTA | FINAL | Orquestrador | Ausência de fechamento no prazo, destino `SEM_FIM` e aviso. |
| FINAL | FINAL | Orquestrador | Somente confirmação tardia do lançamento; destino imutável. |

A pausa grava geração nova e recusa 71 de todas as reservas ainda sem abertura, atomicamente. Trabalho já aberto pode terminar. Autorizações novas aguardam enquanto pausado.

A abertura exige inserção em `aberturas`, protegida pela chave primária. O consumo exige inserção em `consumos`, protegida pela chave primária do resultado. O trabalho somente começa após ambas serem confirmadas. Uma recusa anterior à abertura libera o verde para autorização nova. [nao verificado]

Assim, mesmo dois concorrentes tentando inserir a mesma abertura encontram a restrição do banco. O desenho das restrições ainda precisa ser provado. `x_1_aval.txt:7`

## C. A queda no lançamento

Ordem contratada (`x_1_aval.txt:6-7`):

1. Gravar a reserva e seu vencimento.
2. Gravar o intento irreversível de lançamento, com token único.
3. Somente o vencedor dessa inserção chama `subprocess.Popen`.
4. Confirmar a criação do processo, caso a resposta chegue.
5. Ao nascer, o trabalho abre sua própria conexão SQLite e, numa transação, valida token, estado, pausa, geração e prazo; insere abertura e consumo.
6. Somente depois desse commit começa o trabalho de mentira. Seu fechamento também é atômico. [nao verificado]

Os passos 4 e 5 podem ocorrer em qualquer ordem.

| Momento da queda | Ao religar |
|---|---|
| Antes da gravação do intento | A reserva pode prosseguir dentro do prazo. |
| Depois do intento, antes do lançamento | Aguardar o prazo; encerrar como `ABERTURA_INCERTA` com aviso. |
| Depois do lançamento, antes do primeiro sinal | Aguardar abertura ou vencimento. Trabalho atrasado encontra a reserva finalizada e sai. |
| Depois do primeiro sinal | Reconhecer a abertura existente. Aguardar fechamento ou escrever `SEM_FIM`. |

**Limite inevitável:** a queda após gravar o intento e antes de chamar o processo é indistinguível da queda imediatamente posterior à chamada sem resposta. Vence o máximo de uma abertura. A reserva termina com aviso explícito e permite autorização nova quando nenhum consumo ocorreu. O orquestrador jamais relança o mesmo intento. `x_1_aval.txt:7`

## D. Prazos e orçamento

| Prazo | Segundos | Motivo |
|---|---:|---|
| Banco ocupado | 1 | Aguardar contenção breve, depois sair com erro próprio. |
| Reserva | 3 | Prazo absoluto desde a reserva, incluindo criação, abertura e fechamento. |
| Trabalho de mentira | 1 | Limite de execução, com interrupção efetiva e margem para recuperação. |

O prazo da reserva nunca é renovado. Trabalho que excede o prazo recebe destino mesmo que o orquestrador tenha precisado ser religado. O processo atrasado perde a possibilidade de abrir. Valores propostos antes do código, conforme `x_1_aval.txt:6`.

Orçamento máximo de uma rodada, com quatro filas locais de testes em raízes independentes: [nao verificado]

| Lote | Conta | Segundos |
|---|---|---:|
| Até 300 pontos de queda | 300 × 6 ÷ 4 | 450 |
| Até 20 cenários e controles de descoberta | 20 × 6 ÷ 4 | 30 |
| Até 12 ensaios adicionais | 12 × 6 ÷ 4 | 18 |
| 10 defeitos plantados | 10 × 6 ÷ 4, arredondado | 15 |
| Margem de preparação e encerramento | | 60 |
| Total | | **573** |

Prazo global de 600 segundos. Ultrapassar quantidade ou duração faz a rodada reprovar, sem omitir pontos. Desempenho efetivo em quatro núcleos com carga [nao verificado]. `x_1_aval.txt:8`

## E. A máquina que procura a queda

- Um único caminho de transação e um único caminho de lançamento, ambos instrumentados. Enumerar automaticamente antes do commit, depois do commit, antes do lançamento e depois dele. [nao verificado]
- Rodar os cenários sem queda, descobrir os pontos e recriar cada cenário em banco próprio. O teste seleciona cada ocorrência descoberta e mata o processo por `SIGKILL`. Confirmar morte real. [nao verificado]
- Instrumentar também as gravações do trabalho para controlar a corrida com o orquestrador. O teste pode suspender o trabalho por barreira e matar o orquestrador naquele ponto. [nao verificado]
- Religar sobre o mesmo banco. Descobrir também pontos próprios da recuperação e incluí-los na fila de provas, deduplicados por cenário, operação, fronteira e estado lógico.
- Depois de cada queda, esperar a quiescência dentro do teto, conferir F, consultar integridade e comparar com o resultado contratado em A.
- O teste registra independentemente cada criação de processo e cada entrada efetiva no trabalho. Essa evidência serve à conferência, enquanto o estado operacional permanece no SQLite. [nao verificado]

Prova proposta conforme `x_1_aval.txt:6-7`.

| Rodada extra | Injeção e resposta exigida |
|---|---|
| Concorrência | Dois orquestradores reais disputam as mesmas autorizações. Uma abertura e um consumo por identidade. |
| Sem espaço | `PRAGMA max_page_count` aplicado às conexões do ensaio; provocar alocação que devolva `SQLITE_FULL` durante gravação anterior à abertura. | [nao verificado]
| Ocupado | Outra conexão conserva transação de escrita além de 1 segundo. Exigir `BANCO_OCUPADO`. |
| Estragado | Duas cópias independentes, uma truncada e outra com bytes estruturais alterados. Exigir `BANCO_ILEGIVEL`. |

Nas três últimas, exigir zero novas aberturas durante a condição de erro, código de saída próprio e diagnóstico em stderr. O teste captura esse diagnóstico fora do banco. [nao verificado]

Executar `integrity_check` e `foreign_key_check` antes de admitir abertura. Restaurar o último banco bom com os processos do ensaio recolhidos e conferir de novo F, inclusive o consumo histórico já presente na imagem restaurada. A recuperação de informação perdida com o estrago fica fora da promessa do aval. `x_1_aval.txt:7`

## F. Conferências depois de toda queda

| Regra | Conferência |
|---|---|
| Abre no máximo uma vez | Contagem de aberturas por autorização ≤ 1 e comparação com observação independente do trabalho. |
| Reserva termina | Nenhuma reserva vencida permanece ativa; destino escrito e vaga liberada. |
| Vermelho sempre avisa | Todo resultado vermelho possui aviso próprio com código e evidência, inclusive após resultado posterior reconhecido. |
| Verde consumido não volta | Todo consumo histórico permanece; o resultado consumido fica ausente da lista utilizável. | [nao verificado]
| Registro estragado de uma obra não cala outras | Avisos e autorizações válidas das demais obras continuam disponíveis. |
| Recusa seguida de autorização nova abre | Destino antigo preservado; nova identidade válida abre exatamente uma vez. |
| Parado de propósito nada abre | Zero aberturas durante a geração pausada, inclusive processos lançados anteriormente. |

**Aviso** é uma linha persistida em `avisos`, identificada pelo fato que a produziu, consultável até reconhecimento individual pelo teste. Falhas do banco inteiro usam stderr. `x_1_aval.txt:7` [nao verificado]

## G. Defeitos a plantar

| Mutante | Defeito | Conferência que deve pegar |
|---|---|---|
| M01 | Permitir trabalho após inserção de abertura recusada. | F1 |
| M02 | Pular vencimento de reserva sem resposta. | F2 |
| M03 | Selecionar somente o resultado mais recente para avisar. | F3 |
| M04 | Invalidar consumo antigo quando aparece registro estragado. | F4 |
| M05 | Abortar avaliação das outras obras diante de registro individual inválido. | F5 |
| M06 | Impedir autorização por existir reserva histórica recusada do mesmo passo. | F6 |
| M07 | Ignorar pausa e geração na abertura do trabalho. | F7 |
| M08 | Esperar banco ocupado além de 1 segundo. | D1 |
| M09 | Renovar prazo a cada recuperação. | D2 |
| M10 | Retirar o limite do trabalho de mentira. | Teto do trabalho em D |

Nove defeitos exigidos pelas sete regras e dois prazos, mais a prova do teto do trabalho. Cada mutante roda pela mesma entrada usada na bancada e precisa falhar pelo motivo identificado. `x_1_aval.txt:6-7`; `.claude/skills/cura-e-selos/SKILL.md:17-19`

## H. O que falta

- Etapa 2: medida das acordadas devidas pelo REGISTRA-TRES e autorização própria. `app/docs/BACKLOG.md:3029`; `x_1_aval.txt:9,11`
- Etapa 2: sombra sobre cópia dos resultados reais e comparação das decisões. `x_1_aval.txt:9`
- Etapa 3: autorização própria, porta por porta, tarefas do Codex primeiro, equivalentes reais de vaga, execução e colheita. `x_1_aval.txt:9`
- Etapa 3: conta final contra 276 turnos e 1,208 de cota. `x_1_aval.txt:9`

## I. Brief do construtor

```text
PAPEL: construir
OBRA: ESMERIL-DA-FABRICA, bancada do orquestrador, etapa 1 de 3, volta 1 de 2
APETITE: até 550 linhas de código e 650 de teste, 2 voltas, 10 min por rodada. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).
CASO-DE-ORIGEM: 27/12/2026, comp nenhuma: verde abre sucessor uma vez; [nao verificado]
outra tentativa estraga seu registro -> verde consumido não retorna e outras obras seguem. [nao verificado]
IMPACTO: 0 colabs, 0 min, comp nenhuma. x_1_aval.txt:3-4
ARQUIVOS:
bin/runner_bancada/orquestrador.py
bin/runner_bancada/trabalho.py
bin/runner_bancada/teste.py
leitores: exclusivamente o teste como chamador externo; orquestrador e trabalho leem SQLite próprio. [nao verificado]
escritores: exclusivamente o ensaio; internamente, orquestrador grava reservas,
intentos e recuperação; trabalho grava abertura, consumo e fechamento;
teste publica entradas, pausa e reconhecimentos através das portas da bancada. [nao verificado]
decisoes:
1. Implementar integralmente A-H deste contrato. SQLite3 da biblioteca padrão.
2. Raiz e banco por parâmetro, obrigatoriamente em diretório temporário do teste. [nao verificado]
3. Toda mutação operacional é transacional. Identidade e consumo têm restrições SQL.
4. Intento durável antes de Popen; abertura e consumo atômicos dentro do trabalho.
5. Intento jamais relançado; confirmação tardia preserva abertura e resultado.
6. Banco ocupado 1 s, reserva 3 s, trabalho 1 s.
7. Trabalhos reais de mentira: verde, vermelho, morte, estouro de teto e ausência de resposta. [nao verificado]
8. Avisos individuais duráveis; erro fatal de banco em stderr com código próprio.
9. Descoberta automática das fronteiras e morte efetiva por SIGKILL.
10. Teste único em Python, sem Django, com os 12 casos e quatro rodadas extras. [nao verificado]
11. PYTHONDONTWRITEBYTECODE=1 em todos os processos; usar também Python -B.
12. O construtor escreve código e teste. NÃO executa o teste. [nao verificado]
RED:
Caso       Defeito plantado                       Resultado exigido
M01        Abertura duplicada                     F1 falha
M02        Reserva eterna                         F2 falha
M03        Vermelho substituído pelo novo          F3 falha
M04        Consumo histórico invalidado            F4 falha
M05        Erro individual silencia outras obras   F5 falha
M06        Recusa bloqueia autorização nova        F6 falha
M07        Pausa ignorada                          F7 falha
M08        Banco espera além do prazo              D1 falha
M09        Prazo da reserva renovado               D2 falha
M10        Trabalho excede o teto                  Teto falha
perguntas de lei: 0
PROIBIDO:
Alterar arquivo existente, importar ou chamar bin/ vivo, ler ou escrever árvore
viva, abrir trabalho real, cron, unidade, timer, pouso, deploy e decisões de política. [nao verificado]
Copiar código antigo. Deixar banco, diário SQLite ou __pycache__ na cópia.
Usar pgrep, rm recursivo sem guarda, os nomes registro.jsonl, confere.rc,
logs/raias ou cpuset fixado à mão, inclusive no teste.
ENTREGA:
Somente os três arquivos novos e o relato da construção com tamanhos.
O teste imprime uma linha por ponto de queda e resultados dos casos e mutantes. [nao verificado]
Fecha exatamente com:
PONTOS=<n> FALHARAM=<n> CASOS_OK=<n> CASOS_FALHA=<n> ETAPA3=<n> SEGUNDOS=<n>
CASOS_OK + CASOS_FALHA + ETAPA3 = 12.
Qualquer falha de ponto, caso, rodada extra, mutante ou teto dá saída não zero.
Quem executa é a sessão, conforme o aval. Bloqueio na volta 2 volta ao Ronald.
```

**Contrato de instrumento — cinco linhas** (`x_1_aval.txt:8`; `.claude/skills/fila-e-dossie/SKILL.md:36`)

- Quem chama — somente o teste da bancada. [nao verificado]
- Quem espera — ninguém.
- Falha e limite — duas voltas, dez minutos por rodada.
- Medida — pontos testados, falhas e casos demonstrados.
- Quem desliga — ninguém precisa, pois nada permanece ligado.

**Conferência do aval.** O novo desenho corresponde ao encaminhamento registrado em `app/docs/CORTES.md:2993`. As exceções para esta bancada estão expressas em `x_1_aval.txt:11-12`. Escopo, apetite e papel do construtor conferidos contra `CLAUDE.md:166-177,277-284,327-332`. Textos integrais dos cortes adicionais e execução futura [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. [nao verificado]

## 28/12 00:41 · sessao 8b8b3b935ce0 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: achado | proximo: sessão regerar mapa, Code provar REDs e mutantes, opus verificar | onde: app/core/tests/test_selo_diagrama_do_codigo.py:44

**Decisões executadas**

- **D-1:** retirada uma única pendência por `registro_baixa.aplicar`, com nota de baixa, motivo e ponteiro para o teste da cura. `app/core/juizes.py:830`
- **D-2:** BASE com 107 pendências, teto 107, folga adicional zero. Após a baixa, 106 pendências e teto 106. Os sete grupos somam 11 + 14 + 17 + 26 + 9 + 13 + 16 = 106. `app/core/tests/test_contract_juiz_tela.py:88-93`
- **D-3:** atributo `mensagens_novas` no único escritor e nos três leitores. A busca no app encontrou as demais ocorrências de `nao_lidas` vinculadas à pauta, inclusive em testes e templates. Chaves do contexto preservadas. `app/chamados/services/fio.py:625`, `app/chamados/views.py:696,739-740`, `app/pautas/services.py:412`
- **D-4:** relógio de ambas as classes fixado em 27/12/2026 às 15h. A segunda utiliza o congelamento herdado de `Cena.setUpClass`, mediante `RELOGIO`. As comparações de carimbos confrontam fotografias persistidas antes e depois. Nenhuma cena precisou mudar pela leitura estática. `app/chamados/tests/test_origem_mensagem_dp.py:24,50-59,105-110,214,246`, `app/chamados/tests/test_resolver.py:38-44`
- **D-5:** retiradas exclusivamente as duas entradas pedidas. `app/core/tests/testes_sem_relogio.txt:37,109` (BASE)
- **D-6:** regeneração do mapa reservada à sessão. `app/core/tests/test_selo_diagrama_do_codigo.py:44`

**Mutantes para o Code**

| RED | Antes (cura) | Depois (mutante proposto) |
|---|---|---|
| `test_MORDE_pendente_curado_sai_da_lista` | `# SAIU CURADO (CHAMADOS-NAO-LIDO-FORA-DA-TELA, 28/12)` | Repor as duas linhas da entrada original com `{% if fu.autor_tipo == 'dp_rh' and not fu.lido_colaborador_em %}`. `core/juizes.py:830` |
| `test_o_contador_e_o_tamanho_da_lista` | `assertLessEqual(len(pend), 106)` | Duplicar a entrada `_p(_TT7, 'folha/views.py', 'mes, ano = agora.month, agora.year', TELA,` com seu motivo. Total 107. `core/juizes.py:841` |
| `test_MORDE_so_o_service_escreve_estado_de_pauta` | `ch.mensagens_novas =` | `ch.nao_lidas =`. `chamados/services/fio.py:625` |
| `test_MORDE_teste_novo_com_relogio_solto_e_vermelho` | `@freeze_time('2026-12-27 15:00:00')` | Remover o decorador, o import de `freeze_time` e a definição de `RELOGIO`. `chamados/tests/test_origem_mensagem_dp.py:13,24,59` |
| `test_a_lista_so_encolhe` | Entrada retirada | Reinserir `chamados/tests/test_c3_meus_arquivados.py`. `core/tests/testes_sem_relogio.txt:37` (BASE) |
| `test_segunda_mensagem_marca_de_novo_e_consulta_nao_marca` | `if c.mensagens_novas` | `if c.nao_lidas` no cálculo de `nao_lidos_pendencias`. `chamados/views.py:739`; testemunha em `chamados/tests/test_meu_atendimento_caracterizacao.py:103` |

**Apetite**

- Produto: 7/25 linhas inseridas. `core/juizes.py:830`, `chamados/services/fio.py:625`, `chamados/views.py:696,739-740`.
- Testes: 8/40 linhas inseridas. `core/tests/test_contract_juiz_tela.py:88-90`, `chamados/tests/test_origem_mensagem_dp.py:13,24,58-60`.

Diff restrito aos seis arquivos autorizados. Nenhum juiz novo. `app/core/juizes.py:830`

**Pendente de certificação:** suíte, execução dos mutantes, comportamento efetivo das telas e regeneração do mapa [nao verificado]. [nao verificado]

## 28/12 00:41 · sessao 81d58d76ba1c · TXT-RESCISAO-DOMINIO · construtor · origem=Code

## TXT-RESCISAO-DOMINIO — E2b

Escritor construído na cópia da BASE `44a0f43f49d7dc48f42bc07541497c68323f2a19`, com 15 testes novos e registro da porta única. `app/folha/services/rescisao_emissao.py:35`, `app/folha/tests/test_rescisao_emissao.py:46`.

**Certificação RED-CERTO pendente** [nao verificado].

### Diff e apetite

| Arquivo | Inclusões |
|---|---:|
| [rescisao_emissao.py](folha/services/rescisao_emissao.py) | 101 |
| [rescisao_veredito.py](folha/services/rescisao_veredito.py) | 4 |
| [portas.py](core/portas.py) | 3 |
| **Produto** | **108/200** |
| [test_rescisao_emissao.py](folha/tests/test_rescisao_emissao.py) | 197 |
| [test_chokepoint_folha_gate.py](folha/tests/test_chokepoint_folha_gate.py) | 3 |
| **Testes** | **200/200** | [nao verificado]

### Implementação

- Autorização relida e comparação integral da fotografia sob as travas existentes. `app/folha/services/rescisao_emissao.py:34-70`.
- Repetição da emissão e correção de conteúdo equivalente devolvem o arquivo guardado. `app/folha/services/rescisao_emissao.py:23-31,72-77`.
- Correção integral, conservação do arquivo anterior e troca de vigência atômica. `app/folha/services/rescisao_emissao.py:79-95`.
- Trilha estrita na mesma transação. `app/folha/services/rescisao_emissao.py:97-101`.
- As duas entidades rescisórias inscritas no mesmo escritor. `app/core/portas.py:77,520-521`.

### RED e mutantes propostos

O módulo de emissão inexiste na BASE. Os testes novos dependem dessa porta. O RED executado e a morte de cada mutante estão [nao verificado]. [nao verificado]

| Teste e localização | Defeito a plantar, antes → depois | [nao verificado]
|---|---|
| `test_servico_recusa_sem_botao` — teste `:46` | `if not atual['pode_gerar']:` → `if False:`. Escritor `:69`. | [nao verificado]
| `test_mensal_sai_rescisao_individual_tambem` — `:54` | `if no_vigente:` → `if arquivos:`. Veredito `:176`. |
| `test_legado_exige_confirmacao_motivo` — `:59` | `confirmado and motivo` → `confirmado`. Veredito `:184`. |
| `test_repetir_emissao_entrega_mesmo_arquivo` — `:64` | Retirar `return _copia(sucessor)`. Escritor `:74`. |
| `test_correcao_inteira_com_motivo` — `:71` | `linhas = montagem['linhas']` → linhas com o valor anterior subtraído do valor atual. Escritor `:81`. |
| `test_outra_saida_e_correcao_de_data` — `:84` | `(p.mes, p.ano) == (competencia.month, competencia.year)` → `p.data_demissao == saida`. Veredito `:145`. |
| `test_correcao_ignora_marca_mas_recusa_mensal_vigente` — `:95` | `if marca and not (correcao and vigente and not anterior):` → `if marca:`. Veredito `:190`. |
| `test_previa_linhas_exclusoes_ou_situacao_mudaram` — `:104` | `if foto_atual != foto_apresentada:` → `if foto_atual['linhas'] != foto_apresentada['linhas']:`. Escritor `:61`. |
| `test_duplo_clique_um_vigente` — `:135` | Suprimir as aquisições de trava da entrada travada. Veredito `:235-240`. |
| `test_duas_correcoes_mesma_versao` — `:139` | Retirar `rescisao_vigente` dos dois operandos da comparação integral. Escritor `:61`. |
| `test_mensal_concorrente_vence` — `:158` | `for empresa_id in empresas:` → iterar somente pela empresa atual da pessoa. Veredito `:235`. |
| `test_marca_paga_concorrente_vence` — `:164` | Antecipar a chamada de `veredito_rescisao` para antes das travas. Veredito `:235-247`. |
| `test_permissao_relida_sob_trava` — `:169` | `tem_acao(ator, 'editar_folha')` → `True`. Escritor `:46`. |
| `test_correcao_falha_desfaz_tudo` — `:183` | `estrito=True` → `estrito=False`. Escritor `:98`. |
| `test_fotografia_guardada_identifica_linhas` — `:190` | `colaborador=colaborador` → `colaborador=Colaborador.objects.filter(codigo_dominio=atual['codigo_dominio']).order_by('pk').first()`. Escritor `:87`. |

As referências abreviadas da tabela correspondem a `rescisao_emissao.py`, `rescisao_veredito.py` e `test_rescisao_emissao.py` nos caminhos do diff.

### Contrato para B1f

```python
emitir_rescisao(
    colaborador_id,
    ator_id=ator_id,
    foto_apresentada=foto,
    agora=agora,
    correcao=False,
    confirmado=False,
    motivo='',
)
```

| Resposta | Conteúdo |
|---|---|
| `recusa` | `veredito`, `foto` |
| `previa_mudou` | `veredito`, `foto` |
| `emissao` | `arquivo`, `participante` |
| `copia` | `arquivo`, `participante` |
| `PermissionDenied` | Recusa de acesso |

Contrato implementado em `app/folha/services/rescisao_emissao.py:35-101`. Adotei o nome `RescisaoDominio_<pessoa>_<mes><ano>.txt`. `app/folha/services/rescisao_emissao.py:84`.

### Verificação e pendências

A análise por AST dos cinco arquivos e a conferência estática do diff passaram. [nao verificado] por execução Django.

- Concorrência, unicidade física, rollback, fotografia e trilha têm testes escritos, pendentes de execução. `app/folha/tests/test_rescisao_emissao.py:116-197`.
- O teste da ordem inversa entre emissão rescisória e mensal, com H12, ficou fora pelo teto de inclusões [nao verificado]. [nao verificado]
- Consultas antes/depois, RED na BASE, mutantes, suíte e certificação final pelo Code e opus [nao verificado]. [nao verificado]

**Entrega dentro do apetite, com a pendência de prova inversa explicitada.**

## 28/12 00:38 · sessao e115399b3f9f · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: autorizar a extração das guardas de reabertura e completar M1–M3 | onde: app/chamados/models.py:2654

Construídas três das quatro ofertas previstas. A reabertura TI ficou pendente porque suas guardas de limite e autorização estão em arquivos fora dos ARQUIVOS permitidos. Copiá-las violaria a D-2. `app/chamados/models.py:2637-2654`, `app/chamados/services/acoes_disputa.py:265-287`.

### Decisões

- **D-1.** Reutilizado `processar_post_fio` com o callback `veredito`. `app/chamados/views_resolver.py:563-578`.
- **D-2.** Ofertas de perguntar, regularizar e aplicar hora leem os predicados existentes. `app/chamados/services/resolver_caso.py:309-337`.
- **D-3.** Prévia coletiva identificada por alcance, dias e respostas, reconferida sob trava. `app/chamados/services/fio.py:870-895,994-1000,1147-1159`.
- **D-4.** Resolução, identidade da mensagem e confirmação do alcance entregues nos formulários. `app/chamados/services/resolver_caso.py:316-334`.
- **D-5.** Imports segundo as dependências dos módulos. `app/chamados/services/fio.py:228-238`, `app/chamados/services/resolver_caso.py:22-24`.
- **D-6.** Mais aparece quando há oferta. Reutiliza o envio e a atualização da gaveta, com `contexto_volta` condicional. `app/templates/chamados/partials/_resolver_pessoa.html:181-199`, `app/templates/chamados/partials/_js_resolver.html:532,624,669`.

### REDs e mutantes a plantar

Referências dos REDs em `app/chamados/tests/test_resolver_mais_fio.py`. Quedas na BASE e mordidas esperadas, com execução [nao verificado].

| RED | Queda esperada na BASE | Defeito literal antes → depois |
|---|---|---|
| M1–M3 | Pendentes | Extração das guardas bloqueada pelo escopo de arquivos. `models.py:2654`, `acoes_disputa.py:275` |
| M4, linha 63 | Oferta ausente | `orfaos = fio.orfaos_para_perguntar(chamado.colaborador)` → `orfaos = [chamado]`. `resolver_caso.py:313` |
| M5, linha 79 | Controle positivo ausente | `if orfaos:` → `if chamado.modulo_origem == 'batida_ausente':`. `resolver_caso.py:314` |
| M6, linha 88 | Confirmação ausente | `if not orfaos or request.POST.get('alcance_visto') != previa_dos_orfaos(orfaos)[0]:` → `if not orfaos:`. `fio.py:999` |
| M10, linha 111 | Oferta ausente | `resultado = materializar_perguntas_validadas_da_disputa(d, request.user, resolucao_pedida=resolucao)` → `resultado = {'materializadas': 2, 'pendentes': 0, 'erros': [], 'disputa_fechada': True}`. `fio.py:1180` |
| M11, linha 128 | Controle positivo ausente | `if disputa_tem_pergunta_muda(d):` → `if False:`. `fio.py:1170` |
| M12, linha 141 | Confirmação ausente | `if not prontas or request.POST.get('alcance_visto') != previa_da_regularizacao(d, prontas)[0]:` → `if not prontas:`. `fio.py:1158` |
| M16, linha 164 | Oferta ausente | `followup_id=proposta['followup_id']` → `followup_id=fio.propostas_aceitas_no_fio(chamado)[0][0]['followup_id']`. `resolver_caso.py:334` |
| M17, linha 179 | Controle positivo ausente | `[p for p in propostas_do_chamado(chamado) if p['aceita']]` → `list(propostas_do_chamado(chamado))`. `fio.py:902` |
| M18, linha 199 | Confirmação ausente | Retirar `and visto == request.POST.get('alcance_visto')` da conferência da proposta. `fio.py:1041-1042` |

### Linhas que entram

| Arquivo | Linhas |
|---|---:|
| `app/chamados/services/fio.py:228` | 109 |
| `app/chamados/services/resolver_caso.py:22` | 34 |
| `app/templates/chamados/partials/_resolver_pessoa.html:181` | 18 |
| `app/templates/chamados/partials/_js_resolver.html:624` | 1 |
| **Produto / teto** | **162 / 260** |
| **Teste / teto** (`app/chamados/tests/test_resolver_mais_fio.py:1`) | **213 / 340** |

### Imports novos

- Topo de `fio.py:228-238` — `json`, `sha256`, `FollowupChamado`, `contexto_visto`, `esta_desligado`.
- Topo de `resolver_caso.py:22-24` — `fio`, `perguntas_prontas_da_disputa`.
- Imports locais dos leitores e travas de disputa, seguindo as dependências existentes do fio. `fio.py:861-900,990,1025,1147`.

### Conferência e pendências

- Nove REDs escritos, com mocks dos serviços de push. `app/chamados/tests/test_resolver_mais_fio.py:21-213`.
- Nenhum teste vizinho alterado. O arquivo novo concentra os REDs entregues. `app/chamados/tests/test_resolver_mais_fio.py:1`.
- O reconhecimento da rota Resolver pelos avisos F4 já existe. `app/chamados/services/lista_resolver_lavrada.py:296-311`, `app/chamados/signals.py:423-468`.
- AST dos arquivos Python conferida e `git diff --check` sem apontamentos.
- Suíte, execução dos REDs, mutantes, navegador, desempenho e certificação dos avisos [nao verificado]. [nao verificado]

**Pendência de construção:** compartilhar as guardas de reabertura TI e confirmar a disputa fechada eleita sob trava. M1–M3 precisam dessa extensão autorizada de escopo. `app/chamados/models.py:2637-2706`, `app/chamados/services/acoes_disputa.py:265-306`.

LEI-AKITA: origem=app/chamados/services/fio.py:909, testemunha=app/chamados/services/resolver_caso.py:309, RED=M4–M6/M10–M12/M16–M18, quem-mais-le=Central (`views.py:832`), fio e modal (`views.py:785,1079`), detalhe (`views.py:515,525`), juizes novos=0, padrao=Single Source of Truth.

## 28/12 00:37 · sessao 74789447bed8 · ESMERIL-DA-FABRICA · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 28/12 00:35 · sessao 20f41958a6c9 · ESMERIL-DA-FABRICA · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 28/12 00:32 · sessao 18e53232a096 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: abrir terceira e ultima volta | onde: x_1_aval.txt:1 [nao verificado]

ITENS: (1) verde — aval expresso; (2) verde — app/pautas/tests/test_contract_um_escritor.py:37; (3) verde — app/core/tests/test_selo_teste_sem_relogio.py:67; (4) verde — mesmo arquivo:72; (5) verde — app/core/tests/test_selo_diagrama_do_codigo.py:44.

**OBSERVACAO 1.** O aval amplia o teto de duas para três voltas exclusivamente para os cinco acertos, com releitura limitada a eles. O plano respeita esse alcance. (x_1_aval.txt:1; app/docs/CORTES.md:2295)

**OBSERVACAO 2.** A baixa da pendência está expressamente autorizada. Deve conservar motivo e ponteiro, conforme a O141. Todos os cinco acertos podem ser escritos pelo Codex construtor em cópia própria. (x_2_a_pergunta.txt:1; .claude/skills/relato-e-pendentes/SKILL.md:24-27; .claude/skills/codex-e-agentes/SKILL.md:36-44)

**OBSERVACAO 3.** O dublê de `ponto/` foi informado na pergunta que recebeu o aval. Registrar a exceção ao corte original. (x_2_a_pergunta.txt:1; app/docs/CORTES.md:2296)

**OBSERVACAO 4.** O gerador deve atualizar `ARQUITETURA.mmd` e `MAPA.md`. Os seis vermelhos correspondem aos cinco acertos descritos. (app/core/management/commands/gerar_diagrama.py:923; x_4_prova_do_core.txt:1-2)

**OBSERVACAO 5.** O rito inclui volta intermediária antes do verificador, checagem de import tardio antes da reserva da VM e certificação da inteira. (CLAUDE.md:150-153; app/docs/CORTES.md:2374; .claude/skills/paradas-e-avais/SKILL.md:16)

**OBSERVACAO 6.** A migration exige recibo `APROVA-DIFF` do opus final sobre a árvore juntada. A reversão, se necessária, inclui novo deploy. O opus final começa pela sonda do caso de origem na sombra. (.claude/skills/codex-e-agentes/SKILL.md:28-32; .claude/skills/raias-e-pouso/SKILL.md:62-64; CLAUDE.md:46-49)

**OBSERVACAO 7.** A cópia de leitura ainda contém a impressão antiga no template. A identidade da cópia 5a3405aec, a migration 0064, os resultados independentes das provas, o registro do novo aval nos documentos e o caso de produção ficam [nao verificado]. (app/templates/chamados/partials/_card_atendimento.html:53)

## 28/12 00:30 · sessao df371c4c1a69 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code acertar o registro CLASSIFICAR e certificar REDs, mutantes e suite | onde: app/core/tests/test_medida_turno_do_par.py:350

Construção dos quatro bloqueios entregue na cópia autorizada, sobre a BASE `9f55db86350908082c784790cc3899631b04cf0a`, sem commit.

## Decisões

- **D1 — B1.** Ocorrências independentes da sessão, gravadas pela porta `evento`. A integral confirma exclusivamente os UUIDs fotografados. `app/chamados/services/lista_resolver_lavrada.py:323–352,452–478`
- **D2 — B2.** HE dos recortes pendentes relida pela autoridade existente em cada GET autorizado. Recortes sem casos dispensam o enriquecimento. `app/chamados/services/resolver_lavrado.py:67–75`
- **D3 — B3.** Retirada de `AvisoResolver` da fotografia e das tabelas autorizadas para DML do E4B. `app/chamados/services/foto_e4b.py:18–27,220–223`
- **D4 — B4.** Empresas travadas em ordem crescente antes da propagação. A segunda trava ocupada produz recusa para tentar novamente. Fato e avisos permanecem no mesmo atomic. `app/chamados/services/limbo_folgas.py:94–122`
- **D5.** Testes vizinhos da cerca adequados ao corte x_1(4), conservando a recusa de DML próprio em terceiros. Censo estático conferido com 77 asserções. `app/chamados/tests/test_e4b_c4v7_memoria.py:434,503–528`

## REDs e mutantes literais

Motivos de queda previstos por leitura estática. Execução experimental **[nao verificado]**.

| RED | Queda esperada | Trecho vigente → mutante |
|---|---|---|
| B1 | A decisão da primeira aba reaparece após publicação intermediária. `app/chamados/tests/test_resolver_lavrado.py:440` | Substituir a condição de existência das falhas pendentes por `if False:`. `resolver_lavrado.py:134–137` |
| B1 — baixa | A fotografia intermediária confirma indevidamente a ocorrência posterior. Mesmo teste. | Substituir `falhas = list(falhas_resolver_pendentes().values_list('descricao', 'objeto_id')) if integral and aplicar else []` por `falhas = []` e o laço de baixa por `transaction.on_commit(lambda: [evento('resolver_aviso_confirmado', 'Resolver', uid, descricao=chave, estrito=True) for chave, uid in falhas_resolver_pendentes().values_list('descricao', 'objeto_id')])`. `lista_resolver_lavrada.py:452,475` | [nao verificado]
| B2 | HE ausente ou com 25 minutos diante do retrato confirmado de 35 minutos. `app/chamados/tests/test_resolver_lavrado.py:331` | Retorno atual → `return chamados + [l for l in linhas if l.tipo == 'he']`. `resolver_lavrado.py:75` |
| B3 — fotografia | Publicação concorrente causa recusa do ato legítimo. `app/chamados/tests/test_e4b_c4_orm.py:712` | Restaurar o import `AvisoResolver` e `guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])`. `foto_e4b.py:223,302` |
| B3 — DML | INSERT do próprio ato em aviso de terceiro deixa de causar rollback. Mesmo teste. | `('core', 'LogAuditoria'))}` → `('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}`. `foto_e4b.py:27` | [nao verificado]
| B4 — dois aceites | Primeira empresa adquirida em ordem inversa. `app/chamados/tests/test_resolver_decide.py:1630` | `if len(empresas) > 1:` → `if False:`. `limbo_folgas.py:102` |
| B4 — editor | Espera concorrente introduz o ciclo de travas e compromete a recusa anterior à escrita. `app/chamados/tests/test_resolver_decide.py:1632` | `.select_for_update(no_key=True, nowait=True)` → `.select_for_update(no_key=True, nowait=False)`. `limbo_folgas.py:107` |

## Apetite conferido

| Arquivo sob `app/chamados/` | Linhas adicionadas |
|---|---:|
| `services/lista_resolver_lavrada.py` | 28 |
| `services/resolver_lavrado.py` | 19 |
| `services/foto_e4b.py` | 2 |
| `services/limbo_folgas.py` | 22 |
| **Produto** | **71/90** |
| `tests/test_resolver_lavrado.py` | 99 |
| `tests/test_e4b_c4_orm.py` | 55 |
| `tests/test_e4b_c4v7_memoria.py` | 15 |
| `tests/test_resolver_decide.py` | 86 |
| **Testes** | **255/255** | [nao verificado]

Contagem por `git diff --numstat`. AST dos oito arquivos e `git diff --check` conferidos.

## Leitores e escritores conferidos

- **B1:** GET passa de zero para um SELECT de ocorrências pendentes, acompanhado dos comandos de savepoint. O predicado utiliza os campos do índice existente de auditoria. A quantidade total de consultas do GET e o plano efetivo **[nao verificado]**. `app/core/models.py:349–376`, `app/chamados/services/resolver_lavrado.py:131–140`, `app/chamados/tests/test_resolver_lavrado.py:169`
- **B2:** GET conserva a leitura do resumo da Central e relê os retratos com pendentes, incluindo suas decisões atuais. `app/chamados/services/resolver.py:64–83`, `app/ponto/services/gestao_he.py:397–433,459–495`
- **B3:** a cerca continua usando o registro de DML da própria conexão. `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`
- **B4:** a aquisição e o registro das travas usam a autoridade existente de entrega, antes de `salvar_tipo`. `app/folha/export.py:601–628`, `app/escala/services/cadastro_tipo.py:388–484`, `app/ponto/portas/celula.py:290–301`

## Adequações à proposta literal

O comparador existente fornece uma sessão como dicionário. Por isso a consulta B1 verifica `session_key` com `getattr`. O B2 também retorna antecipadamente quando a autoridade devolve zero casos, evitando apresentação desnecessária. `app/chamados/tests/test_resolver_lavrado.py:61`, `app/chamados/services/resolver_lavrado.py:67–75,131`

## Pendências da sessão

- **Registro estático:** `CLASSIFICAR` ainda enumera a conversão de datas retirada por B2. A igualdade exigida pelo selo prevê uma queda. O arquivo está fora dos oito autorizados nesta volta. `app/core/tests/test_medida_turno_do_par.py:350,631–633`
- Segurança concorrente quando também falha a auditoria de emergência **[nao verificado]**. `app/chamados/services/lista_resolver_lavrada.py:329–340`
- Certificação dos REDs, morte dos mutantes, suíte, paridade, rollback, matriz M04/M18/M22/M28 e custo efetivo dos GETs e decisões **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:323, testemunha=app/chamados/services/resolver_lavrado.py:123, RED=B1–B4 conforme tabela, quem-mais-le=Central/cerca E4B/cadastro de escala, juizes novos=0, padrao=Single Source of Truth.

## 28/12 00:29 · sessao 43d2912b2a5b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | caso de origem: juiz sim, entrada nao, motor fora da entrada nao | leitores da entrada 27, mudam de numero 14 | produto 420 linhas, teste 380 | proximo: construtor da volta 1 | onde: app/ponto/turnos.py:1474 e app/ponto/motor_calculo_v2.py:3213

## 1. Caso de origem — col922, 20/12/2026

**A reunião correta da jornada permite que a conta atual do motor alcance 525,2 minutos trabalhados e zero de pausa paga.** A entrada ocorre depois do marco. Nenhum erro aritmético residual foi demonstrado para o par reunido. `app/ponto/motor_calculo_v2.py:1957,2016,3192-3232`.

### Da ata até o dinheiro

| Passo | Código | Consequência |
|---|---|---|
| 1 | `app/ponto/turnos.py:1669,1697` | A ata publica os papéis quando satisfaz suas guardas. |
| 2 | `app/ponto/turnos.py:873-895,1299` | O pareador recebe o papel e a indicação de borda externa. |
| 3 | `app/ponto/turnos.py:1474` | A ida à pausa, 06:05:33, está a 54min27s da saída prevista, 07:00. Falha a condição de distância superior a 90 min. |
| 4 | `app/ponto/turnos.py:1480` | O retorno, 07:05:05, também falharia, por estar a 5min05s da borda. |
| 5 | `app/ponto/turnos.py:1498` | Fecha o primeiro par às 06:05:33. |
| 6 | `app/ponto/turnos.py:308` | O retorno posterior às 07:00 deixa de receber o dia da véspera. |
| 7 | `app/ponto/motor_calculo_v2.py:556-563,587` | O motor recebe os papéis da ata e usa o mesmo pareador. |
| 8 | `app/ponto/adaptador_motor.py:80-81` | O período viaja com as pausas julgadas dentro dele. A pausa situada entre dois turnos fica fora. |
| 9 | `app/ponto/motor_calculo_v2.py:3206-3230` | O primeiro período ultrapassa seis horas e pode indenizar integralmente a pausa que ficou fora dele. |

O primeiro par mede 389min15s. É precisamente o trabalhado de 389,3 minutos informado para A. Sem intervalo reconhecido naquele par, o motor pode indenizar 60. `app/ponto/motor_calculo_v2.py:3210-3229`, dado x_6.

O candidato 2 continua sujeito à guarda `not borda_ata` introduzida em x_2, antes do trecho original de `turnos.py:1334`. Essa guarda impede a cura quando a ata chamou a ida à pausa de saída externa. O sinalizador efetivamente recebido nessa passagem está [nao verificado].

A conta B corresponde a 389min15s + 135min57s − 60min = **465min12s**. O desconto adicional está demonstrado pelo dado x_6. Seu ramo exato de execução, inclusive eventual pré-assinalação em `app/ponto/motor_calculo_v2.py:3197,2157-2217`, está [nao verificado].

### A conta de hoje com um único par

Adotando os marcos 23:00–07:00 informados nos anexos, pausa devida de 60 minutos, janela ativa, sem autorização adicional e a pausa real entregue pelo juiz:

| Operação | Resultado | Onde |
|---|---:|---|
| Entrada real e efetiva | 23:36:18 | `motor_calculo_v2.py:1957-1965` |
| Saída factual | 09:21:02 | `motor_calculo_v2.py:2016-2018` |
| Saída da base HE | 07:00:00 | `motor_calculo_v2.py:2016-2018` |
| Duração factual bruta | 584:44 | `motor_calculo_v2.py:3193` |
| Duração bruta da base | 443:42 | `motor_calculo_v2.py:3192` |
| Pausa factual | 59:32 | `motor_calculo_v2.py:3200-3210` |
| Pausa dentro da base | 54:27 | `motor_calculo_v2.py:3202,3211` |
| Trabalhado factual | **525:12** | `motor_calculo_v2.py:3220,3231` |
| Trabalhado da base HE | 389:15 | `motor_calculo_v2.py:3219,3232` |
| Suprimido calculado na base | 5:33 | `motor_calculo_v2.py:3213-3218` |
| Pausa indenizada, tolerância de 10 minutos | **0** | `motor_calculo_v2.py:3222-3229`, `app/docs/LEIS.md:80` |

A L-084 não afastaria a janela pelas duas pontas externas descritas, pois seus desvios são inferiores a três horas. `app/ponto/motor_calculo_v2.py:1808-1829,2321-2337`.

A configuração efetivamente utilizada na produção está [nao verificado].

**Há uma segunda guarda necessária na prova da origem.** Se `_periodos_pelo_marco` considerar válida uma ata encerrada às 06:05, poderá substituir novamente a jornada reunida. O filtro de `:726-744` examina apenas as marcas compreendidas no período que a ata declarou e a linha `:745` acrescenta esse período. Nesse cenário, reapareceria a conta de 389,3 minutos. A execução desse caminho na origem está [nao verificado]. `app/ponto/motor_calculo_v2.py:673-745`.

Por isso, o RED da origem deve passar pelo cálculo mensal real, além de testar o juiz isoladamente. Se a substituição pela ata persistir, a causa entra na lista do motor com essas linhas e a conta demonstrada. `app/ponto/motor_calculo_v2.py:2734-2742`.

## 2. Os cinco dias e os doze zerados

### Entrada antecipada

Os quatro dias de col923 demonstram a assimetria da janela. A cura é o quarto acerto do aval, em `_entrada_efetiva` e `_janela_do_par`. `app/ponto/motor_calculo_v2.py:1931-1969,2036-2044`.

| Dia | A | B | Gabarito | Causa de B |
|---|---:|---:|---:|---|
| col923 16/12 | 605,0 | 369,8 | 604:58 | Recorte de 235:12 até 23:30, mantendo pausa de 63 min. |
| col923 17/12 | 508,6 | 331,2 | 508:36 | 23:30–05:01:09. O período recortado fica abaixo de 360 min. |
| col923 18/12 | 494,8 | 340,1 | 494:49 | 23:30–05:10:05. Mesmo gatilho. |
| col923 19/12 | 523,6 | 337,4 | 523:39 | 23:30–05:07:26. Mesmo gatilho. |

Os números A e B são os fornecidos em x_6. As quatro contas reproduzem o mecanismo de `app/ponto/motor_calculo_v2.py:1969,3192-3221`. A confirmação do marco no DNA efetivo está [nao verificado].

A recuperação da entrada factual faz a duração integral voltar a ultrapassar 360 minutos. A pausa real volta a ser descontada pelo ramo existente, conservando a base financeira. `app/ponto/motor_calculo_v2.py:3206-3232`.

**col382, 20/12 — divergência entre anexos.**

- Gabarito: 573:58 brutos − 51:48 de pausa = **522:10**, indenização zero pela tolerância. `app/docs/LEIS.md:80,82`.
- Um par recortado pelo marco 23:50 produziria 303:58 até 04:53:58. É o mecanismo da entrada que o aval manda curar. `app/ponto/motor_calculo_v2.py:1969,3193,3206`.
- X_6 apresenta A = 304,0 e B = 522,2. X_7, caso 1, e `app/docs/RELATO.md:245` classificam o resultado em sentido contrário.
- Qual execução corresponde ao segundo candidato reancorado está [nao verificado]. O RED deve exigir o gabarito de 522:10 com um único par pertencente ao dia 20.

### Os doze dias zerados

| Pessoa | Dias | Trabalhado A informado |
|---|---|---|
| col499 | 17/09 | 720 |
| col642 | 15, 16 e 17/12 | 538, 533, 588 |
| col709 | 13/11 | 589 |
| col868 | 14, 16, 18, 22, 24, 26 e 28/11 | 741, 693, 703, 711, 567, 722, 708 |

Fonte dos valores: x_7, casos 2–6 e 9–15. O zero nasce pelo caminho abaixo.

1. X_2 acrescenta `_pausa_sem_batida.add(_d)` à guarda de abstinência de `app/ponto/turnos.py:1669`.
2. Publica essas datas em `out.atas_recusadas`, no trecho de `app/ponto/turnos.py:1741`.
3. O `__bool__` acrescentado após `:1559` deixa a recusa atravessar o `or None` de `app/ponto/motor_calculo_v2.py:559`.
4. `app/ponto/adaptador_motor.py:54-57,79-81` exclui o período inteiro.
5. `app/ponto/motor_calculo_v2.py:673,689-692` também descarta a recuperação pela ata.

**Cura dos doze:** retirar essas três adições do segundo candidato. Preservar a recusa verdadeira de propriedade concorrente em `app/ponto/turnos.py:1809-1816`.

O gabarito integral está [nao verificado] para dez desses dias. Para col868 em 16/11, o dado fornece 636:45 e pausa paga zero. Em 24/11, fornece 715:20 factuais e pausa paga zero. Recuperar o período é condição necessária para ambos. `app/docs/LEIS.md:80,82`, `app/ponto/adaptador_motor.py:79-81`.

## 3. Censo dos leitores da entrada efetiva

Contagem por unidade funcional de leitura ou publicação, agrupando as chamadas que produzem a mesma resposta. Inclui o escritor da janela e os consumidores até as rubricas financeiras.

**Exemplo comum aos dois motores:** turno cadastrado 23:00–05:00, batidas 22:30–04:30, previsto 360 min, sem pausa, sem feriado, sem HE autorizada ou declarada, piso inferior a 30. É o RED exigido pelo V2. `app/docs/CORTES.md:916`.

- T = trabalhado, 330 → 360 min.
- N = noturno relógio, 330 → 360 min.
- N legal, quando aplicável a hora reduzida, 377,14 → 411,43 min.
- H = base HE, 330 → 330 min.
- P = desconto de pontualidade, 0 → 0.
- E = pendência de HE, 30 → 30 min.

Essas respostas decorrem de `app/ponto/motor_calculo_v2.py:1931-2044,1400-1402,3188-3238,3647-3696`. Os valores são de leitura estática, execução [nao verificado].

| Nº | Leitor ou publicação | Onde | Hoje → depois |
|---:|---|---|---|
| 1 | Limite puro da entrada | `app/ponto/janela_he.py:107-136` | 23:00, 30 → iguais |
| 2 | `_entrada_efetiva`, limite financeiro | `app/ponto/motor_calculo_v2.py:1956-1969` | 23:00, 30 → iguais |
| 3 | `_janela_do_par` | `app/ponto/motor_calculo_v2.py:2036-2044` | **23:00 → 22:30, fora 30 → 0** |
| 4 | 12x36 | `app/ponto/motor_calculo_v2.py:3188-3238` | **T/N 330 → 360** |
| 5 | Comercial | `app/ponto/motor_calculo_v2.py:3647-3696` | **T/N 330 → 360** |
| 6 | Partido | `app/ponto/motor_calculo_v2.py:3336-3345` | 330 → 330 |
| 7 | Pontualidade por par | `app/ponto/motor_calculo_v2.py:3995-4006,3741,2441,2481` | P 0 → 0 |
| 8 | Carimbo do segmento efetivo | `app/ponto/motor_calculo_v2.py:2222-2230` | **23:00 → 22:30** |
| 9 | Base da HE | `app/ponto/motor_calculo_v2.py:289,2058-2063` | H 330 → 330, carimbo explícito |
| 10 | Split da HE noturna | `app/ponto/motor_calculo_v2.py:1144-1148` | HE 0 → 0 |
| 11 | Teto de pontualidade | `app/ponto/motor_calculo_v2.py:1400-1402` | Insumo 360 → 360 |
| 12 | HE e banco do Comercial | `app/ponto/motor_calculo_v2.py:3766,3899` | H 330 → 330 |
| 13 | Segmentos do calculador | `app/ponto/calculador/alimentacao.py:99,125,177-182` | **T 330 → 360**, H igual |
| 14 | Rubricas diárias | `app/ponto/calculador/alimentacao.py:625-635` e `app/ponto/calculador/regras.py:739-747` | **T/N 330 → 360**, H igual |
| 15 | Releitura do calculador | `app/ponto/calculador/periodo.py:664,778-797` | **T/N 330 → 360**, H/P iguais |
| 16 | Partição da folga | `app/ponto/calculador/regras.py:453` | Regra da folga igual |
| 17 | Recortes publicados | `app/ponto/janela_he.py:214-231` | **30 → 0** |
| 18 | Pontas exteriores | `app/ponto/janela_he.py:293,305-310` | E igual, **riscado 30 → 0** |
| 19 | Pontas vindas do relato | `app/ponto/janela_he.py:363-410` | Aviso por 30 min, 0 → 0 |
| 20 | Dias e resumo do espelho | `app/ponto/services/espelho.py:405-408,444,748-764` | E igual, **recorte 30 → 0** |
| 21 | Horas do espelho | `app/ponto/services/espelho.py:99-103,122-139` | **5,5 h → 6 h**, no recálculo |
| 22 | Calendário | `app/colaboradores/services/calendario.py:787-791,837-853` | **Riscado 30 → 0** |
| 23 | Gestão e decisão de HE | `app/ponto/services/he_pendente_lavrado.py:101-110`, `app/ponto/services/gestao_he.py:145-163`, `app/ponto/portas/he.py:178,297,317` | E 30 → 30 |
| 24 | Trava da folha por HE pendente | `app/folha/porta_export.py:192-203,548` | Mesma pendência e trava |
| 25 | Cadastro x realidade | `app/ponto/motor_calculo_v2.py:1910,1966-1968,3148` | 0 → 0, acima do teto segue o aviso |
| 26 | Tela do espelho e PDF | `app/templates/ponto/espelho.html:204,254`, `app/ponto/services/pdf_espelho.py:615-628,651-668` | **Riscado 30 → 0**, totais recalculados acompanham T/N |
| 27 | Folha e eventos | `app/ponto/services/fechamento.py:1233,1269`, `app/folha/export.py:461` | **T 5,5 h → 6 h**, N legal 6,29 h → 6,86 h |

**Saldo: 27 leitores/publicações, 14 com alteração numérica ou de sinalização.** A tabela identifica esses 14 em negrito. A apuração do que já está lavrado e exportado está [nao verificado].

O ponto delicado é o calculador: atualmente reconstrói a base da HE usando a entrada efetiva e a saída da base. Se só a entrada factual recuar, essa reconstrução incorpora os minutos recuperados à HE. `app/ponto/calculador/alimentacao.py:177-182`, `app/ponto/calculador/periodo.py:778-787`.

## 4. Os quatro acertos do candidato

### A1. Retirar a recusa introduzida no candidato 2

- `papel_por_minuto_da_ata`, `app/ponto/turnos.py:1669`. Hoje uma luz sem batida provoca `continue`. Preservar essa abstinência.
- `_PapeisDaAta`, `app/ponto/turnos.py:1556-1559`. Retirar o `__bool__` acrescentado em x_2.
- `app/ponto/turnos.py:1741`. Retirar a publicação de `_pausa_sem_batida` em `atas_recusadas`.
- Manter a recusa de propriedade real em `:1809-1816`.

### A2. Previsto mais 4 h vira aviso

| Função | Trecho atual | Mudança |
|---|---|---|
| `_teto_da_jornada` | `return (_prev_min * 60 + 4 * 3600, True)` | Número do aviso C9. `turnos.py:73-89` |
| `parear_turnos` | `if ... > _teto_fecho:` | Fechar até 26 h, com aviso quando exceder o previsto+4 h. `turnos.py:1440-1463` |
| `_fechar_aberto_com_saida_seguinte` | Limite de `_teto_s_da_jornada` | Empregar 26 h para o fechamento comprovado. `turnos.py:1071-1082` |
| `_fechar_aberto_na_pausa_sem_volta` | Mesmo limite | Empregar 26 h. `turnos.py:1162-1174` |
| `_cabe_na_jornada_da_vespera` | Limite consultado em `:237` | Ampliar associação somente quando houver prova de continuidade. `turnos.py:223-237,305-309` |

A última ressalva protege a associação da jornada diurna verdadeira de col616, que o teste de `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:77-84` mantém no dia correto.

Os limites menores que também interferem na continuidade são:

- 14 h alimentadas por `cont_max_s`, em `app/ponto/turnos.py:1329,1357,1481`, e na pré-marcação de `:393-465`.
- 90 min da borda, em `app/ponto/turnos.py:1417,1474,1480`.
- Saída absorvível como pausa, em `app/ponto/turnos.py:1482`, cuja função está em `:1234-1239`.
- Limites adicionais do próprio candidato, `min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])`, e o teto consumido pelo seu `segue`, em x_2.

O separador vigente é Base 3 h, Partido 0 h, Plantão 8 h. A pausa efetivamente declarada pela ata tem tratamento próprio, sem teto de pausa. O limite absoluto da jornada é 26 h. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

O histórico, a consulta de turno vivo e `turnos_de_batidas` ainda alimentam defaults. Precisam consumir a classe pertinente, já selecionada pela geometria existente. `app/ponto/turnos.py:1544,1910,1962-1963,2315`, `app/ponto/motor_calculo_v2.py:835,3310,3956,4078-4155`.

O aviso C9 deve ler o carimbo do par fechado que ultrapassou o limite cadastral. Seu leitor atual procura um aberto e uma saída órfã. Corrigir também a descrição da lista. `app/ponto/turnos.py:172-222`, `app/ponto/services/teto_na_lista.py:68-105`, `app/escala/services/cadastro_realidade.py:105-107,431-443`.

### A3. Reconhecer a pausa que a ata marcou como borda

No candidato, substituir o veto absoluto:

```python
not borda_ata and not papeis[_i + 1][1]
```

A decisão deve acontecer antes do consumo de `_iv`, em `app/ponto/turnos.py:1334`, mediante a seguinte conjunção:

- Entrada comprovada, ida, retorno e saída posterior, em ordem estritamente crescente.
- Trabalho verificável antes da ida e depois do retorno.
- Vão interno positivo, dentro do separador da classe, ou pausa expressamente declarada.
- Mesma jornada e propriedade das marcas no vínculo pertinente.
- Extensão total até 26 h.
- Ausência de eco, par degenerado ou reivindicação concorrente verdadeira.
- Verificação das marcas seguintes, admitindo outra pausa antes da saída definitiva.

Essas condições usam as autoridades existentes de `app/ponto/turnos.py:124,393-465,1290-1334,1493-1498,1927-1963`, conforme `app/docs/PROMPTS.md:2852` e `app/docs/LEIS.md:119,121,155,158`.

Aplicar aos casos 86, 203 e 326, inclusive quando a ida foi chamada de saída externa. O fechamento posicional e os carimbos reconhecidos por `_pares_marcados` devem entregar a pausa ao adaptador. `app/ponto/turnos.py:621-684,781-870`.

Os nove vãos de aproximadamente dez horas já têm resposta em x_8: todos excedem os separadores da classe. Quatro reuniões integrais também ultrapassariam 26 h. A existência de uma pausa efetivamente declarada nesses dias está [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

### A4. Entrada simétrica à saída

Em `app/ponto/motor_calculo_v2.py:1969`, a entrada financeira ainda volta como `return marco, fora`.

Preservá-la para HE e pontualidade. Entregar a entrada factual, adicionalmente, aos cálculos de trabalhado e noturno, exclusivamente no 12x36 e Comercial cujo turno previsto cruza a meia-noite. `app/docs/CORTES.md:916`, `app/escala/servico_jornada.py:104`.

A base precisa representar suas duas pontas. Hoje o escritor deixa a base implícita quando `s_he == s`, o que também permitiria que uma antecipação recuperada virasse HE. `app/ponto/motor_calculo_v2.py:2047-2063`.

A recuperação factual e a base financeira devem descontar as respectivas partes da pausa, preservando os critérios existentes de indenização. O teto da pontualidade deve consumir o mesmo insumo anterior à cura. `app/ponto/motor_calculo_v2.py:1392-1402,3192-3232,3651-3692`.

## 5. Lista do motor, fora desta fatia

| Caso | Gabarito fornecido | Sítio do motor a investigar |
|---|---|---|
| col263 24/08 | Pausa gozada 59:48, paga zero | Gozo recortado pela base em `motor_calculo_v2.py:3211-3218,3676-3683`. |
| col911 08/09 | Devido 70, gozado 57:38, paga 12:22 | Mínimo cadastrado e recorte do gozo em `motor_calculo_v2.py:2129-2155,3213-3218`. |
| col788 19/12 | Gozo 47:33, paga aproximadamente 12,4 | Comercial testa seis horas após deduzir a pausa em `motor_calculo_v2.py:3677-3683`. |

O código do Comercial demonstra um defeito de gatilho possível: 400 minutos brutos menos 47:33 resultam em 352:27. A condição `duracao > 360` fica falsa, embora a jornada bruta ultrapasse seis horas. A duração bruta específica de col788 está [nao verificado].

Os valores devidos de col263 e col911 constam em x_3. Os marcos e a passagem efetivamente executada nesses dois dias estão [nao verificado].

Outros destinos:

- Eventual reencerramento da origem pela ata em `app/ponto/motor_calculo_v2.py:743-745`, se demonstrado após a cura do juiz.
- Os 14 lugares financeiros com reconstrução do dia e herança, incluindo `app/ponto/motor_calculo_v2.py:2798-2826`, conforme x_4 e x_5.
- Par contínuo atravessando vínculo, caso 185 de x_8. A lacuna já identificada fica pendente da decisão própria, pela L-085 e L-132. `app/docs/LEIS.md:119,155`.

## 6. BRIEF DO CONSTRUTOR

`PAPEL: construir`

`OBRA: DIA-DA-BATIDA-JUIZ-UNICO`

**APETITE:** volta 1 de 2. Teto de 420 linhas de produto e 380 de teste, contando adições e remoções desde BASE, inclusive o segundo candidato. É um orçamento proposto, tamanho final [nao verificado]. `CLAUDE.md:277-283`, x_1 item (4). [nao verificado]

`BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).`

Preencher os marcadores pela sessão construtora. A cópia de leitura fornecida não possui metadados Git acessíveis. HEAD e limpeza [nao verificado].

**CASO-DE-ORIGEM:** col922 em 20/12, 23:36:18–09:21:02, pausa 06:05:33–07:05:05. Um turno do dia 20, 525:12 trabalhados, zero de pausa paga. `app/docs/LEIS.md:80,82,119`.

**ARQUIVOS**

- `app/ponto/turnos.py`
- `app/ponto/motor_calculo_v2.py`, restrito à recuperação da entrada antes do marco e seus carimbos.
- `app/ponto/janela_he.py`, se a interface da janela exigir ajuste.
- `app/ponto/calculador/alimentacao.py` e `app/ponto/calculador/periodo.py`, para leitura das duas pontas.
- `app/ponto/services/teto_na_lista.py` e `app/escala/services/cadastro_realidade.py`, para o aviso C9.
- Testes abaixo. [nao verificado]

Escopo fundamentado em x_1 item (2), `app/docs/CORTES.md:911,916` e nos consumidores identificados na seção 3.

`leitores:`

Os 27 da seção 3. Os consumidores de C9 em `app/ponto/services/teto_na_lista.py:68-105` e `app/escala/services/cadastro_realidade.py:431-443`. Certificar os 14 leitores que mudam e a igualdade das respostas financeiras preservadas.

`escritores:`

- Papéis da ata: `app/ponto/turnos.py:1562,1741,1814`.
- Geometria, dia e carimbos da pausa: `app/ponto/turnos.py:319,1299,1498`.
- Aviso C9: `app/ponto/turnos.py:172`.
- Limite da entrada: `app/ponto/janela_he.py:107`.
- Segmentos factuais, base da HE e noturno: `app/ponto/motor_calculo_v2.py:2222,2047,1120`.

`decisoes:`

1. Aplicar x_2 e retirar sua publica

[truncado em 20000 de 28854 caracteres]

_7779 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
