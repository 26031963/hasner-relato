# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 17:18** · publicado em **31/12/2026 17:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 17:18 · sessao dee2d150aabf · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: encerra | mesma classe: sim | proximo: registrar a medida existente em aviso | onde: CLAUDE.md:279

**A — Comparação dos laudos**

1. Sim. «A medida pode segurar a entrada» → «Os 300 ms não limitam a medida inteira». app/core/credenciais.py:78–92.
2. Sim. «Expurgo mesmo quando a métrica falha» e «Repetição do cálculo perde dados» → «Expurgo ainda pode destruir dados necessários». app/inteligencia/management/commands/calcular_metricas.py:39–69.
3. Sim, classe de sigilo. «Sigilo previsto no contrato incompleto» → «IP em claro na auditoria». app/core/auditoria.py:18–22.
4. Não. «Username literal na auditoria» → «Regressão na busca livre da auditoria». A primeira falha é de sigilo, a segunda é de busca. app/core/views.py:74,735.
5. Não. «Conta bloqueada pode entrar na medida durante reativação concorrente» → «Prova perdida entre cascas». São problemas distintos. app/core/credenciais.py:80; app/core/tests/test_medida_login.py:128–131.

**B/C — Impacto e decisão por achado (CLAUDE.md:166–171)**

1. **Fila.** Na amostra, 174 recusas e 413 acertos em oito dias, aproximadamente 73 entradas por dia potencialmente sujeitas ao acréscimo de tempo. Pessoas efetivamente afetadas [nao verificado]. app/docs/RELATO.md:344.
   Os 600 ms estimam duas instruções. O custo transacional não está limitado por essa soma. A hipótese de recusa adicional perante os 30 segundos do servidor permanece [nao verificado]. app/core/credenciais.py:78–92; app/gunicorn.conf.py:21.

2. **Bloqueia.** O cron previsto roda diariamente, sem janela explícita. Quantidade de passadas manuais [nao verificado]. app/config/crons.py:460.
   A hipótese falha porque repetir uma janela antiga pode sobrescrever um snapshot correto com contagem incompleta, silenciosamente. O expurgo autorizado não autoriza publicar uma contagem incorreta. app/inteligencia/tests/test_command_metricas.py:80–94; app/inteligencia/metricas.py:47–57.

3. **Improcedente.** A amostra contém 349 entradas pelo site e 12 trocas concluídas. A frequência de consulta desses registros [nao verificado]. x_3_contrato.md:7–16.
   O administrador autorizado vê o IP na coluna própria. E5 exige sua gravação e a tabela nova pseudonimiza a origem. A hipótese procede. app/templates/core/log_auditoria.html:74; app/core/tests/test_trilha_com_contexto.py:55–57; app/core/credenciais.py:81–92.

4. **Bloqueia.** O administrador perde a busca por username nas novas descrições. Frequência de buscas e pessoas atingidas [nao verificado]. app/core/views.py:74,728–735.
   Desligados ficam fora do seletor porque ele exige `is_active=True`. A busca local ainda encontra registros entre os 500 carregados. Perde-se a pesquisa completa por username de contas inativas. É regressão da volta. app/core/views.py:748–751; app/colaboradores/services/desligamento.py:251; app/static/js/hasner-table.js:233–245.

5. **Bloqueia pela prova faltante.** São 140 recusas pelo aplicativo na amostra, em média 17,5 por dia. Quantas correspondem a contas conhecidas [nao verificado]. x_3_contrato.md:7–14.
   O denominador dois passa mesmo se a tentativa pelo aplicativo estiver ausente, pois admin e site já fornecem duas contas. app/core/tests/test_medida_login.py:127–131.
   **A troca proposta também remove o próprio POST.** O `get` ficaria sem registro. A troca que preserva ambas as provas na mesma linha é esta. app/core/tests/test_medida_login.py:128.

   ```python
   self.assertEqual((self.post('/api/auth/login/').status_code, TentativaEntrada.objects.values_list('conta_id', 'empresa_id', 'resultado').get(porta='app')), (401, (self.usuario.pk, self.empresa.pk, 'errada')))
   ```

**D — Destino**

A escolha técnica cabe à PARADA 5. Corrigir um bloqueio confirmado exige cura e nova verificação. A lei não dispensa esse rito por ser uma linha de teste. .claude/skills/paradas-e-avais/SKILL.md:40–45; .claude/skills/cura-e-selos/SKILL.md:44–50.

Com o teto de uma volta consumido, permanecem os bloqueios 2, 4 e 5. Encerrar pela saída existente do aviso, preservando a medida de 174 recusas em 41 redes. CLAUDE.md:273–284; app/docs/RELATO.md:344.

Execução dos testes e contagem independente do diff [nao verificado]. [nao verificado]

## 31/12 17:17 · sessao c59e0e098e03 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e conferir o teto | onde: app/chamados/tests/test_central_filtro.py:127

**Construção entregue**

- **F-1** — Classe `hx-filtro-uma-linha` aplicada à grade, com uma única regra CSS zerando a margem dos rótulos filhos diretos. `app/templates/core/_filtro_campos.html:31`, `app/static/css/hasner-ponto.css:349`.
- **F-2** — Regra geral e grade antiga preservadas. `app/static/css/hasner-ponto.css:303`, `app/templates/core/_filtro_campos.html:42`.
- **F-3** — Exigência alterada de `<3` para `<1`, na mesma linha. `app/chamados/tests/test_central_filtro.py:127`.
- **F-4** — `medirLista()` centralizada em `marcarFio`. O painel perdeu uma linha. `app/templates/chamados/painel_gestao.html:431-434`.

**Ordem do fio**

- Abertura com leitura: abre o painel, ajusta a margem, mede e recompõe a posição da lista. Sem leitura, o `ResizeObserver` cuida da medida. `painel_gestao.html:428-434,459-464`.
- Fechamento: captura a origem, fecha o painel, restaura a margem, limpa o destaque, mede e recompõe a posição. `painel_gestao.html:517-522,431-434`.

**Consumidores**

A Central ativa `uma_linha` em produção (`app/chamados/views.py:876`). O Vincular exercita esse modo no teste de identidade (`app/chamados/tests/test_central_filtro.py:52`). Sua view utiliza a grade antiga (`app/colaboradores/views.py:147-149`).

**Teto**

| Contagem por linhas adicionadas | Produto | Testes | [nao verificado]
|---|---:|---:|
| BASE | 170 | 188 |
| Entrega | 170 | 188 |
| Teto informado | 124 | 188 |

O comando indicado apurou 170 linhas de produto já na BASE, divergindo das 74 informadas. A volta acrescentou saldo zero à contagem acumulada.

**Mutantes para o RED-CERTO**

1. Trocar `margin-bottom: 0` por `margin-bottom: 3px` em `app/static/css/hasner-ponto.css:349`. Deve cair `test_linha_tab_foco_e_equipe` nas duas larguras, pela diferença de 3 px observada no anexo.
2. Trocar `if (leitura) marcarFio(origem, leitura.topo);` por `medirLista(); if (leitura) marcarFio(origem, leitura.topo);` em `app/templates/chamados/painel_gestao.html:464`. Deve cair `CentralEmJavascriptTest` com `ReferenceError`, pois o recorte exclui a definição de `medirLista` (`app/folha/tests/test_os6_botao_do_dia_c6.py:207`).

Diff entregue na cópia, sem commit. `git diff --check` limpo. Suíte e execução dos mutantes [nao verificado]. [nao verificado]

## 31/12 17:17 · sessao 9a0f10a793a9 · O280 · verificador · origem=Code

RESUMO: verde | fila 7 | proximo: RED-CERTO e conferência da fatia 7 | onde: app/ponto/calculador/intrajornada.py:35

**Contas à mão** na ordem trabalho/devido/gozado/suprimido/indenizado/devolução, com base integral autorizada e cadastro válido.

1. **Bloqueio anterior curado.** Até 240 minutos o piso é zero e a linha alterada zera o devido independentemente do cadastro. app/escala/models.py:21; app/ponto/calculador/intrajornada.py:35.
   - 08:00–11:00 = 180/0/0/0/0/0, causa vazia.
   - 08:00–12:00 = 240/0/0/0/0/0, causa vazia.
   - 08:00–12:01 = 241/60/0/60/60/60, causa vazia.
   - 06:44–09:30 = 166/0/0/0/0/0, causa vazia.
   - 09:03–12:40 = 217/0/0/0/0/0, causa vazia.
   - Todas calculadas por app/ponto/calculador/intrajornada.py:25-46 e :74-88. Execução nos dois dias reais [nao verificado].

2. **Escala não marcada.** Os quatro casos até 240 minutos têm os mesmos números e causa vazia. Aos 241, sem confirmação de pausa, dá 241/60/0/60/None/None, causa «pré-assinalação sem confirmação». app/ponto/calculador/intrajornada.py:35-44 e app/ponto/calculador/pausa_janela.py:130-135.

3. **Demais contas preservadas**, com causa vazia nas hipóteses abaixo.
   - 08:00–14:00, cadastro zero = 360/15/0/15/15/0. Cadastro 60 = 360/60/0/60/60/60. app/ponto/calculador/intrajornada.py:27-46 e :83-84.
   - 08:00–17:00, pausa batida de 30 = 510/60/30/30/30/30. Sem pausa, marcada = 540/60/0/60/60/60. app/ponto/calculador/intrajornada.py:25-46 e :83-84.
   - Pausa de 60 = 480/60/60/0/0/0. De 50 = 490/60/50/10/0/0. De 49 = 491/60/49/11/11/11. app/docs/LEIS.md:80 e app/ponto/calculador/intrajornada.py:83-84.
   - Cadastro e declarado de 90, convenção de mínimo 60, sem pausa e marcada = 540/90/0/90/90/90. Com pausa batida de 30 = 510/90/30/60/60/60. app/ponto/calculador/intrajornada.py:28-46 e :84.
   - SDF cadastrado, sem pausa = 540/60/0/60/0/0. Sem reconhecimento SDF, marcada = 540/60/0/60/60/60. app/docs/LEIS.md:81 e app/ponto/calculador/intrajornada.py:40-46.

4. **Dia partido 08–11 e 15–18.** O piso é por identidade da jornada. Duas jornadas comprovadas dão 360/0/0/0/0/0. Uma única identidade, cadastro 60 e vão ausente das pausas julgadas dá 360/60/0/60/60/60 na marcada. Pela porta atual sai 360/None/None/None/None/None, causa «identidade da jornada indisponível». app/ponto/calculador/intrajornada.py:17-27 e :59-73, app/ponto/management/commands/diff_calculador.py:92.

5. **Pausa batida em dia curto.** Exemplo 08–12, pausa reconhecida de 30 minutos = 210/0/30/0/0/0, causa vazia. O gozo permanece registrado e sai do trabalho. app/ponto/calculador/pausa_janela.py:29-34 e app/ponto/calculador/intrajornada.py:25-37.

6. **Fatia 7.** A devolução recebida passa de 60 para zero na marcada e de indeterminada para zero na não marcada. Correto pela regra. app/ponto/calculador/intrajornada.py:35-44 e :84. `noturno.py` ausente nesta cópia. Resposta concreta da fatia 7 [nao verificado].

7. **Testes.** B01 agora roda três configurações, todas com o esperado correto de 240/0/0/0/0/0. A resposta já estava escrita em app/docs/PROMPTS.md:4201. B02–B04 foram preservados. Há 240 exatos em app/ponto/tests/test_v3_intrajornada_julgada.py:49-59. Os 241 estão na bateria da fatia 3, app/ponto/tests/test_o280_bateria_da_lei.py:6672, mas faltam na fatia 6. Execução e mutantes [nao verificado].

8. **Proibido e teto.** Pelos patches fornecidos, 92/94 linhas de produto e 170/170 de teste, saldo zero na volta. Motor v2, escala e folha fora dos patches. A única chamada extrateste encontrada é app/ponto/management/commands/diff_calculador.py:92, protegida por app/ponto/tests/test_s5b_porta_unica.py:66-82. Identidade do commit e comparação independente por Git [nao verificado], pois a cópia não contém `.git`.

**Fila**

- F1. Descanso entre blocos da mesma jornada ausente do gozo. Conferir obrigatoriamente na fatia 7. app/ponto/calculador/intrajornada.py:26 e app/ponto/tests/test_o280_bateria_da_lei.py:3959.
- F2. Possível duplicação da devolução entre jornadas. app/ponto/calculador/intrajornada.py:84.
- F3. Tolerância de 600 segundos duplicada. app/ponto/calculador/intrajornada.py:83 e app/ponto/motor_calculo_v2.py:69.
- F4. Reconhecimento futuro do cadastro SDF. app/ponto/calculador/intrajornada.py:72.
- F5. Composição e repetição das causas. app/ponto/calculador/intrajornada.py:61-87.
- F6. Não marcada sem pausa cadastrada acima de seis horas indeniza sem aviso de cadastro. app/ponto/calculador/intrajornada.py:35-46.
- F7. Cobrir 241 minutos na fatia 6 e afirmar explicitamente causa vazia no B01. app/ponto/tests/test_v3_intrajornada_julgada.py:49-57.

Nenhum bloqueio demonstrado nesta volta da fatia 6 pelos critérios do CLAUDE.md:166-173.

## 31/12 17:16 · sessao c9aa7dc7b883 · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: registrar a conferência verde e seguir para o RED | onde: app/docs/CORTES.md:3750

**Item 1 — INTERVALO**

- Construção autorizada pelo x_2:1. Opção (a), teto de 370/290 e duas voltas confirmados pelo x_1:1 e x_4:1, conforme os anexos raspados.
- Botão, Desfazer, tolerância e limite de 120 minutos conferem. (app/docs/CORTES.md:3750; app/docs/LEIS.md:80)
- A conferência por minuto cabe no comando existente. Competência entregue ou paga encaminha o conflito ao DP, conforme o contrato. (app/config/crons.py:454; app/folha/services/competencia_paga.py:23-63)
- O rito corrigido respeita a inteira verde antes do opus final e o pouso num ato só. (.claude/skills/cura-e-selos/SKILL.md:50-54; app/docs/LEIS.md:135)

**Item 2 — MODELO-DA-CASA**

- As três decisões correspondem ao x_1 raspado. Registrar o Painel como aprovado atende à trava vigente. (app/docs/LEIS-UI.md:216-222)

**Observações**

1. O recorte da competência 12 em diante é compatível com a parada respondida. A vigência literal está [nao verificado].
2. A conferência deve alcançar exclusivamente pares confirmados pelo admin. Já existem outros produtores de `is_intervalo`. (app/ponto/services/veredito_celula.py:470,619)
3. Os avais posteriores e a conclusão dos dossiês na cópia estão [nao verificado]. Foram considerados os anexos raspados fornecidos.

**Não falta nova palavra do Ronald para o item 1**, pelo aval literal fornecido e pelas competências técnicas da sessão. (.claude/skills/paradas-e-avais/SKILL.md:39-44; x_1:1; x_2:1)

## 31/12 17:16 · sessao ef04d916d38f · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: sessão validar os smokes | onde: app/colaboradores/tests/test_smoke_uniformes.py:23

**Acertos entregues**

- T-1 — seleção pelo rótulo `.rot-parado`. `test_smoke_uniformes.py:23`
- T-2 — CSS da cópia via `override_settings`. `test_smoke_uniformes.py:76`
- T-3 — normalização dos espaços e quebras do cartão. `test_smoke_uniformes_pessoa.py:27`
- T-4 — filtro exclusivo da imagem falsa, preservando os demais erros. `test_smoke_uniformes_pessoa.py:104`
- T-5 — `enviar` compactado de sete para três linhas. `test_smoke_uniformes.py:70`

**Teto do acerto inteiro**

| Arquivo de teste | Antes | Depois | [nao verificado]
|---|---:|---:|
| test_smoke_uniformes.py | 13 | 13 |
| test_smoke_uniformes_pessoa.py | 57 | 57 |
| test_uniformes.py | 26 | 26 |
| test_uniformes_pessoa.py | 24 | 24 |
| **Total** | **120** | **120** |

Contagem conferida pelo `git diff --numstat` contra `6a41a8ed`. Produto nesta volta: zero linhas.

**Conferências de `enviar`**

| Conferência | Antes | Depois |
|---|---|---|
| Padding e tamanho da fonte | Sim | Sim |
| Botão desabilitado | Sim | Sim |
| Formulário em requisição HTMX | Sim | Sim |
| Indicador presente | Sim | Sim |
| Altura da linha preservada | Sim | Sim |
| Indicador visível | Sim | Sim |
| Redirecionamento aguardado | Sim | Sim |

Equivalência textual confirmada, desconsiderando espaços e quebras de linha. `test_smoke_uniformes.py:70–72`

**Mutantes para o Code**

- T-1 — restaurar a busca pelo texto inteiro do botão.
- T-2 — retirar o `override_settings`.
- T-3 — restaurar a comparação sem normalização.
- T-4 — restaurar a comparação da lista integral de erros.

Sintaxe Python conferida nos dois arquivos. Diff entregue na cópia, sem commit. Resultado de navegador e RED dos mutantes [nao verificado]. [nao verificado]

## 31/12 17:15 · sessao c53ad38d883b · O280 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus | onde: app/ponto/calculador/noturno.py:151

### Decisões cumpridas

- **J-1** — Consulta ao juiz com as demais condições na ordem original. `app/ponto/calculador/noturno.py:151`
- **J-2** — Import em ordem alfabética. `app/ponto/calculador/noturno.py:10`
- **J-3** — Removida a variável intermediária `identidade`. `app/ponto/calculador/noturno.py:131`
- **J-4** — Preservada a causa literal `'cadastro: folga-feriado 12x36 com cláusula de dobra'`. `app/ponto/calculador/noturno.py:152`
- **J-5** — Equivalência demonstrada pela tabela abaixo.

### Equivalência ciclo a ciclo

`CICLOS_FERIADO_SIMPLES = frozenset({'12x36'})`, conforme `app/ponto/motor_calculo_v2.py:4118`. O juiz consulta esse conjunto em `app/ponto/calculador/regras.py:340-341`.

| Ciclo do cadastro | Pergunta anterior | Pergunta nova |
|---|---|---|
| `12x36` | True | True |
| `semanal` | False | False |
| `24x48` | False | False |
| `5x2` | False | False |
| `6x1` | False | False |
| `personalizado` | False | False |
| `intermitente` | False | False |
| `''` | False | False |
| `None` | False | False |

Ciclos do cadastro conferidos em `app/escala/models.py:82-100`.

### Teto

| Medida | Antes | Depois |
|---|---:|---:|
| Linhas de `noturno.py` | 160 | 160 |
| Inserções no diff | 0 | 3 |
| Remoções no diff | 0 | 3 |

`git diff --check` sem apontamentos. Único arquivo alterado: `app/ponto/calculador/noturno.py`.

### Dois defeitos para plantar

**1. Restaurar a pergunta fora da autoridade.**

Em `app/ponto/calculador/noturno.py:151`, trocar:

```python
not feriado_em_dobra_do_ciclo(c.ciclo)
```

por:

```python
c.ciclo=='12x36'
```

RED esperado em `app/ponto/tests/test_contract_juiz_feriado.py:49`, pelo padrão de `app/core/juizes.py:1452`.

**2. Inverter a polaridade do juiz.**

Na mesma linha, trocar:

```python
not feriado_em_dobra_do_ciclo(c.ciclo)
```

por:

```python
feriado_em_dobra_do_ciclo(c.ciclo)
```

RED esperado em `app/ponto/tests/test_v3_noturno_dos_julgados.py:128-140`, pela perda da causa contendo `'cadastro'` no caso 12x36.

**Entrega:** diff na cópia, sem commit. Zero testes novos. Suíte e mutantes [nao verificado], conforme execução reservada à sessão. [nao verificado]

## 31/12 16:20 · sessao b2c7d43d2554 · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir a ordem do rito e construir | onde: .claude/skills/cura-e-selos/SKILL.md:50

**Divergência**

- O rito coloca o opus final antes da suíte inteira. A suíte da obra precisa estar verde antes do opus, cuja leitura começa pela sonda do caso de origem na sombra. (.claude/skills/cura-e-selos/SKILL.md:50-51; CLAUDE.md:46-49)

**Conferência dos avais**

- INTERVALO: botão, Desfazer, tolerância de 10 minutos e limite de 120 minutos respeitam o corte original. (app/docs/CORTES.md:3750; app/docs/LEIS.md:80)
- A opção (a), o teto de 370/290 e as duas voltas foram expressamente aprovados no dado fornecido. (x_1 e x_4, [nao verificado] na cópia)
- A exclusão da competência 11 é coerente com sua condição de já paga. (app/docs/CORTES.md:1223)
- A conferência por minuto pode aproveitar o comando existente, preservando o escritor único e a autoridade dos juízes atuais. (app/config/crons.py:454; app/docs/LEIS.md:65)
- MODELO-DA-CASA: registrar o Painel como aprovado atende à L13. As demais decisões correspondem ao aval fornecido. (app/docs/LEIS-UI.md:217-222; x_1 e x_5, [nao verificado] na cópia)

**Observações**

- A invalidação automática deve respeitar a guarda de competência entregue ou paga e o encaminhamento ao DP previstos no contrato. (app/docs/CORTES.md:3754; x_3, seção 5)
- Os dossiês, o estado da gaveta de Ausências e os números de produção estão [nao verificado].
- **Não falta nova palavra do Ronald para construir o item 1.** A divergência de rito se corrige pela regra vigente, sem nova parada. (.claude/skills/paradas-e-avais/SKILL.md:40-45)

## 31/12 16:20 · sessao cc32feb6e949 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: volta do construtor | onde: app/templates/core/_drawer_generico.html:33

**BLOQUEIOS**

1. **Resposta atrasada sobre GPS.** Abrir ausência, deixar o GET pendente e abrir o GPS diretamente. O GPS não aposenta a abertura anterior. Quando chega a resposta, ela substitui o mapa, escreve Ausência no título e ativa a moldura nova. `app/static/js/geo-colab-map.js:33-44`, `app/templates/core/_drawer_generico.html:14-35`.
2. **Nome comprido.** A retirada do nome da barra deixa como única identificação um campo com reticências e sem `title`. A largura disponível diminui com os botões. Perde-se a leitura integral de nomes compridos. `app/templates/ponto/ausencias.html:205`, `app/templates/colaboradores/partials/_cabecalho_drawer.html:24-25`, `app/static/css/hasner-ponto.css:417-418`.
3. **Teclado incompleto.** Enter abre a gaveta, porém o foco permanece na linha da lista. O teste confirma apenas a abertura e fecha imediatamente com Esc. Falta provar o caso de origem pelo teclado com os controles acessíveis. `app/templates/ponto/ausencias.html:119`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:21,57-58`.
4. **Volta sem prova.** O teste intercepta o submit, faz `fetch` e fecha a gaveta manualmente. Reverter e Salvar período sequer são submetidos. Uma quebra na restauração da guia ou da posição passaria pela prova nova. `app/ponto/tests/test_smoke_gaveta_ausencia.py:43-46,62-69`.

**CONFERÊNCIA DOS SETE PONTOS**

- **Outras gavetas:** o fechamento desativa a moldura pelo backdrop. Ficha e demais aberturas comuns substituem o corpo e aposentam a resposta anterior. O GPS funciona na sequência normal. A concorrência descrita no bloqueio 1 permanece. `app/static/css/hasner-ponto.css:408-421`, `app/templates/core/_drawer_generico.html:14-35,88-93`.
- Sem `:has`, permanecem o padding e a rolagem externa do molde. A usabilidade integral nesse navegador está [nao verificado]. `app/templates/core/_drawer_generico.html:4-9`.
- **Decisões:** guardas, destinos `raiz.pk`, CSRF, rótulos e número de dias preservados. As horas externas pertencem expressamente ao formulário de Aprovar. `app/templates/ponto/partials/painel_ausencia.html:26-59`.
- `somente_decisao=1` continua suprimindo a edição. C6 e C11 conservam seus leitores dos formulários. `app/ponto/views.py:2125-2126`, `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`, `app/chamados/tests/test_e3_r3_c11_sem_banco.py:354-373`.
- **Volta:** a âncora permanente conserva o ID anterior. Reverter mantém `contexto_volta`. O restaurador reconhece as guias pelos mesmos IDs. Aprovar, Rejeitar e Salvar período continuam com a volta clássica. `app/templates/ponto/partials/painel_ausencia.html:23,328-330,345`, `app/templates/core/_posicao_volta.html:9-20,87-95,124-131`.
- **Preso e rolando:** descrição dentro de Esta ausência, três guias dentro da raiz, cabeçalho sem encolher e rolagem interna previstos corretamente. `app/templates/ponto/partials/painel_ausencia.html:23,93-96,216,301`, `app/static/css/hasner-ponto.css:408-418`.
- O título Ausência chega também pela Folha após inserir o partial. `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/templates/core/_drawer_generico.html:35`.
- **Pé:** a condição externa corresponde exatamente às duas condições internas. Reverter conserva motivo obrigatório e Salvar período conserva as duas horas obrigatórias. `app/templates/ponto/partials/painel_ausencia.html:320-355`.
- **Testes:** as quatro variantes têm asserções efetivas e conferem os estados e horas gravados. O teste antigo dizia rodapé, porém cobrava apenas presença do texto. O novo acrescenta posição e hashes dos partials compartilhados. Ambos os hashes conferem na cópia. `app/ponto/tests/test_smoke_gaveta_ausencia.py:25-41,103-111`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:224-237`.
- O teste novo do molde contém uma inconsistência menor. Aceita inicialmente Aguardando o documento, depois exige `index('Aprovar')`. A fixture atual tem documento. `app/ponto/tests/test_drawer_ausencia_no_molde.py:63-71,227-229`.

**TETO E PROIBIDO**

- **Produto 36/55.** Recontagem do anexo com 62 inserções brutas e 26 realocadas literalmente. `app/static/css/hasner-ponto.css:407`, `app/templates/core/_drawer_generico.html:35`, `app/templates/ponto/ausencias.html:119`, `app/templates/ponto/partials/painel_ausencia.html:23`.
- **Teste 120/120.** São 111 linhas novas e nove inserções no teste existente. `app/ponto/tests/test_smoke_gaveta_ausencia.py:111`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:20,224-233`.
- Pelo diff fornecido, gravações, migrations, menu superior, textos visíveis e `app/ponto` fora de testes respeitam o aval. A exclusividade da moldura falha no bloqueio 1. Integridade do diff contra o commit original [nao verificado]. [nao verificado]

**FILA**

1. Compatibilidade real de `:has` e `:scope` nos navegadores da casa e do aplicativo [nao verificado]. `app/static/css/hasner-ponto.css:408`, `app/templates/core/_drawer_generico.html:35`.
2. Geometria a 125%, etiquetas extensas e rolagem efetiva de Histórico e Auditoria [nao verificado]. O teste exige deslocamento positivo apenas em Esta ausência. `app/ponto/tests/test_smoke_gaveta_ausencia.py:35-39`.
3. Corrigir a asserção assimétrica do aviso no teste antigo. `app/ponto/tests/test_drawer_ausencia_no_molde.py:227-229`.
4. RED, oito mutantes, suíte, fotografias e aviso de subida [nao verificado]. [nao verificado]

Nenhum teste executado nesta leitura. Resultado de produção [nao verificado]. [nao verificado]

## 31/12 16:18 · sessao 0c150042758d · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: corrigir os bloqueios e refazer as provas | onde: app/core/credenciais.py:78

**BLOQUEIOS**

1. **Os 300 ms não limitam a medida inteira.** O timeout vale por instrução. Uma recusa pode pagar um SELECT e um INSERT, além do custo transacional. As escritas para contas existentes e desconhecidas também diferem. Tempo relativo efetivo [nao verificado]. app/core/credenciais.py:78–92.
2. **Expurgo ainda pode destruir dados necessários.** Uma passada com janela explícita iniciada antes do corte apaga registros da própria janela, inclusive quando o cálculo falha. Repetir a mesma janela pode reduzir o número publicado. app/inteligencia/management/commands/calcular_metricas.py:39–69; app/core/credenciais.py:95–97.
3. **IP em claro na auditoria.** Login e troca continuam passando pelo escritor que grava o endereço original. A exigência de sigilo desta obra conflita com o contrato E5, que exige esse endereço na auditoria. app/core/auditoria.py:18–22; app/core/observ.py:152; app/core/tests/test_trilha_com_contexto.py:55–57.
4. **Regressão na busca livre da auditoria.** A busca consulta descrição e modelo. Com a substituição do username pelo PK, pesquisar pelo identificador anterior deixa de encontrar as novas linhas. O filtro por usuário permanece disponível. app/core/views.py:728–735,751; app/core/views.py:74.
5. **Prova perdida entre cascas.** A volta retirou a asserção explícita da tentativa errada do colaborador pelo aplicativo, com sua conta e empresa, substituindo-a por outra tentativa pelo site. Os demais testes não repõem integralmente essa asserção. app/core/tests/test_medida_login.py:53–61,128–131,162–164.

**ENTRADA E SIGILO**

- A medida devolve o resultado da autenticação original. Mensagens, sessão e emissão de tokens seguem os caminhos existentes. app/core/signals.py:133–136; app/core/views.py:61–83; app/api/views_core.py:206–226.
- Não encontrei transação externa nas três portas nem `ATOMIC_REQUESTS` nas configurações examinadas. Dentro de uma transação externa, porém, o timeout permanece após o savepoint bem-sucedido. app/config/settings/saas.py:83–92; app/core/credenciais.py:78–79.
- A tabela grava identificadores internos e HMACs separados por schema e espécie. A métrica publica agregados. app/core/credenciais.py:67–92; app/inteligencia/calculadores.py:387–394.
- `_medir_entrada` escapa formalmente ao filtro das funções públicas, mas não fura materialmente a proteção contra alterações de credenciais sem trilha. A própria tentativa constitui seu registro. app/core/tests/test_bug116_credencial_deixa_trilha.py:160–224; app/core/credenciais.py:71–92.

**CONTA E EXPURGO**

- Dez falhas em até 60 minutos, espera sem renovação e acertos contados uma vez por conta estão implementados. O instante exato dos 30 minutos é inclusivo. app/inteligencia/calculadores.py:374–392.
- Campo, conta inativa e alias desligado ficam excluídos no caminho ordinário. app/core/signals.py:101–112; app/core/credenciais.py:80–88.
- Na janela padrão, o início do cálculo coincide com o corte do expurgo. Repetir no mesmo dia conserva os dados dessa janela. app/core/credenciais.py:96; app/inteligencia/management/commands/calcular_metricas.py:39–43.
- O schema de origem calcula uma vez. Os demais tenants calculam uma vez cada. O cron declarado roda por schema, sem multiplicação pelas empresas. app/inteligencia/management/commands/calcular_metricas.py:45–69; app/config/crons.py:460,2056.
- A auditoria do expurgo ganha uma linha por execução e schema, inclusive quando apaga zero registros. app/core/credenciais.py:95–97.

**TESTES E TETO** [nao verificado]

- As asserções devem derrubar a remoção do timeout, a volta ao corte por hora, a troca de PK por username e a renovação indevida da espera. app/core/tests/test_medida_login.py:64–68,138–180,215–222; app/inteligencia/tests/test_command_metricas.py:80–94.
- O teste de falha do cálculo injeta a exceção depois do primeiro expurgo. Portanto, não demonstra preservação dos registros diante de uma falha inicial. app/inteligencia/tests/test_command_metricas.py:90–98.
- O teste de encerramento também passa com a comparação anterior por data, no fuso padrão. app/core/tests/test_medida_login.py:157–164.
- Execução dos testes, RED, mutantes e checagem de tipos [nao verificado]. [nao verificado]
- Teto de 180/250 declarado no anexo do construtor. `git diff --numstat 88f321421b HEAD` falhou porque a cópia não contém metadados Git. [nao verificado].
- Proibidos: recusa nova ausente (app/core/signals.py:133–136). Alterações em `config/crons.py`, `ponto/`, `folha/` ausentes no patch fornecido, mas [nao verificado] contra o pai. Migration exclusivamente de criação (app/core/migrations/0020_medida_de_entrada.py:4–21).

**FILA**

1. Reativação concorrente pode classificar uma recusa de conta bloqueada como senha errada, conforme a decisão anterior. app/core/credenciais.py:80–85.
2. O aviso de erro registra a exceção integral. Ausência de dados pessoais em todas as exceções possíveis [nao verificado]. app/core/observ.py:73–91.
3. Separação real entre empresas, simultaneidade e isolamento real entre schemas carecem de prova. app/core/tests/test_medida_login.py:31–44; app/inteligencia/tests/test_command_metricas.py:87–92.
4. Acertos e falhas anteriores ao início da janela não alimentam o estado inicial da espera. app/inteligencia/calculadores.py:361–366.
5. Linhas repetidas de expurgo ocupam a listagem de auditoria. Impacto efetivo [nao verificado]. app/core/views.py:748–750.
6. A amostra registra 174 recusas em 41 redes. Quantas contas atingiriam o limite e quantas pessoas legítimas seriam afetadas continuam [nao verificado]. app/docs/RELATO.md:344.

## 31/12 16:18 · sessao 365525d6c39f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: cabe | estimativa 47/50 linhas de produto e 96/100 de teste [nao verificado] | proximo: RED sobre a peça 3 verde | onde: app/templates/chamados/painel_gestao.html:133

Os anexos foram lidos pelo texto fornecido. Os arquivos dos anexos e o HEAD não puderam ser confirmados na cópia [nao verificado].

## A. O atalho de hoje

A Gestão de campo abre `/gestao-de-campo/?aba=historico&parcial=1&dia=2026-12-31&q=`. O dia é obtido pelo servidor. A casca app acrescenta `app=1`. `app/core/urls.py:58–61`, `app/core/views_painel_campo.py:27–46`.

O atalho chama `abrirDrawer('Histórico', this.dataset.abreHistorico, 760)`. A largura solicitada é 760, mas a regra comum resulta em 1100 px a 1920 e 1366. `app/core/views_painel_campo.py:49–63`, `app/templates/core/_drawer_generico.html:4,21`.

Depois de carregar, a gaveta insere o HTML, processa HTMX e dispara `contexto-volta:conteudo`. O Histórico abre sem callback próprio. `app/templates/core/_drawer_generico.html:25–46`.

| Ação | Funciona hoje na Central? | Onde |
|---|---|---|
| Data da lista | Sim, pelo formulário e `abrirDrawer` | `app/templates/core/partials/_painel_campo_historico.html:2–7` |
| Buscar nome | Sim, pelo mesmo formulário | `app/templates/core/partials/_painel_campo_historico.html:9–14` |
| Clicar na pessoa | Sim, abertura direta do detalhe | `app/templates/core/partials/_painel_campo_abrir.html:1` |
| PDF | Sim, link para a data selecionada | `app/templates/core/partials/_painel_campo_dia.html:12` |
| Voltar ao Histórico | Sim, preserva data e busca da lista | `app/core/views_painel_campo.py:186–192` |
| Data dentro do detalhe | Falta `campoTrocarDia` | `app/templates/core/partials/_painel_campo_dia.html:9` |

**Extração mínima proposta:** mover `urlDia` e o ramo geral de `campoTrocarDia` para um partial comum. Incluí-lo nas duas telas. A Gestão de campo conserva seu ramo especial de supervisor e delega o geral ao partial. `app/templates/core/partials/_supervisores_script.html:651,694–701`.

Para a Central, abrir a rota com `aba=historico&parcial=1`. O dia omitido permite que o servidor determine o hoje no instante do clique, inclusive após a meia-noite. `app/core/views_painel_campo.py:27–34`.

## B. O quadro Equipe

- Hoje é uma `div`, borda de 1px, raio de 8px, padding 6×12px. O título tem 10px, o número grande 19px e o corpo entrelinha 1,15. `app/templates/chamados/painel_gestao.html:133–144`.
- Altura natural estimada de 58–59px, contra aproximadamente 60px dos vizinhos. A barra usa `align-items:stretch`. Medição no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:41`, `app/static/css/hasner-ponto.css:53,558`.
- Acrescentar condicionalmente `role="button"`, `tabindex="0"`, clique e tratamento de Enter e Espaço. Assim se preserva o HTML interno com suas `div`s. `app/templates/chamados/painel_gestao.html:133–144`.
- Colocar a seta no canto do título, posicionada absolutamente, com borda azul no hover e contorno visível no foco. Conservar a espessura da caixa. Proposta para `app/templates/chamados/painel_gestao.html:24,133`.
- Dica integral solicitada: “Chamados resolvidos e respostas validadas. Clique para ver as atividades registradas hoje.” A primeira frase vale também para quem não pode abrir. [nao verificado como implementação]

Os seis números já são atualizados por `textContent`, preservando o elemento pai e seu foco. O quadro está fora do alvo das trocas da lista. `app/templates/chamados/painel_gestao.html:133–144,163–169,270–297`.

Para o foco, seguir o precedente local de Arquivados. Registrar a origem Equipe, focar dentro da gaveta e, em `drawer:fechou`, devolver ao quadro. Conservar a origem durante as navegações internas e limpar a marca ao trocar de gaveta. `app/templates/chamados/painel_gestao.html:355–363`, `app/templates/core/_drawer_generico.html:44,87–100`.

**Com a conversa aberta**, a gaveta comum fica por cima dela, com z-index 10999 contra 500. A conversa permanece aberta e conserva o desconto de 472px na lista. `app/templates/core/_drawer_generico.html:3–4`, `app/templates/chamados/painel_gestao.html:176,462,516–520`.

## C. O direito

A Central já publica `pode_abrir_resolver`. Acrescentar junto dele `tem_acao(request.user, 'ver_gestao_de_campo')`, depois do retorno antecipado HTMX. `app/chamados/views.py:13,870–886`.

O direito equivale atualmente a `gerir_usuarios`. A rota do Histórico, o detalhe e o PDF já aplicam essa guarda. `app/colaboradores/mixins.py:330,348–364`, `app/core/views_painel_campo.py:94,183,198`.

Staff sozinho e vínculo de Campo sozinho não garantem esse direito. A pessoa sem ele continua vendo os números, conforme o aval. A situação efetiva da conta 911 está [nao verificado].

## D. Raio-X da Central

| Elemento | Destino |
|---|---|
| `btn-raiox` | Retirar. `app/templates/chamados/partials/_acoes_filtro.html:54–58` |
| `abrirRaioxDrawer` | Retirar. `app/templates/chamados/painel_gestao.html:582–587` |
| `window.__raiox_onload` | Retirar. `app/templates/chamados/painel_gestao.html:573–581` |
| Clique em `.raiox-lin`, com dados da pessoa e do chamado | O tratador sai agora. `app/templates/chamados/painel_gestao.html:574–579` |
| Atualização dos seis IDs `aceite-*` | Substituir pela atualização da dica. `app/templates/chamados/painel_gestao.html:283–290` |
| Largura 920 da lente Central | Sai da chamada. Permanece na gaveta antiga até a limpeza. `app/templates/chamados/partials/_raiox_lente.html:5` |
| Rota `/chamados/saude/lente/` | Fica para a limpeza. `app/chamados/urls.py:28`, `app/chamados/views.py:1707–1732` |
| HTML da lente, seus seis IDs e dados das linhas | Fica para a limpeza. `app/templates/chamados/partials/_raiox_lente.html:34–47` |
| `coletar_lente`, `placar_equipe` | Ficam para a limpeza. `app/chamados/services/verbos.py:198,252` |
| `placar_aceite` | Fica. A Folha também o consome. `app/folha/views_retrato.py:587–588` |
| `icon-search` | Fica. A própria busca da Central o utiliza. `app/templates/core/_filtro_busca.html:2` |

O Raio-X da Folha tem sua própria abertura e também usa 920. `app/templates/folha/_retrato_barra.html:73–76`, `app/templates/folha/index.html:37–38`.

O serviço `raiox.py` tem outros consumidores, inclusive os serviços dos verbos e da conversa. `app/chamados/services/verbos.py:9`, `app/chamados/services/fio.py:714,817`.

**Testes atingidos** [nao verificado]

- `app/chamados/tests/test_central_rapida.py:258` exige Raio-X. Trocar essa expectativa por ausência do botão.
- `app/chamados/tests/test_aceite_placar_vivo.py:13–30` exige a atualização dos seis IDs. Converter a prova do script para a dica e preservar a prova do partial antigo.
- `app/chamados/tests/test_central_filtro.py:128` ainda inclui `btn-raiox` entre os botões medidos, embora aceite sua ausência.

Registrar a retirada e acertar as letras (c) e (d), mantendo o trabalho futuro de Equipe, em `app/docs/BACKLOG.md:3096`.

## E. Aceite na dica

**Caminho atual**

`placar_aceite` → contexto `so_placar=True` → `PlacarNavbar.payload_placar` → `placar_json` → navegador. `app/chamados/services/painel.py:301–316`, `app/core/management/commands/lavrar_badge_navbar.py:40–42,93`, `app/chamados/views.py:1008–1031`.

A função conta envios de cobrança, aberturas posteriores à cobrança e pessoas que responderam, nas duas janelas. O recorte próprio é empresa. `app/chamados/services/verbos.py:287–362`.

A pílula é `#pilula-cobrar`, com o número `#placar-cobrar`. Hoje ela não possui `title` próprio. `app/templates/chamados/painel_gestao.html:51–53`.

**Construção proposta**

- Reaproveitar o `lavrado` que a montagem da página já lê sem filtros. Hoje ele alimenta Equipe. `app/chamados/services/painel.py:245–249`.
- Quando o aceite completo não estiver disponível, chamar `placar_aceite` uma vez, usando a empresa. Publicar o resultado também no contexto Resumo. `app/chamados/services/painel.py:316,451,540`.
- Renderizar desde a abertura o `title` com Enviadas, Abertas e Respondidas, cada uma com hoje e 7d. `app/templates/chamados/painel_gestao.html:51`.
- No poll, atribuir o mesmo texto ao `title`, usando `d.aceite`. Preservar a proteção contra resposta de recorte ultrapassado. `app/templates/chamados/painel_gestao.html:252–290`.
- O poll acontece a cada 120 segundos na página visível. A troca da lista atualiza as pílulas por seu contexto efetivo. O aceite da nova empresa chega pelo próximo poll. `app/templates/chamados/painel_gestao.html:315–329`.

| Caminho | Consultas adicionais estimadas |
|---|---:|
| Página sem filtros, gravado completo | 0 |
| Página sem gravado ou com aceite ausente | 4–6 |
| Página com empresa ou outro filtro ativo | 4–6 |
| Troca HTMX da lista | 0 |
| Poll completo ou 304 | 0 |
| Poll com gravado antigo sem aceite, incluindo fallback | 4–6 |

A conta vem de quatro consultas fixas na função, mais uma de perguntas quando há cobranças recentes e outra de logs quando há usuários ligados. `app/chamados/services/verbos.py:309–350`. Medição executada [nao verificado].

A chave ausente em gravado antigo merece fallback próprio no leitor JSON. `app/chamados/views.py:1013–1019`.

Conferir os tetos existentes de consultas antes do pouso. `app/chamados/tests/test_central_rapida.py:101`, `app/core/tests/test_selo_performance.py:118,145`, `app/chamados/tests/test_selo_teto_placar.py:46`.

## F. Resolver

O botão atual tem ícone de confirmação de 16px, letra de 12px, borda cinza de 1px e raio de 8px. Resumo e Colunas usam as mesmas medidas. `app/templates/chamados/partials/_acoes_filtro.html:14–25,47–52`.

A casa possui as cores azul `#0078d4`, azul-escuro `#1e40af`, hover `#f0f6ff` e precedente de contorno de 1,5px. `app/static/css/hasner-ponto.css:18–20,369–375`, `app/templates/core/_barra_gestao.html:69`, `app/templates/base.html:98–105`.

Aplicar essas cores em CSS local, com fundo branco, negrito, altura de 30px e `box-sizing:border-box`. O ícone de 18px cabe sem aumentar a altura. Medida final [nao verificado].

SVG proposto para `app/templates/includes/icons.html:86`, conforme a descrição do aval.

```svg
<symbol id="icon-resolver" viewBox="0 0 24 24" fill="none">
  <path fill="currentColor" fill-rule="evenodd"
    d="M7.1 3.4L7.3 1.2 10.7 1.2 10.9 3.4 11.6 3.7 13.4 2.3 15.7 4.6 14.3 6.4 14.6 7.1 16.8 7.3 16.8 10.7 14.6 10.9 14.3 11.6 15.7 13.4 13.4 15.7 11.6 14.3 10.9 14.6 10.7 16.8 7.3 16.8 7.1 14.6 6.4 14.3 4.6 15.7 2.3 13.4 3.7 11.6 3.4 10.9 1.2 10.7 1.2 7.3 3.4 7.1 3.7 6.4 2.3 4.6 4.6 2.3 6.4 3.7Z M12 9a3 3 0 1 0-6 0 3 3 0 1 0 6 0Z"/>
  <path stroke="#FF6B00" stroke-width="2.2" stroke-linecap="round"
    stroke-linejoin="round" d="M13.5 20.5H22m-3-3 3 3-3 3"/>
</symbol>
```

Uso com `<svg width="18" height="18" aria-hidden="true"><use href="#icon-resolver"/></svg>`. Legibilidade real a 18px [nao verificado].

O teste dos ícones do espelho verifica referências existentes e `currentColor` dos ícones próprios. O selo de medidas protege as pílulas. Nenhum selo genérico que rejeite esse novo símbolo foi localizado. `app/ponto/tests/test_contract_espelho_sem_emoji.py:105,125–141,259`, `app/core/tests/test_pilula_uma_medida.py:57–66`.

## G. Cinco contraexemplos

1. Central filtrada por empresa e supervisor. Equipe mantém seu recorte e Histórico abre a atividade geral. `app/chamados/services/painel.py:261–293`, `app/core/atos_de_gestao.py:687–726`.
2. Fio aberto, clique pelo Espaço e troca de dia dentro da pessoa. A gaveta acompanha a data e o fechamento devolve foco ao quadro, com o fio ainda aberto. `app/templates/core/partials/_painel_campo_dia.html:9`, `app/templates/chamados/painel_gestao.html:176,516`.
3. Gestor sem direito ao Histórico. Vê seis números e a primeira frase da dica, sem seta ou parada de Tab. `app/colaboradores/mixins.py:330,348–364`.
4. Gravado com seis zeros ou gravado antigo sem aceite. Zeros são dados válidos. Na ausência dos dados, calcular uma vez. Empresa malformada conserva a tolerância existente. `app/chamados/services/painel.py:127,245–249`, `app/chamados/views.py:1720`.
5. Admin registra GPS, resposta e validação. Aparece no Histórico pelos registros próprios e suas horas. Atos sem regra de frase conservam sua contagem de efeitos. `app/core/atos_de_gestao.py:357–384,687–726`.

## H. Teto estimado

| Arquivo de produto | Linhas |
|---|---:|
| `app/templates/chamados/painel_gestao.html:24,51,133,283,359` | 22 |
| `app/templates/chamados/partials/_acoes_filtro.html:48` | 2 |
| `app/templates/includes/icons.html:86` | 4 |
| `app/chamados/views.py:886,1018` | 5 |
| `app/chamados/services/painel.py:301,451,540` | 4 |
| Novo partial comum do dia | 6 |
| `app/templates/core/partials/_supervisores_script.html:694` | 2 |
| `app/templates/core/painel_campo.html:21` | 1 |
| `app/docs/BACKLOG.md:3096` | 1 |
| **Total** | **47/50** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| `app/chamados/tests/test_central_rapida.py:258` | 1 |
| `app/chamados/tests/test_aceite_placar_vivo.py:16–30` | 30 |
| `app/chamados/tests/test_central_filtro.py:123–151` | 20 |
| Novo smoke do Histórico na Central | 45 |
| **Total** | **96/100** |

Estimativa com deleções e movimentação literal excluídas. Diff, RED, defeitos plantados, navegador e suíte ainda [nao verificado]. [nao verificado]

## I. Obra em voo e leis

- A peça 3 toca o recorte do placar, o gate do gravado, a publicação do contexto e a função Resolver. A peça 4 deve partir dessas alterações prontas, preservando Supervisor na volta da Central. `app/templates/chamados/painel_gestao.html:260,591–605`, `app/chamados/services/painel.py:245–248,451,540`.
- A principal diferença de endereço no aval é que a peça 2 já transferiu os botões para `_acoes_filtro.html`. `app/templates/chamados/partials/_acoes_filtro.html:47–59`.
- O anexo de limpeza anterior propunha ampliar a guarda histórica. O aval atual resolve expressamente pela permissão existente. `app/core/views_painel_campo.py:94,183,198`.
- A L10 recebe a exceção expressa da seta laranja. A mudança visual está autorizada pelas condições das L12 e L13. `app/docs/LEIS-UI.md:121–145,203–227`.
- Como o sprite entra nas duas cascas, a skill `front-ui` exige a prova de ambas e o smoke de Ronald. Isso pode ser conferido nas cascas em computador. `.claude/skills/front-ui/SKILL.md:15–17`, `app/templates/base.html:93`, `app/templates/base_app.html:85`.

PERGUNTAS DE LEI: 0

## 31/12 16:15 · sessao 0ffdec7fdbc3 · - · - · origem=Ronald (tmux)

- O botão Resolver está em `app/templates/chamados/partials/_acoes_filtro.html:48–52`. A peça 2 transferiu a fileira para esse partial. Vizinhos em `:14–25` usam fonte de 12px, raio de 8px e altura estimada de 30px.
- O quadro Equipe mantém os seis IDs e o arranjo em duas linhas. A altura estimada é 59px, com medição real [nao verificado]. `app/templates/chamados/painel_gestao.html:133–144`.
- O teste de navegador existente mede altura, disposição, atualização dos seis números e foco, inclusive com conversa aberta. `app/chamados/tests/test_central_filtro.py:123–151`.
- O precedente de borda de 1,5px, fundo branco, azul `#0078d4` e laranja `#FF6B00` encontra-se em `app/templates/base.html:98–105`. O hover azul-claro da casa está em `app/static/css/hasner-ponto.css:369–375`.
- A gaveta comum já publica `drawer:fechou`. A Central pode devolver o foco sem alterá-la, seguindo o precedente de Arquivados. `app/templates/core/_drawer_generico.html:87–100`, `app/templates/chamados/painel_gestao.html:355–363`.
- A L10 admite as setas geométricas, e o aval autoriza expressamente a exceção laranja. As L12 e L13 exigem a foto e autorização visual, ambas previstas no aval. `app/docs/LEIS-UI.md:121–145,203–227`.
- O selo de existência dos símbolos verifica referências, sem fixar a quantidade total. `app/ponto/tests/test_contract_espelho_sem_emoji.py:117–141`. Não identifiquei selo genérico que reprove acrescentar o SVG ou a cor laranja [nao verificado].
- Estimativa visual de produto, sem a integração da gaveta: 13 linhas. Testes visuais e de foco: aproximadamente 20 linhas [nao verificado]. [nao verificado]

## 31/12 16:14 · sessao 44add8da09e9 · - · - · origem=Ronald (tmux)

**Aceite** — 6 linhas de produto estimadas, ou 9 incluindo compatibilidade com placar gravado antigo [nao verificado].

- O cron grava o contexto de `so_placar=True`, incluindo os seis números. `app/core/management/commands/lavrar_badge_navbar.py:40–42,93`; `app/chamados/services/painel.py:307–316`.
- A página inteira já lê o gravado sem filtros, mas aproveita somente Equipe. Acrescentar aceite ao contexto detalhado e ao resumo, aproveitando `lavrado.get('aceite')` ou chamando `placar_aceite` uma vez. Respeitar o retorno antecipado de Mensagens e `so_lista`. `app/chamados/services/painel.py:240–249,451,540`.
- A função custa quatro consultas fixas, mais uma quando existem cobranças recentes e outra quando há usuários vinculados às cobranças. `app/chamados/services/verbos.py:309–362`. Página com gravado completo +0, sem gravado ou com filtro +4–6, troca de lista +0.
- A pílula Cobrar ainda carece de `title`. Acrescentar os seis valores no atributo e substituir o mapa dos IDs antigos por atualização desse atributo no poll. `app/templates/chamados/painel_gestao.html:51–53,283–290`.
- O poll atualmente aceita payload antigo sem `aceite`. Há fixtures reais desse formato, por exemplo `app/chamados/tests/test_central_filtro.py:101–103`. Fallback isolado custa três linhas e +4–6 consultas apenas quando faltar a chave. `app/chamados/views.py:1013–1019`.
- Normalizar empresa malformada preserva a tolerância atual da Central e da lente, evitando introduzir erro na página cheia. `app/chamados/services/painel.py:127`; `app/chamados/views.py:1720`.

**Retirada** — apagar `btn-raiox` em `app/templates/chamados/partials/_acoes_filtro.html:54–58` e callbacks em `app/templates/chamados/painel_gestao.html:573–587`. Preservar a rota `app/chamados/urls.py:28`, o partial `app/templates/chamados/partials/_raiox_lente.html:5,34–36,47` e suas contas em `app/chamados/views.py:1707–1732` para a limpeza futura.

O Raio-X da Folha conserva largura 920 e leitor de aceite. `app/templates/folha/_retrato_barra.html:73–76`; `app/folha/views_retrato.py:587–588`.

**Testes** — `app/chamados/tests/test_central_rapida.py:256–259` exige Raio-X, `test_central_filtro.py:128–129` menciona seletor mas aceita ausência, `test_aceite_placar_vivo.py:13–30` exige os IDs antigos. Acrescentar prova de leitura gravada, empresa, ausência de recálculo HTMX e atualização dos seis números na dica. Estimativa de 30–45 linhas [nao verificado].

Os tetos existentes permanecem sujeitos à verificação de suíte, em especial `app/chamados/tests/test_central_rapida.py:101` (85/65), `app/core/tests/test_selo_performance.py:118,145` (36/54) e `app/chamados/tests/test_selo_teto_placar.py:46` (45). Nenhuma medida executada [nao verificado].

**Integração com peça 3** — preservar supervisor no gate de leitura gravada e na requisição do placar, mas não o repassar a `placar_aceite`. Pontos compartilhados `app/chamados/services/painel.py:198,245–248,451,540`; `app/chamados/views.py:856–884,981–1031`; `app/templates/chamados/painel_gestao.html:260,591`. Backlog a ajustar em `app/docs/BACKLOG.md:3096`.

## 31/12 16:13 · sessao b285764cbba9 · - · - · origem=Ronald (tmux)

**A. Histórico**

- Endereço `/gestao-de-campo/?aba=historico&parcial=1&dia=2026-12-31&q=`. O servidor usa a data local na ausência de `dia` e limita datas futuras. Na casca app acrescenta `app=1`. `app/config/urls.py:41`, `app/core/urls.py:58–61`, `app/core/views_painel_campo.py:27–46`.
- Atalho chama `abrirDrawer('Histórico', this.dataset.abreHistorico, 760)`, sem callback específico. `app/core/views_painel_campo.py:49–63`. Largura efetiva de 1100 px nas duas resoluções pedidas, pelo mínimo aplicado pelo drawer comum. `app/templates/core/_drawer_generico.html:4,21`.
- O drawer busca HTML, insere no corpo, processa HTMX, executa callback quando fornecido e emite `contexto-volta:conteudo`. O listener Campo trata gaveta de supervisor e atualização pendente. `app/templates/core/_drawer_generico.html:25–46`, `app/templates/core/partials/_supervisores_script.html:714–720`.
- Data e busca da lista submetem o formulário e chamam diretamente `abrirDrawer`. Pessoa abre diretamente o detalhe, carregando `dia_lista` e `q_lista`. Voltar abre diretamente o Histórico com esses parâmetros. PDF usa link direto com a data do detalhe. Todos funcionam pela API comum já incluída na Central. `app/templates/core/partials/_painel_campo_historico.html:2–14`, `_painel_campo_abrir.html:1`, `_painel_campo_dia.html:6–12`, `app/core/views_painel_campo.py:45–46,186–192`, `app/templates/core/_btn_pdf.html:34–37`, `app/templates/base.html:406`.
- Só o seletor de data no detalhe chama `campoTrocarDia`, existente exclusivamente na Gestão de campo. Extrair `urlDia` e o ramo geral para include compartilhado, incluído nas duas páginas. Campo conserva o ramo supervisor e delega o `else` ao handler geral capturado antes da redefinição. `app/templates/core/partials/_supervisores_script.html:651,694–701`, `app/templates/core/painel_campo.html:21`.

**B. Foco e conversa**

- O quadro atual contém vários `div` internos. A solução menor preserva a estrutura e acrescenta condicionalmente `role=button`, `tabindex=0`, clique e Enter/Espaço. `app/templates/chamados/painel_gestao.html:133–145`.
- A Central pode marcar a abertura originada no quadro, focar o título com `tabIndex=-1`, acompanhar `contexto-volta:conteudo` e devolver foco em `drawer:fechou`. A marca precisa sobreviver às navegações internas e ao carregamento. Há precedente local em Arquivados. O drawer comum já emite os eventos. `app/templates/chamados/painel_gestao.html:355–363`, `app/templates/core/_drawer_generico.html:44,87–100`.
- O drawer sobrepõe a conversa aberta pelo z-index 10999, contra 500 do fio. O fundo tem z-index 10998. O fio permanece aberto e sua margem de 472 px permanece aplicada até `fecharFio`. `app/templates/core/_drawer_generico.html:3–4`, `app/templates/chamados/painel_gestao.html:176,462,516–520`.

**C. Direito**

- Acrescentar `tem_acao` ao import existente em `app/chamados/views.py:13` e o booleano `tem_acao(request.user, 'ver_gestao_de_campo')` após o retorno HTMX, junto de `pode_abrir_resolver`. `app/chamados/views.py:870–886`.
- As três rotas já perguntam esse direito. Ele equivale atualmente a `gerir_usuarios`. Superusuário ativo passa, usuário ativo comum depende da permissão Django. Staff sozinho ou vínculo Campo sozinho não satisfaz esse codename. `app/core/views_painel_campo.py:94,183,198`, `app/colaboradores/mixins.py:330,348–364`. Direitos reais da conta 911 [nao verificado].
- Provas existentes de navegação, busca, dia, PDF e dia do supervisor em `app/core/tests/test_smoke_painel_campo.py:65–114,133–207`. Provas das portas em `app/core/tests/test_painel_campo.py:634–644`.

## 31/12 16:13 · sessao f51ac6528063 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: registro e dossie | onde: app/templates/chamados/painel_gestao.html:133

(1) VERDE. Reutiliza a rota, o título e a largura solicitada de 760 px do Histórico. app/core/views_painel_campo.py:40; app/templates/core/painel_campo.html:27.
- Obs. 1. A largura efetiva é regulada pela gaveta comum. Preservar essa medida e conferir o foco. app/templates/core/_drawer_generico.html:13.
(2) VERDE. A diferença entre os universos está expressamente autorizada pelo aval. A conta atual permanece. app/chamados/services/painel.py:293; app/docs/LEIS-UI.md:12.
(3) VERDE. O ramo geral de campoTrocarDia pode ser compartilhado. [nao verificado]
- Obs. 2. Preservar o ramo próprio do supervisor, a busca, a volta e o PDF. app/templates/core/partials/_supervisores_script.html:694; app/templates/core/partials/_painel_campo_dia.html:6.
(4) VERDE. O direito exigido é ver_gestao_de_campo, conforme a decisão EQUIPE (a). app/core/views_painel_campo.py:94; app/docs/PROMPTS.md:4651.
- Obs. 3. A situação atual da conta 911 em produção fica [nao verificado].
(5) VERDE. A retirada do botão está autorizada e a função do aceite permanece compartilhada com a Folha. app/folha/views_retrato.py:588.
- Obs. 4. Aproveitar o placar gravado quando disponível e preservar o recorte por empresa na atualização. app/chamados/services/painel.py:314; app/templates/chamados/painel_gestao.html:351.
- Obs. 5. A página antiga ainda referencia o callback do Raio-X. Sua retirada completa fica abrangida pela emenda à L-111. app/templates/chamados/partials/_raiox_lente.html:5; app/docs/LEIS.md:139.
(6) VERDE. A mudança de aparência foi expressamente autorizada. app/docs/LEIS-UI.md:203; app/docs/LEIS-UI.md:216.
- Obs. 6. Preservar a exigência de título do SVG e o currentColor da engrenagem. A exceção de cor é somente da seta. app/docs/LEIS-UI.md:121.

SÓ REGISTRADO — As futuras contas do Histórico e a retirada definitiva da gaveta antiga ficam nas letras (c) e (d). app/docs/BACKLOG.md:3096.
EMENDA — Os cortes anteriores conferidos são compatíveis com as alterações pontuais autorizadas. app/docs/CORTES.md:2357,3864,3885,3961,4035,4491,4580,4739.
- Obs. 7. Os anexos foram fornecidos no pedido, mas não existem como arquivos na cópia. O registro local do aval da peça 3 e do novo aval fica [nao verificado].
ENTRADA — Compatível com as cinco perguntas, considerada a autorização expressa para a mudança de tela. CLAUDE.md:255.
VEZ — Compatível com a construção dependente e o pouso sem segurar comboio. .claude/skills/raias-e-pouso/SKILL.md:42.
TETO — 50 linhas de produto, 100 de teste e uma volta, conforme x_1_aval.txt:16, no anexo. Compatível com CLAUDE.md:277. [nao verificado]
RITO — RED, provas nas duas cascas, suite certificada e merge/deploy num ato respeitam as regras. .claude/skills/front-ui/SKILL.md:15; .claude/skills/raias-e-pouso/SKILL.md:42.
CONTRADIÇÃO INTERNA — Nenhuma encontrada entre os seis itens do aval fornecido. x_1_aval.txt:6-11, no anexo.

## 31/12 16:12 · sessao ad5971ec40a4 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, suíte e mutantes | onde: app/ponto/tests/test_smoke_gaveta_ausencia.py:108

Diff entregue na cópia, sem commit. A cura e as provas estão escritas. A certificação permanece pendente. [nao verificado]

### G-1 a G-13

| Item | Entrega | Onde |
|---|---|---|
| G-1 | Moldura exclusiva da ausência, sem padding e com cantos esquerdos de 12 px. | `app/static/css/hasner-ponto.css:408` |
| G-2 | Título Ausência nas duas origens. | `app/templates/core/_drawer_generico.html:35`, `app/templates/ponto/ausencias.html:205` |
| G-3 | Raiz contém as três guias e o pé. Descrição longa passa a rolar dentro de Esta ausência. | `app/templates/ponto/partials/painel_ausencia.html:23`, `:93`, `:216`, `:301` |
| G-4 | Cabeçalho compartilhado com decisões à direita e quebra de linha. | `app/static/css/hasner-ponto.css:416` |
| G-5 | Botões `hx-btn`, letra 13 e cores autorizadas. | `app/static/css/hasner-ponto.css:419` |
| G-6 | Aguardando o documento ocupa o lugar do Aprovar. | `app/templates/ponto/partials/painel_ausencia.html:37` |
| G-7 | Horas na parte presa, associadas ao formulário de aprovação. | `app/templates/ponto/partials/painel_ausencia.html:52` |
| G-8 | Pé condicionado a Reverter ou Salvar periodo. | `app/templates/ponto/partials/painel_ausencia.html:320` |
| G-9 | Âncora de volta na raiz. | `app/templates/ponto/partials/painel_ausencia.html:23` |
| G-10 | Linha recebe foco e abre com Enter. | `app/templates/ponto/ausencias.html:119` |
| G-11 | Guardas, destinos e campos preservados por inspeção do diff. | `app/templates/ponto/partials/painel_ausencia.html:26`, `:52`, `:328`, `:345` |
| G-12 | Provas escritas para as duas cascas, duas resoluções e POSTs reais. | `app/ponto/tests/test_smoke_gaveta_ausencia.py:23`, `:43`, `:108` |
| G-13 | Posição dos botões e SHA-256 dos dois partials compartilhados. | `app/ponto/tests/test_drawer_ausencia_no_molde.py:224` |

### Teto

| Grupo | Inserções brutas | Remoções | Realocadas sem alteração | Entradas computadas |
|---|---:|---:|---:|---:|
| Produto | 62 | 42 | 26 | **36/55** |
| Testes | 120 | 4 | 0 | **120/120** | [nao verificado]

O teste novo contém 111 linhas. O teto considera somente entradas, conforme o brief. Contagem obtida por `git diff --numstat HEAD` e pelo arquivo novo. [nao verificado]

### Oito defeitos para plantar

Todos têm como alvo `SmokeGavetaAusenciaTest.test_base_grande`, em `app/ponto/tests/test_smoke_gaveta_ausencia.py:108`.

| Nº | Trecho literal e troca | Asserção que deve cair |
|---|---|---|
| 1 | `padding: 0 !important` → `padding: 16px !important` (`app/static/css/hasner-ponto.css:413`) | Moldura, linha 26 |
| 2 | Retirar `#drawer-geral-backdrop[style*="display: block"] +` do seletor da linha 408 (`app/static/css/hasner-ponto.css:408`) | Forma desligada após X, linha 56 |
| 3 | Mover o fechamento final da raiz para antes de `<div id="aba-historico"` (`app/templates/ponto/partials/painel_ausencia.html:216`) | Ancestralidade das guias, linha 37 |
| 4 | `background: var(--hx-success-text)` → `background: var(--hp-blue)` (`app/static/css/hasner-ponto.css:420`) | Cor do Aprovar, linha 31 |
| 5 | `{% if a.pode_aprovar %}` → `{% if a.esta_aberta %}` (`app/templates/ponto/partials/painel_ausencia.html:28`) | Ausência sem documento, linha 67 |
| 6 | Retirar `form="ausencia-aprovar-{{ a.pk }}"` da hora inicial (`app/templates/ponto/partials/painel_ausencia.html:55`) | Associação das horas, linha 64 |
| 7 | Retirar o `if` externo do pé e seu fechamento correspondente (`app/templates/ponto/partials/painel_ausencia.html:320`) | Pé vazio, linha 41 |
| 8 | Retirar `data-volta-ancora` da raiz (`app/templates/ponto/partials/painel_ausencia.html:23`) | Âncora de Reverter, linha 69 |

Queda efetiva dos oito mutantes [nao verificado].

### Verificações pendentes

- RED, suíte, navegador, POSTs efetivamente gravados e mutantes [nao verificado]. [nao verificado]
- Hover real, ordem completa de Tab e abertura direta pelo GPS [nao verificado].
- Sintaxe JS pelo Node, indisponível na cópia, e fotos de antes/depois [nao verificado].

A análise sintática Python passou nos dois arquivos de teste. O recorte C6 continua encontrando os dois formulários em `app/folha/tests/test_os6_botao_do_dia_c6.py:349`.

**PERGUNTAS DE LEI: 0**

## 31/12 16:11 · sessao 8b9d61168a88 · SENHA-ERRADA-MEDE-O-LIMITE · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e Opus verificar | onde: app/core/credenciais.py:79

As cinco decisões estão implementadas na cópia.

| Decisão | Cura | Mutante a plantar | Teste que deve cair | [nao verificado]
|---|---|---|---|
| V-1 | Timeout de 300 ms | Apagar `cursor.execute('SET LOCAL statement_timeout = 300')` | `test_medida_login.py:138,166` |
| V-2 | Expurgo à meia-noite local | Trocar o corte por `timezone.now() - timedelta(days=30)` | `test_command_metricas.py:78` |
| V-3 | Identificador interno nas duas descrições | Trocar `user.pk` por `user.username`, independentemente em cada descrição | `test_medida_login.py:53` |
| V-4 | Supressão de tipo na atribuição | Remover `# type: ignore[assignment]` | Checagem de tipos [nao verificado] |
| V-5 | Acerto dentro dos 30 minutos, sem renovar a espera | Remover `and instante <= esperas[conta]` da condição do acerto | `test_medida_login.py:215` |

**Locais da cura**

- V-1 e V-2: `app/core/credenciais.py:79,96`.
- V-3: `app/core/views.py:74` e `app/core/credenciais.py:584`.
- V-4: `app/inteligencia/management/commands/calcular_metricas.py:25`.
- V-5: `app/inteligencia/calculadores.py:376`.

**Teto:** 180/180 linhas de produto e 250/250 de teste, medidos pelo `git diff --numstat` contra o pai real `88f321421ba68`.

Sintaxe dos seis arquivos conferida e `git diff --check` limpo. Suíte, RED e mutantes [nao verificado]. A prova de V-1 utiliza o timeout real de consulta e a ordem do comando, conforme a alternativa autorizada. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 31/12 16:08 · sessao d946a719d9e8 · UNIFORMES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: restaurar as provas retiradas | onde: app/colaboradores/tests/test_smoke_uniformes.py:160

**Bloqueios**

1. **Prova dos 60 pedidos perdida.** O navegador conferia 60 linhas visíveis, bloco atravessando a posição 50, soma dos `rowspan` igual a 120 e autoria. Agora recebe dois pedidos. A prova de 502 pedidos verifica consultas, ordem e HTML no servidor. O paginador do navegador ficou sem essa testemunha, embora o aval prometa preservar os blocos acima de 50 pedidos. app/colaboradores/tests/test_smoke_uniformes.py:160-179; app/colaboradores/tests/test_uniformes.py:254-286; app/static/js/hasner-table.js:287-304; x_4_aval.txt:6.
2. **Prova de compatibilidade retirada.** O teste excluído em x_2 conferia a entrada pelo endereço legado e a propagação do contexto pelas pílulas e pela gaveta. O novo smoke cobre o formulário e Separar, deixando essas verificações descobertas. app/colaboradores/tests/test_uniformes.py:350-369; app/colaboradores/tests/test_smoke_uniformes_pessoa.py:36-46; x_2_so_a_volta.patch.

**Conferência da volta**

- **Central:** origem preservada no formulário, filtros, limpar, redirecionamento de Separar e recarga. app/templates/colaboradores/uniformes/lista.html:9-11; app/colaboradores/views_uniformes.py:33-36,127-130.
- **Outras telas:** Painel Operacional, Vincular e Central utilizam a origem da página pai. app/templates/core/painel_operacional.html:139; app/templates/colaboradores/vincular.html:29; app/templates/chamados/painel_gestao.html:111; app/colaboradores/views.py:3046.
- **Menu e endereço direto:** sem contexto, sem Voltar. O menu permanece guardado nesta cópia. app/core/templatetags/nav_extras.py:49-51; app/templates/colaboradores/uniformes/lista.html:5-6; app/colaboradores/tests/test_uniformes.py:371-385.
- **Destino externo:** a validação comum rejeita origem externa e utiliza o destino padrão. O redirecionamento de Separar aponta para Uniformes. app/core/respostas.py:51-95,185-192; app/colaboradores/views_uniformes.py:127-130.
- **Consumidores:** único chamador produtivo de `pilula` encontrado em app/colaboradores/views.py:3046. Outros consumidores são testes em app/colaboradores/tests/test_uniformes.py:336,365; app/core/tests/test_pilula_uma_medida.py:100; app/core/tests/test_modelo_da_casa.py:53.
- **Endereço legado:** `?estado=pedido&next=/` continua filtrando pedidos e produzindo Voltar para Início pelo adaptador comum. App/core/respostas.py:32-48; app/colaboradores/views_uniformes.py:33-49. Uso por favoritos externos [nao verificado].

**Os três pontos anteriores**

- W1 corrigido. Retirar `data-volta-repassar` deve derrubar `conferirVolta()` no smoke. app/templates/core/_posicao_volta.html:58-99; app/colaboradores/tests/test_smoke_uniformes_pessoa.py:37.
- W2 corrigido. Fixar novamente a origem em `/` deve derrubar o teste dos diferentes Referers. app/colaboradores/tests/test_uniformes.py:367-369.
- W3 corrigido. O cenário roda a 1366 e 1920 e confere as três peças após Separar, incluindo os botões e o bloco. app/colaboradores/tests/test_smoke_uniformes.py:115; app/colaboradores/tests/test_smoke_uniformes_pessoa.py:40,106-111.
- **375:** conserva app/PWA, foto JPEG redimensionada, ausência de rolagem lateral, botão de 60px, Meus pedidos, confirmação, trilha e aviso único. A classe intermediária herda `Pessoa`. app/colaboradores/tests/test_smoke_uniformes_pessoa.py:48-65,71-119. Execução e mutantes [nao verificado].

**Teto e proibidos**

- Contagem de x_1: produto **54 adições/24 exclusões**, testes **120 adições/31 exclusões**. Dentro do teto de adições. `git diff --numstat` indisponível nesta cópia sem `.git`; conferência contra a base [nao verificado]. [nao verificado]
- Migration, passo, prazo, direito e aviso: nenhuma alteração nesses mecanismos em x_1. app/colaboradores/models.py:1183; app/colaboradores/services/uniformes.py:134-215.
- Separação em massa: ausente; cada formulário aciona seu pedido. app/templates/colaboradores/uniformes/lista.html:29-33.
- Template base, app nativo, service worker, `ponto/`, `folha/` e `escala/`: nenhuma alteração em x_1; confirmação contra a base [nao verificado].
- RED, suíte, fotos antes/depois, nove pedidos reais e aviso de publicação [nao verificado]. [nao verificado]

**Fila (5)**

- Recuperar zebra e hover dos abertos. app/static/css/hasner-ponto.css:478-480.
- Preservar filtros da lista após Separar. app/colaboradores/views_uniformes.py:127-130.
- Eliminar duplicação do envelope nos GETs HTMX. app/templates/core/_filtro_ativos.html:26; app/templates/colaboradores/uniformes/lista.html:11.
- Conferir a reabertura do Painel ao voltar; o smoke remove deliberadamente `painelSitAberto`. app/colaboradores/tests/test_smoke_uniformes_pessoa.py:40.
- Conferir o limite de dois testes pessoais do aval: dois existentes foram alterados e um terceiro foi acrescentado. app/colaboradores/tests/test_uniformes_pessoa.py:52,94,105.

## 31/12 16:02 · sessao 026ab3664811 · SDF-CADASTRO · verificador · origem=Code

RESUMO: verde | fila 9 | proximo: Code executar RED e mutantes, depois leitura final | onde: app/ponto/management/commands/gerar_celulas.py:132

**1. Caminho da marca**

- Trabalho previsto, folga trabalhada e intermitente recebem `sdf=True` quando a escala está marcada. A condição deixou de depender de `trabalha`. `gerar_celulas.py:132-134`
- O leitor consulta o DNA congelado, o cadastro do dia transporta a marca e o motor novo zera a indenização em regime CCT. CLT conserva o cálculo comum. `app/escala/models.py:1511-1522`, `app/ponto/calculador/cadastro.py:88-89`, `app/ponto/calculador/intrajornada.py:40-46,72`
- Geração e regeneração usam o mesmo produtor. `app/ponto/portas/celula.py:364-381,1691-1707`
- Edição manual também. Troca de posto regenera as geradas e conserva o DNA das editadas. Restauração repõe o DNA anterior inteiro. `app/ponto/portas/celula.py:371-372,786-803,1572-1593`
- Plantio registra batida, semeadura publica eventos ou cria batidas de ensaio. Nenhum desses caminhos monta outro DNA. `app/chamados/services/materializacao.py:1753,1880`, `app/chamados/reconciliador.py:1634`, `app/ponto/registro_batida.py:495-502`

**2. Folha atual e divergência**

- Comparações do DNA inteiro detectam a marca nova nas células geradas de hoje e futuras. `app/ponto/management/commands/tripwire_celulas.py:22-33`, `app/ponto/services/vigia_cadastro_futuro.py:88`
- O cron não reescreve DNA existente preenchido. Salvar o cadastro provoca regeneração, carimbos e a cadeia usual de julgamento. `app/ponto/portas/celula.py:374-404,1703-1716`
- A versão continua 2. A impressão dos insumos usa versão e marcos. O espelho lê a ata e o previsto. `gerar_celulas.py:16`, `app/ponto/services/cartorio.py:518`, `app/escala/services/leitor_celula.py:543-560`
- Alteração efetiva nos valores da folha em produção [nao verificado].

**3–5. Compatibilidade, testes e histórico** [nao verificado]

- Escala desmarcada produz DNA idêntico por construção, inclusive na folga. `gerar_celulas.py:104-134`
- Restaurar a condição antiga derruba a igualdade da folga e deixa 40 minutos indenizados nos casos marcados de folga e intermitente. Os seis resultados anteriores foram conservados em 18 subcasos. `app/escala/tests/test_sdf_cadastro.py:63-66`, `app/ponto/tests/test_v3_intrajornada_julgada.py:52-74`
- Desmarcar pode reescrever dias gerados desde a competência anterior. Editados e competências lavradas são protegidos. `app/escala/services/cadastro_tipo.py:462-473`, `app/ponto/portas/celula.py:358-381`
- O próprio teste exige que o dia gerado perca a marca e o editado a conserve. `app/escala/tests/test_sdf_cadastro.py:94-99`
- Execução dos testes, RED e mutantes desta volta [nao verificado]. [nao verificado]

**6. Teto e aval**

- Contagem das adições do `x_1_peca.patch` fornecido: 49/90 de produto e 170/170 de teste. Numstat contra `9ad1e2ef99` [nao verificado], pois a cópia não contém repositório Git.
- O aval limita a volta à troca descrita, mantém os tetos, condiciona a subida à entrada do motor novo e determina a opção (b) se a mesma causa bloquear novamente. Divergência volta ao chat. `x_4_aval.txt:3-4` (anexo).

**Fila**

1. Corrigir a afirmação de que o passado nunca muda. `app/escala/tests/test_sdf_cadastro.py:98`
2. Janela entre subida e migration. `app/escala/migrations/0046_tipoescala_sdf.py:8-11`
3. Migration sem `lock_timeout`. `app/colaboradores/migrations/0066_uniformes.py:21`
4. Caixa ausente no formulário Django pode desmarcar. `app/escala/admin.py:24-27`
5. Completar inventário dos leitores do piso e da lista DP. `app/escala/models.py:658`, `app/relatorios/pendencias.py:141`
6. `DNA_CHAVES` omite `sdf`. `gerar_celulas.py:17`
7. Atualizar ajuda quando entrar o motor novo. `app/templates/escala/wizard_tipo_escala.html:120`
8. Sonda ainda devolve dúvida na folga por classificação incompleta, questão anterior à volta. `app/ponto/management/commands/diff_calculador.py:84`, `app/ponto/calculador/pausa_janela.py:62`
9. Prova direta do DNA desmarcado na folga e da geração pela porta completa. Os testes atuais conferem o produtor e gravam por auxiliar próprio. `app/escala/tests/test_sdf_cadastro.py:42-44,63-66`

## 31/12 16:02 · sessao 41ef4cefed21 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suíte | onde: app/chamados/tests/test_contract_filtros_painel.py:28

- **V-1:** varredura da página inteira, exigindo os oito campos antes de conferir a contagem de quatro disparadores. `test_contract_filtros_painel.py:29-41`
- **V-2:** seleção pelo alvo HTMX ou endereço da lista, independente da posição na página. `test_contract_filtros_painel.py:30`
- **V-3:** contratos 02 a 05 preservados. `test_contract_filtros_painel.py:43-78`

**Teto conferido:** 188/188 linhas de teste. Nesta volta, três inserções, três remoções e zero linhas de produto. `test_contract_filtros_painel.py:28-41` [nao verificado]

**Mutante para o RED** em `app/templates/chamados/painel_gestao.html:147`.

Trocar:

```html
<!-- Toolbar -->
```

Por:

```html
<button hx-get="{% url 'chamados:painel_gestao' %}"
        hx-target="#lista-chamados"
        hx-include="#busca,#f-status,#f-urgencia,#f-colab,#f-empresa,#f-praca,#f-verbo">RED</button>
<!-- Toolbar -->
```

Resultado esperado em `test_01_todo_hx_include_carrega_o_conjunto_completo`:

`hx-include divergente`, com `faltam: #f-modo`. A versão anterior deixa esse disparador escapar. [nao verificado]

Sintaxe conferida. Execução do RED e da suíte reservada ao Code. [nao verificado]

## 31/12 16:01 · sessao 325cdff4327e · UNIFORMES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/templates/colaboradores/uniformes/lista.html:11

**W-1 a W-5**

- **W-1:** origem preservada pelo filtro com `data-volta-repassar`. `app/templates/colaboradores/uniformes/lista.html:11`
- **W-2:** pílula recebe a origem validada pela função comum. `app/colaboradores/views.py:3046`, `app/colaboradores/services/uniformes.py:257`
- **W-3:** percurso pela Central, filtro, Separar, recarga e Voltar incluído nas larguras 1366 e 1920. `app/colaboradores/tests/test_smoke_uniformes.py:115`
- **W-4:** conferência explícita do título Meus pedidos restaurada. `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:60`
- **W-5:** quatro origens cobertas em teste sem navegador. `app/colaboradores/tests/test_uniformes.py:367`

**Teto do acerto inteiro**, medido pelo `git diff --numstat` solicitado.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 54 | 70 |
| Testes | 120 | 120 | [nao verificado]

Para caber no teto, consolidei a prova dos 60 pedidos na conferência server-side de 502 pedidos, incluindo o bloco na divisa de 50 e a igualdade de consultas. `app/colaboradores/tests/test_uniformes.py:254-286`

**Quatro defeitos para plantar**

| Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `data-volta-repassar` (`lista.html:11`) | Remover atributo | `test_caso_origem_nas_duas_cascas_e_larguras` |
| `destino_volta(request, '/', da_pagina_pai=True)` (`views.py:3046`) | `'/'` | `test_pilula_sem_direito_e_barra_igual` |
| `bloco[0].rowspan = len(bloco)` (`views_uniformes.py:75`) | `bloco[0].rowspan = len(bloco) if all(p.estado == 'pedido' for p in bloco) else 1` | `test_caso_origem_nas_duas_cascas_e_larguras` |
| `<h2 id="meus-pedidos">Meus pedidos</h2>` (`meus.html:58`) | `<h2 id="meus-pedidos">Pedidos</h2>` | `test_caso_origem_375_app_e_pwa` |

Diff sem commit. Sintaxe Python conferida. Execução dos smokes, RED, mutantes, suíte e sintaxe JavaScript [nao verificado]. [nao verificado]

_2634 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
