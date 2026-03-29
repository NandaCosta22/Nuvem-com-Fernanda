# 📚 Anotações de Estudo

# AWS & Cloud Computing 

Este repositório contém minhas anotações, resumos e insights sobre os cursos da trilha **Santander Code Girls 2025** focada em computação em nuvem com AWS.

<img src="https://cdn-icons-png.flaticon.com/512/8911/8911178.png" alt="Nuvem Logo" width="300"/>

---

 # Conceito AWS 
---

<img src="https://www.pinclipart.com/picdir/big/126-1262879_image-aws-logo-png-clipart.png" alt="Logo AWS" Width="300" />

A AWS é uma plataforma que oferece serviços de Computação em Nuvem. Seu lançamento foi em 2006 e captou milhões de clientes no mundo todo.

---

# Infraestrutura Global 🌐

- A AWS oferece mais de 200 serviços no mundo todo,
- Possui muitos data centers que são divididos em **Regions** e **Availability Zones**.

**Regions (Regiões)**  
Áreas geográficas onde as Availability Zones se localizam. Cada região é composta por **2 ou mais zonas de disponibilidade**.

**Availability Zones (Zonas de Disponibilidade)**  
Data centers isolados dentro de uma região, mas interligados logicamente para garantir alta disponibilidade.

📊 **Números atuais**  
- 37 Regiões  
- 117 Zonas de Disponibilidade  
- 31 Zonas Locais e Wavelength para latência ultrabaixa  

```mermaid
graph TD
  A[Usuário] --> B[AWS Cloud]
  B --> C[EC2]
  B --> D[S3]
  B --> E[Lambda]
```
---

# Características da AWS
---
## Principais tópicos
- Pague pelo uso
- Planos flexíveis
- Modelos de Nuvem
- Variedade de serviços
---
### 💰 Pague pelo uso
Na nuvem, você só paga pelo que consome — semelhante a uma conta de energia ou água.  
Esse modelo elimina altos custos iniciais e permite ajustar os recursos conforme a necessidade.

**Benefícios:**
- Sem custos fixos elevados
- Flexibilidade para aumentar ou reduzir recursos
- Transparência nos gastos

**Exemplo prático:**  
Se você usar uma instância EC2 por 10 horas, será cobrado apenas por esse período de uso.

---

### 📑 Planos Flexíveis
Os provedores de nuvem oferecem diferentes modelos de pagamento para atender a diversos cenários:

- **On-Demand**: paga apenas pelo uso imediato, sem compromisso.  
- **Reserved Instances**: desconto para quem reserva capacidade por 1 ou 3 anos.  
- **Spot Instances**: preços reduzidos para capacidade ociosa, ideal para workloads tolerantes a interrupções.  

| Plano        | Característica             | Ideal para            |
|--------------|----------------------------|-----------------------|
| On-Demand    | Flexibilidade total         | Testes, protótipos    |
| Reserved     | Economia a longo prazo      | Produção estável      |
| Spot         | Preço baixo                 | Processamento em lote |

```mermaid
graph LR
  A[On-Demand] --> B[Uso imediato]
  C[Reserved] --> D[Economia a longo prazo]
  E[Spot] --> F[Preço reduzido]
```
---
### 🌍 Modelos de Nuvem

| Modelo   | Descrição                         |
|----------|-------------------------------------------|
| Privada  | Recursos isolados e gerenciados pela empresa |
| Pública  | Infraestrutura compartilhada via internet |
| Híbrida  | Combina nuvem pública e privada           |
  
```mermaid
graph LR
  A[Privada] --> B[Controle total]
  C[Pública] --> D[Escalabilidade]
  E[Híbrida] --> F[Equilíbrio]
```
---
## 🛠️ Variedade de Serviços

A nuvem oferece centenas de serviços que cobrem diferentes áreas.  
Aqui estão alguns dos principais agrupados em categorias:

| Categoria     | Exemplos de Serviços AWS                          | Finalidade Principal                          |
|---------------|---------------------------------------------------|-----------------------------------------------|
| **Compute**   | EC2, Lambda, Elastic Beanstalk                    | Processamento e execução de aplicações        |
| **Storage**   | S3, EBS, Glacier                                  | Armazenamento de objetos, blocos e arquivos   |
| **Database**  | RDS, DynamoDB, Aurora                             | Bancos de dados relacionais e NoSQL           |
| **Networking**| VPC, CloudFront, Route 53                         | Redes privadas, distribuição de conteúdo, DNS |
| **AI/ML**     | SageMaker, Rekognition, Comprehend                | Inteligência artificial e aprendizado de máquina |
| **Segurança** | IAM, KMS, WAF, Shield                             | Controle de acesso, criptografia e proteção   |
| **DevOps**    | CodePipeline, CloudFormation, CodeDeploy          | Automação de deploy e infraestrutura como código |
| **Analytics** | Athena, Redshift, Kinesis                         | Análise de dados, data warehouse e streaming  |

---

## 🌩️ Conceitos Avançados de Nuvem
---
- **Cloud Native**: aplicações desenhadas para rodar diretamente em ambientes de nuvem, usando microserviços, containers e CI/CD.

- **Serverless**: modelo em que você não gerencia servidores, apenas funções que rodam sob demanda (ex.: AWS Lambda).

- **Edge Computing**: processamento de dados próximo da origem (dispositivos, sensores), reduzindo latência.

- **Multi-cloud**: uso de mais de um provedor de nuvem (AWS, Azure, GCP) para evitar dependência única.

- **FinOps**: práticas de gestão financeira na nuvem para otimizar custos e consumo.

---

# Modelo de Computação em Nuvem

# SaaS - Software as a Service
 
  Modelo de entrega que o fornecedor hospeda a aplicação e a disponibiliza na internet para seus clientes. O usuário paga pelo consumo e o provedor cuida da infraestrutura, atualizações e segurança.

# IaaS - Infrasctructure as a Service
  
  Modelo de alocação de infraestrutura de nuvem para de aplicações, streamings e arquivos como:

   **💻Servidores Virtuais**

   **📦Armazenamento**

   **🌐Rede**

   **👾Firewalls e Balanceadores de Carga**

  Também serve como ferramenta de Migração de Servidores.

# PaaS - Plataform as a Service

 Modelo de computação em nuvem que fornece uma plataforma completa para desenvolver, testar, implantar e gerenciar aplicações. Incluindo:

 - Sistema Operacional
 - Banco de Dados
 - Ferramentas de Desenvolvimento
 - Middleware
 - Hospedagem e escalabilidade

---

# ⚙️ Serviços na AWS

A AWS oferece uma ampla variedade de serviços que atendem diferentes necessidades de TI.  
Aqui estão alguns dos principais, organizados com ícones e descrições:

---

### 💻 Amazon EC2
<img src="https://velog.velcdn.com/images/gloom/post/fa02eb58-eeb2-48b6-9035-424bf619ce5a/image.png" alt="EC2 Logo" width="120"/>

Máquinas virtuais configuráveis (IaaS) para rodar aplicações em Windows ou Linux.  
Componentes: CPU, memória, disco, rede e sistema operacional.

---

### 📦 Amazon EBS
<img src="https://velog.velcdn.com/images/koo8624/post/754d88cf-7dbd-4310-a8d1-0e0a80451e31/image.png" alt="EBS Logo" width="120"/>

Armazenamento em blocos escalável e confiável.  
Usado para volumes de EC2, bancos de dados e expansão de discos virtuais.

---

### 🗄️ Amazon S3
<img src="https://www.liblogo.com/img-logo/aw314s096-aws-s3-logo-setting-up-aws-s3-for-open-edx-blog.png" alt="S3 Logo" width="120"/>

Armazenamento de objetos com alta durabilidade (99,999999999%) e disponibilidade (99,99%).  
Ideal para arquivos, backups, Big Data e Machine Learning.

---

### 🐳 Amazon ECS
<img src="https://image.pngaaa.com/640/876640-middle.png" alt="ECS Logo" width="120"/>

Serviço de orquestração de containers (Docker) para rodar aplicações escaláveis.  
Permite deploy e gerenciamento de microserviços.

---

### 📊 Amazon CloudWatch
<img src="https://images.icon-icons.com/2699/PNG/512/amazon_cloudwatch_logo_icon_168663.png" alt="CloudWatch Logo" width="120"/>

Serviço de monitoramento e observabilidade.  
Coleta métricas, logs e eventos para acompanhar desempenho e segurança.

---

### 🔐 AWS IAM
<img src="https://miro.medium.com/v2/resize:fit:1400/1*SPv3x6t7MbD9zDjK4T78Uw.png" alt="IAM Logo" width="120"/>

Gerenciamento de identidades e acessos.  
Permite criar usuários, grupos e políticas de segurança para controlar permissões.

---

### 🌐 Amazon VPC
<img src="https://images.seeklogo.com/logo-png/47/1/aws-vpc-logo-png_seeklogo-474621.png" alt="VPC Logo" width="120"/>

Criação de redes privadas virtuais na nuvem.  
Permite controlar tráfego, sub-redes e segurança de aplicações.

---

### 🤖 Amazon SageMaker
<img src="https://i1.wp.com/ml2quantum.com/wp-content/uploads/2020/06/images.jpg?resize=225%2C225&ssl=1" alt="SageMaker Logo" width="120"/>

Plataforma para treinar e implantar modelos de Machine Learning.  
Facilita o desenvolvimento de IA em escala.

---

## 🔐 Serviços de Segurança da AWS

A AWS oferece diversos serviços voltados para segurança, controle de acesso e proteção de dados.  
Aqui estão alguns dos principais:

| Serviço        | Função Principal                                      | Exemplos de Uso |
|----------------|-------------------------------------------------------|-----------------|
| **IAM**        | Gerenciamento de identidades e acessos                | Criar usuários, grupos e políticas de permissão |
| **KMS**        | Serviço de gerenciamento de chaves                    | Criptografia de dados em S3, EBS e RDS |
| **Cognito**    | Autenticação e gerenciamento de usuários              | Login em aplicações web e mobile |
| **Shield**     | Proteção contra ataques DDoS                          | Defender aplicações expostas na internet |
| **WAF**        | Firewall de aplicações web                           | Bloquear tráfego malicioso e regras personalizadas |
| **Inspector**  | Avaliação automática de vulnerabilidades              | Scan de instâncias EC2 e containers |
| **GuardDuty**  | Detecção de ameaças inteligente                       | Monitoramento de atividades suspeitas |
| **CloudTrail** | Auditoria e rastreamento de ações na conta AWS        | Registro de quem acessou e o que foi feito |
| **Security Hub** | Centralização                                       | Painel único de segurança e compliance |


---

### ✨ Benefícios
- Controle granular de permissões (IAM)  
- Criptografia avançada e gestão de chaves (KMS)  
- Proteção contra ataques externos (Shield, WAF)  
- Monitoramento contínuo e auditoria (CloudTrail, GuardDuty)  
- Conformidade e boas práticas centralizadas (Security Hub)

---

# Boas Práticas de Segurança na Conta AWS 🔐🪪

- Criar conta root e depois guardar
- Não Compartilhar dados da Conta
- Autenticação Multifator (MFA)
- Estabelecer barreira de proteção para permissões
- Atenção aos emails com cobrança de serviços
- Não Utilizar a conta root para rodar todos os serviços, apenas utilizar ela como forma de controle de usuários e permissões, é recomendável criar uma conta com privilégios parecidos com a root para administrar grupos de usuários e servidores.



## Continua...




































