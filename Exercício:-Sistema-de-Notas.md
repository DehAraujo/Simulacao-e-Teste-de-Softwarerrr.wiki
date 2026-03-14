HTA (Hierarchical Task Analysis) descreve como um usuário realiza uma tarefa dividindo-a em subtarefas hierárquicas.
Vou montar 5 HTAs, cada um baseado nas 5 funcionalidades do sistema GeoSegment que aparecem na tabela.

Vou usar a estrutura padrão:

Objetivo (Goal)

Subtarefas numeradas

Plano de execução

1️⃣ HTA – Segmentação de Imagens (Upload e Processamento)

Objetivo: Realizar a segmentação automática de uma imagem de uso e cobertura do solo.

Tarefas

Executar segmentação de imagem

Selecionar imagem da área de interesse
1.1 Abrir interface de upload
1.2 Escolher arquivo (.tiff ou .png)
1.3 Validar formato e tamanho da imagem

Enviar imagem para o sistema
2.1 Confirmar upload
2.2 Verificar se o arquivo foi carregado corretamente

Processar a imagem
3.1 Iniciar segmentação automática
3.2 Executar inferência do modelo
3.3 Gerar mapa segmentado pixel a pixel

Visualizar resultado
4.1 Exibir imagem original
4.2 Exibir mapa segmentado

Plano:
1 → 2 → 3 → 4

2️⃣ HTA – Seleção de Redes Neurais e Informações Técnicas

Objetivo: Escolher o modelo de IA utilizado na segmentação.

Tarefas

Selecionar arquitetura de rede neural

Acessar menu de modelos
1.1 Abrir painel de seleção de rede
1.2 Visualizar lista de modelos disponíveis

Comparar arquiteturas
2.1 Analisar descrição do modelo
2.2 Ver parâmetros técnicos
2.3 Ver dataset utilizado

Escolher modelo
3.1 Selecionar V0 (benchmark)
3.2 Selecionar V1
3.3 Selecionar V2 (DeepLabV3+)

Confirmar seleção
4.1 Aplicar modelo ao processamento
4.2 Exibir rede ativa no sistema

Plano:
1 → 2 → 3 → 4

3️⃣ HTA – Geração de Insights e Dashboards

Objetivo: Analisar resultados da segmentação e gerar estatísticas.

Tarefas

Gerar insights a partir da segmentação

Acessar painel de análise
1.1 Abrir dashboard de resultados
1.2 Selecionar processamento realizado

Analisar mapa segmentado
2.1 Visualizar classes identificadas
2.2 Identificar padrões espaciais

Analisar estatísticas
3.1 Visualizar proporção por classe
3.2 Ver métricas de desempenho
3.3 Analisar distribuição espacial

Visualizar gráficos
4.1 Gráfico de porcentagem por classe
4.2 Gráfico comparativo de áreas

Plano:
1 → 2 → 3 → 4

4️⃣ HTA – Comparação Temporal de Resultados

Objetivo: Comparar mudanças no uso do solo entre períodos.

Tarefas

Comparar resultados entre períodos

Selecionar datasets
1.1 Escolher imagem do período atual
1.2 Escolher imagem do período anterior

Executar comparação
2.1 Carregar mapas segmentados
2.2 Alinhar imagens geoespaciais

Analisar mudanças
3.1 Detectar expansão urbana
3.2 Detectar redução de vegetação
3.3 Identificar novas áreas agrícolas

Visualizar resultados
4.1 Mostrar mapa comparativo
4.2 Mostrar gráfico de variação por classe

Plano:
1 → 2 → 3 → 4

5️⃣ HTA – Dashboard Inicial (Histórico e Timeline)

Objetivo: Consultar histórico de processamentos e atividades.

Tarefas

Consultar histórico do sistema

Acessar dashboard inicial
1.1 Abrir página principal
1.2 Visualizar timeline de atividades

Consultar processamentos anteriores
2.1 Ver lista de imagens processadas
2.2 Ver modelo utilizado
2.3 Ver data de processamento

Selecionar processamento
3.1 Abrir resultado específico
3.2 Visualizar mapas gerados

Utilizar dados
4.1 Copiar estatísticas
4.2 Exportar resultados

Plano:
1 → 2 → 3 → 4

✅ Esses 5 HTAs cobrem exatamente as 5 funcionalidades da sua tabela:

Segmentação de imagens

Seleção de redes neurais

Geração de insights e dashboards

Comparação temporal

Dashboard inicial / histórico