# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: **07/12/2025**
Empresa: Abstergo Industries (Setor Farmacêutico - Hub de Distribuição)
Responsável: **Thiago Fernandes Jacques**

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Thiago Fernandes Jacques**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar **diminuição de custos imediatos**, visando liberar recursos financeiros para investimento estratégico em logística e distribuição.

---

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos, focando na otimização e redução de despesas com infraestrutura e armazenamento, que são cruciais para a manutenção de sistemas de gestão de estoque e rastreamento de distribuição.

### Etapa 1: Otimização de Recursos Computacionais

* **Nome da ferramenta:** **AWS Compute Optimizer**
* **Foco da ferramenta:** Análise e Recomendações de Tamanho (*Rightsizing*)
* **Descrição de caso de uso:**
    * O Compute Optimizer foi implementado para analisar a utilização histórica de instâncias Amazon EC2 (que suportam ERPs e sistemas de gerenciamento de pedidos) e funções AWS Lambda (usadas em integrações logísticas).
    * O serviço identificou instâncias e recursos superdimensionados (provisionados em excesso), que estavam sendo subutilizados, mas cobrados em sua totalidade.
    * A equipe seguiu as recomendações precisas do Compute Optimizer para reduzir o tamanho dessas instâncias e volumes para as especificações mais econômicas, mantendo a performance exigida nos picos de processamento de pedidos.
    * **Redução de Custos Imediata:** Eliminação do desperdício de capacidade de computação não utilizada, realocando fundos para necessidades operacionais primárias.

### Etapa 2: Gerenciamento Inteligente de Armazenamento

* **Nome da ferramenta:** **Amazon S3 Intelligent-Tiering**
* **Foco da ferramenta:** Migração Automática de Dados para Classes de Armazenamento Mais Baratas
* **Descrição de caso de uso:**
    * O Amazon S3 Intelligent-Tiering foi configurado para monitorar grandes volumes de dados de *compliance* regulatório, históricos de transações e logs de auditoria (comuns no setor farmacêutico).
    * O serviço agora move automaticamente dados que não são acessados frequentemente para camadas de armazenamento mais baratas, como acesso infrequente ou acesso de arquivamento instantâneo.
    * A implementação inicial focou em *buckets* contendo dados de rastreabilidade (logs antigos de IoT e temperatura) que precisam ser mantidos por longos períodos regulatórios, mas são raramente acessados.
    * **Redução de Custos Imediata:** Pagamento de tarifas de armazenamento significativamente mais baixas para grandes volumes de dados históricos e regulatórios, sem comprometer a recuperação em caso de auditoria.

### Etapa 3: Identificação e Desligamento de Recursos Ociosos

* **Nome da ferramenta:** **AWS Trusted Advisor (Categoria de Otimização de Custos)**
* **Foco da ferramenta:** Identificação de Recursos Ociosos e Desperdícios
* **Descrição de caso de uso:**
    * O Trusted Advisor foi utilizado para identificar rapidamente recursos que não geravam valor imediato, como endereços IP elásticos não associados ou *load balancers* de ambientes de teste desativados.
    * Após a identificação de bancos de dados de *staging* esquecidos (sem conexões ativas), *snapshots* antigos e volumes EBS de projetos de P&D descontinuados, a equipe agiu para remover ou desligar esses recursos.
    * Essa etapa garantiu que a infraestrutura que estava provisionada sem utilidade fosse desativada, eliminando custos invisíveis.
    * **Redução de Custos Imediata:** Desativação de cobranças de recursos de infraestrutura órfãos ou ociosos, permitindo que os gestores de custos tenham uma visão mais limpa da infraestrutura ativa essencial.

---

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado **a redução significativa dos custos operacionais de TI na nuvem (Cloud FinOps), a eliminação do desperdício de recursos computacionais e de armazenamento, e a criação de uma cultura de otimização contínua**, o que aumentará a eficiência e a produtividade da empresa e fornecerá capital para fortalecer a capacidade como hub de distribuição. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, especialmente em áreas de *supply chain* e *compliance*.

## Anexos

* Relatório de Análise do AWS Compute Optimizer (Pós-Otimização).
* Dashboard de Monitoramento de Custos da AWS (Comparativo Mês Anterior vs. Mês Atual, destacando a economia).
* Documentação de Configuração do S3 Intelligent-Tiering nos principais *buckets* de dados regulatórios.
* Lista de Recursos Desligados/Removidos com base nas recomendações do Trusted Advisor.

---

Assinatura do Responsável pelo Projeto:

**Thiago Fernandes Jacques**