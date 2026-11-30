# Fluxo simplificado

A execução do programa em sandbox continua disponível, preservando limites, validação de código e assinatura. A avaliação humana no frontend é opcional e não altera as verificações de execução.

A rota de análise de anomalias foi retirada, inclusive do catálogo de contratos exportados. `/api/v2/simular` ignora orçamento e solicitação de calibração de clientes antigos e não retorna alternativas ou enquadramento financeiro. Interpretação, reinterpretação, explicações e comparação contratual continuam disponíveis.

A chamada principal do backend para cálculo executável é `/api/v2/executar-programa`. A chave interna deve continuar igual nos dois serviços. Não há mudança de credenciais ou provedor.
