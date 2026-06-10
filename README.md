# Arquitetura Híbrida de E-Commerce na AWS (Serverless & IaaS)

![Architecture](https://shields.io/badge/architecture-white/logo=architecture)
![AWS]( https://img.shields.io/badge/aws-orange?logo=amazon-aws)

Este projeto foi desenvolvido como parte de uma atividade acadêmica proposta em aula. O desafio consistia em projetar uma solução de arquitetura na nuvem utilizando componentes **Serverless** (S3, Lambda) em conjunto com infraestrutura tradicional baseada em **IaaS** (EC2, EBS).

Embora o objetivo inicial fosse simples, decidi aprofundar os conceitos para desenhar um ecossistema de e-commerce real, resiliente a falhas, escalável e orientado a eventos, aplicando as melhores práticas de mercado recomendadas pela AWS.

---

## Visão Geral da Arquitetura

O sistema foi dividido em duas grandes camadas coesas e independentes, separando a experiência do cliente final da operação administrativa da empresa:

![Diagrama de Arquitetura](./arquitetura.png)

### 1. Camada de Clientes (Loja Virtual - Serverless)

- Focada em alta escala, baixo custo operacional e segurança para o usuário final.
- **Hospedagem & Performance:** O frontend estático do site é armazenado no Amazon S3 e distribuído globalmente através do Amazon CloudFront (CDN), garantindo carregamento rápido e proteção da origem.
- **Autenticação:** Toda a gestão de usuários, login e logout é centralizada de forma segura via Amazon Cognito, integrado ao Amazon API Gateway.
- **Desacoplamento de Tráfego:** As requisições de compra são recebidas pelo API Gateway e descarregadas imediatamente no Amazon SQS. Isso garante que a aplicação suporte picos massivos de acesso (como em uma Black Friday) sem derrubar o sistema.
- **Processamento e Validação:** Uma AWS Lambda consome as mensagens da fila SQS de forma assíncrona, valida a transação com uma API Externa de Pagamentos e grava o resultado no Amazon DynamoDB.
- **Resiliência a Falhas:** Caso a API externa de pagamentos falhe repetidamente, a mensagem é movida automaticamente para uma Amazon DLQ (Dead Letter Queue) para auditoria e reprocessamento posterior, evitando perda de vendas.
- **Notificação Automatizada:** Assim que uma nova compra é registrada com sucesso no banco de dados, o DynamoDB Streams dispara uma segunda função Lambda, que envia um e-mail de confirmação ao cliente utilizando o Amazon SES.

### 2. Camada Administrativa (Retaguarda - IaaS)

- **Computação Confiável:** Um painel web de gerenciamento (ERP/CRM) roda dedicado dentro de uma instância Amazon EC2. Esse modelo foi escolhido para permitir processos de longa duração (como a geração de relatórios fiscais pesados) e o uso de sistemas operacionais tradicionais.
- **Persistência de Dados Locais:** O servidor EC2 possui um volume Amazon EBS (SSD) acoplado, garantindo que logs do sistema, arquivos de configuração e relatórios gerados fiquem salvos de forma segura e permanente, sobrevivendo a reinicializações da máquina.
- **Integração de Dados:** O painel interno rodando no EC2 consome diretamente a tabela do Amazon DynamoDB, permitindo que os administradores monitorem o faturamento, as margens de lucro e as vendas realizadas na loja virtual em tempo real.

## Aprendizados e Evolução do Projeto

O desenvolvimento desta tarefa permitiu uma imersão profunda no ecossistema AWS, consolidando conceitos avançados sobre:

- Diferença prática e financeira entre Serverless (computação por demanda) e EC2/EBS (infraestrutura gerenciada).
- Importância da comunicação síncrona (conexões diretas de rede) versus comunicação assíncrona (filas e eventos).
- Design orientado à tolerância a falhas através do uso de filas de mensagens de erro (DLQ).

---

> [!NOTE]
> Projeto desenvolvido para fins de aprendizado acadêmico nos conceitos de Cloud Computing.
