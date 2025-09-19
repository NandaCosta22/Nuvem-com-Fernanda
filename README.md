
# 📚 Anotações de Estudo: 

# AWS & Cloud Computing 

Este repositório contém minhas anotações, resumos e insights sobre os cursos da trilha **Santander Code Girls 2025** focada em computação em nuvem com AWS.

![Texto alternativo](https://cdn-icons-png.freepik.com/256/11753/11753604.png?semt=ais_white_label)

---
# Conceito AWS 


![Logo da AWS](https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg)


A AWS é uma plataforma que oferece serviços de Computação em Nuvem. Seu lançamento foi em 2006 e captou milhões de clientes no mundo todo.

---

# Infraestrutura Global 🌐

- A AWS oferece mais de 200 serviços no mundo todo,
- Possui muitos data centers que são divididos em **Regions** e **Availability Zones**.

 **Regions (Regiões)**

 São áreas geográficas onde as Availability Zones se localizam. São projetadas para serem isoladas umas das outras para evitar o maior número de falhas e garantir a melhor estabilidade possível. Cada região é composta por **2 ou mais zonas de disponibilidade**.

 **Pontos a considerar ao escolher uma região**
 - Compliance
 - Disponibilidade
 - Custo 
 - Latência

 **Availability Zones (Zonas de Disponibilidade)**

 São os data centers isolados dentro de uma região porém ligados logicamente para garantir alta disponibilidade, robustez e estabilidade. 

**São 37
regiões lançadas,**

**117
Zonas de disponibilidade,**

**31 Zonas locais e zonas do Wavelength para aplicações de latência ultrabaixa.**

---

# Modelo de Negócio 💼

 ## Principais tópicos
  - Modelo de Computação em Nuvem
  - Pague pelo uso
  - Planos Flexíveis
  - Três tipos de Nuvem
  - Variedade de serviços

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

# Modelos de Nuvem

| Modelo   | Descrição                         |
|----------|-------------------------------------------|
| Privada  | Recursos isolados e gerenciados pela empresa |
| Pública  | Infraestrutura compartilhada via internet |
| Híbrida  | Combina nuvem pública e privada           |


# Serviços na AWS

(Sob atualização conforme o andamento dos estudos e aprofundamento de conceitos)

## Amazon EC2

![EC2 LOGO](https://www.educative.io/api/edpresso/shot/5757582081785856/image/5707702298738688)

Máquinas virtuais da AWS que funcionam tanto com Windows quanto com Linux e são compostas por:
- CPU
- Memória
- Sistema Operacional
- Disco
- Rede

a EC2 é um modelo IaaS, para a escolha de uma instância EC2 devemos levar em consideração a necessidade da aplicação a ser hospedada e a compatibilidade.

## Amazon EBS 
 ![EBS LOGO](https://tutorialslink.com/Article_img/Blog_image/86c42b4e-096b-49d9-90e7-c7a5873014ce.png)

 É um seviço de armazenamento em blocos, confiável e escalável, utilizado para:
 - Armazenamento de Banco de Dados
 - Armazenamento de volumes de uma Instância EC2
 - Guardar dados de aplicações, logs de sistemas e outros
 - Criar discos virtuais HD ou SSD conectados à uma instância, servindo como uma expansão.

## Amazon S3

![LOGO S3](https://www.itexperts.com.br/wp-content/uploads/2021/09/24112307/s33.jpg)

É um serviço de armazenamento escalável, projetado para guardar qualquer volume de dados e acessálo de qualquer lugar via internet. Utilizado para:
  - Armazenar arquivos de aplicações móveis
  - arquivar dados de longo prazo (S3 Glacier)
  - Suportar Machine Learning e Big Data.

O S3 oferece 99,99% de **disponibilidade** e 99,999999999% de **durabilidade**.

# Boas Práticas de Segurança na Conta AWS 🔐🪪

- Criar conta root e depois guardar
- Não Compartilhar dados da Conta
- Autenticação Multifator (MFA)
- Estabelecer barreira de proteção para permissões
- Atenção aos emails com cobrança de serviços
- Não Utilizar a conta root para rodar todos os serviços, apenas utilizar ela como forma de controle de usuários e permissões, é recomendável criar uma conta com privilégios parecidos com a root para administrar grupos de usuários e servidores.


# Continua...



  


































