# AUTOMAÇÃO DE PAGAMENTO DE ESTACIONAMENTO

## ENGENHARIA DE SOFTWARE

**TURMA 201815117.000.05P**

**Integrantes:**
- **Gustavo Nunes Lazoti** - RA: 10409876
- **Pedro Nogueira Ribeiro** - RA: 10324924
- **Diogo Fassina Garcia** - RA: 10417030

**Local:** São Paulo  
**Data:** 01/2025

---

## SUMÁRIO

1. [Objetivo](#objetivo)  
    1.1. [Necessidade de Negócio](#necessidade-de-negócio)  
    1.2. [Visão atual do Negócio](#visao-atual-do-negocio)  
2. [Contexto de Negócio e Processos](#contexto-de-negocio-e-processos)  
    2.1. [Modelo de Negócio Proposto](#modelo-de-negocio-proposto)  
    2.2. [Diagrama de Classes de Domínio](#diagrama-de-classes-de-dominio)  
3. [Casos de Uso e Requisitos](#casos-de-uso-e-requisitos)  
    3.1. [Diagrama de Casos de Uso](#diagrama-de-casos-de-uso)  
    3.2. [Especificação do Cenário de Caso de Uso](#especificacao-do-cenario-de-caso-de-uso)  
    3.3. [Diagrama de Estados](#diagrama-de-estados)  
    3.4. [Protótipo](#prototipo)  
    3.5. [Requisitos Funcionais](#requisitos-funcionais)  
    3.6. [Requisitos Não Funcionais](#requisitos-nao-funcionais)  
4. [Modelos de Projeto](#modelos-de-projeto)  
5. [Modelos de Componentes](#modelos-de-componentes)  
6. [Arquitetura em Camadas](#arquitetura-em-camadas)  
7. [Modelo de Implantação](#modelo-de-implantacao)

---

## 1. Objetivo

Desenvolver um sistema automatizado de pagamento para estacionamentos que utilize reconhecimento de placas veiculares e pagamento via Pix, eliminando a necessidade de tickets físicos e interação humana no processo de cobrança, proporcionando maior eficiência operacional e melhor experiência ao usuário.

### 1.1 Necessidade de Negócio

O software ajudará diversos clientes que encontram problemas nos sistemas tradicionais de cobrança de estacionamento, como:

- Clientes com pressa, por meio da eliminação de filas em máquinas de pagamento e guichês.
- Administradores dos estacionamentos, por meio da otimização do fluxo operacional do estacionamento com registros digitais automáticos.
- clientes com dificuldades para usar o sistema de ticket, com a melhoria da experiência do cliente ao oferecer um processo de pagamento mais fluído e menos oneroso.
- proprietários de estacionamentos, com a redução de custos com equipamentos físicos.

### 1.2 Visão atual do Negócio

Atualmente, os estacionamentos típicos funcionam com processos manuais ou semi-automatizados.

![WhatsApp Image 2025-03-19 at 20 42 56](https://github.com/user-attachments/assets/dfba1d9d-ac4d-4830-9b32-d30cadd83e77)

1. **Entrada do veículo:** O cliente recebe um ticket físico através de uma máquina dispensadora ou funcionário. Alternativamente, em alguns sistemas, a placa é registrada manualmente por um atendente.
2. **Permanência no estacionamento:** O cliente deve guardar o ticket físico ou lembrar-se de sua vaga/horário de entrada.
3. **Processo de pagamento:** Antes de sair, o cliente precisa localizar um terminal ou guichê de pagamento, enfrentar possíveis filas, inserir o ticket físico ou informar sua placa, e realizar o pagamento através de dinheiro, cartão ou outros meios disponíveis.
4. **Saída do veículo:** O cliente apresenta o comprovante de pagamento a um funcionário ou insere o ticket validado em uma máquina para liberar a saída.
5. **Controle e gestão:** A administração do estacionamento utiliza sistemas não padronizados para efetuar o controle e registro dos pagamentos.

---

## 2. Contexto de Negócio e Processos

O mercado de estacionamentos enfrenta desafios relacionados à ineficiência operacional, altos custos com equipamentos e pessoal, e experiência do cliente insatisfatória. Os métodos tradicionais de cobrança geram filas, atrasos e inconveniências. Existe uma crescente demanda por soluções digitais que modernizem este setor, especialmente após a popularização do Pix como meio de pagamento no Brasil.

Este projeto responde a essa necessidade oferecendo uma solução que automatiza o processo de identificação e pagamento através de tecnologia de reconhecimento de placas, reduzindo custos operacionais para administradores de estacionamentos e simplificando significativamente a experiência dos usuários.

### 2.1 Modelo de Negócio Proposto
![Image](https://github.com/user-attachments/assets/7407ea30-ade7-4782-8b8e-259b38c7ed22)

#### Fluxo do Cliente:

1. Cliente entra no estacionamento.
2. Após estacionar o veículo, verifica-se se o cliente já está cadastrado.
3. Se não estiver cadastrado, o cliente efetua o cadastro de sua placa na plataforma.
4. Ao sair, recebe notificação e as informações para efetuar o pagamento.
5. Acessa o site de pagamento.
6. Realiza o pagamento.

#### Fluxo do Sistema:

1. Câmera captura a placa na entrada.
2. Sistema registra e verifica se o veículo está cadastrado.
3. Monitora a permanência do veículo.
4. Detecta a saída do veículo.
5. Calcula o valor com base no tempo.
6. Gera cobrança e envia notificação.
7. Processa o pagamento.
8. Confirma a transação e envia comprovante.
9. Encerra o processo ou gerencia casos de não pagamento.

### 2.2 Diagrama de Classes de Domínio

| **Nome da Classe**           | **Descrição**                                                                                                                                  |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Veículo**                   | Representa um automóvel que utiliza o estacionamento. Armazena informações como placa, modelo, cor e outros atributos de identificação.       |
| **Cliente**                   | Representa o usuário do sistema, proprietário de um ou mais veículos. Contém dados pessoais, informações de contato e credenciais de acesso.  |
| **Estacionamento**            | Representa o local físico onde os veículos são estacionados. Contém informações sobre endereço, capacidade, horário de funcionamento e preços.|
| **Registro**                  | Representa uma entrada e saída de um veículo no estacionamento. Armazena timestamps de entrada/saída, duração da permanência e status atual.  |
| **Pagamento**                 | Representa uma transação financeira realizada pelo cliente. Contém informações como valor, data/hora, método de pagamento (Pix) e status.     |
| **NotificaçãoPagamento**      | Representa mensagens enviadas aos clientes sobre pendências de pagamento, comprovantes e lembretes. Inclui canal de envio (email/SMS), conteúdo e status. |
| **QRCode**                    | Representa os códigos gerados para facilitar o cadastro de novos clientes e para pagamento via Pix. Contém dados de validade, tipo e informações codificadas. |
| **RegistroCaptura**           | Representa os dados de captura de imagem da placa realizados pelas câmeras. Inclui timestamp, imagem capturada, confiabilidade do reconhecimento e resultado da leitura. |
| **TabelaPreços**              | Representa a estrutura de precificação do estacionamento. Inclui valores por período, descontos, tarifas especiais e regras de cobrança.       |
| **HistóricoEstacionamento**   | Mantém o histórico completo de utilizações do estacionamento por um cliente/veículo, permitindo consultas e análises posteriores.            |
| **ConfiguraçãoSistema**       | Armazena parâmetros de configuração global do sistema, como tempos de tolerância, políticas de notificação e regras de negócio.               |

---

## 3. Casos de Uso e Requisitos

### 3.1 Diagrama de Casos de Uso
![Image](https://github.com/user-attachments/assets/c0673632-68a5-4fb0-9032-4349c4fd3e1a)

### 3.2 Especificação do Cenário de Caso de Uso (opcional)

**Tabela 3 - Descrição do caso de uso**

| **Ator** | **Pré-condições** | **Fluxo básico** | **Fluxo alternativo 1** | **Pós-condições** |
|----------|-------------------|------------------|-------------------------|-------------------|
| Cliente   | Cliente estar dentro do estacionamento         | O Cliente entra na aplicação via QR code, insere sua placa corretamente, efetua o pagamento corretamente.     |     O Cliente entra na aplicação via QR code, insere sua placa incorretamente, a aplicação retorna para o estado de pedir a placa até o cliente inserir sua placa corretamente. efetua o pagamento corretamente.         | O Cliente é liberado para sair       |

| **Ator** | **Pré-condições** | **Fluxo básico** | **Pós-condições** |
|----------|-------------------|------------------|-------------------|
| Estacionamento   | Estar aberto         | Estacionamento guarda o horário de entrada e a placa. Oferece essa informação a aplicação quando lhe é pedido. Aguarda o sinal de liberação da aplicação, e quando este é recebido, espera o Cliente chegar na catraca.     |    Libera o Cliente    |


### 3.3 Diagrama de Estados
![Image](https://github.com/user-attachments/assets/13e6317d-f1fd-42de-91ef-8ae52deac19a)

### 3.4 Protótipo
[Link ou descrição do protótipo]

### 3.5 Requisitos Funcionais
**Tabela 1 - Lista de Requisitos Funcionais**

| **ID RF** | **Descrição** |
|-----------|---------------|
| [ID]      | [Descrição]   |

### 3.6 Requisitos Não Funcionais
**Tabela 2 - Lista de Requisitos Não Funcionais**

| **ID RNF** | **Descrição** | **Classificação** |
|------------|---------------|-------------------|
| [ID]       | [Descrição]   | [Classificação]   |

---

## 4. Modelos de Projeto

[Para dois casos de uso que façam parte principal do negócio, desenvolver os respectivos diagramas de sequência.]

**Figura 3.1 – Diagrama de Sequência Casos de Uso X**  
**Figura 3.2 – Diagrama de Sequência Casos de Uso Y**

[Elaborar o Diagrama de Classes de Projeto a partir dos diagramas de sequência.]

**Figura 3.3 – Diagrama de Classes**

---

## 5. Modelos de Componentes

[Colocar aqui o diagrama de componentes desenvolvidos a partir dos Modelos de Projeto.]  
**Figura 4 – Diagrama de Componentes**

[Explicitar a especificação da interface implementada pelo componente de software no modelo.]

---

## 6. Arquitetura em Camadas

[Explicitar a divisão em camadas lógicas e a distribuição dos componentes e módulos em cada camada.]

---

## 7. Modelo de Implantação

Elaborar um diagrama de Deployment para o projeto apresentando a tecnologia que será utilizada em cada camada da arquitetura.

**Figura X – Diagrama de Implantação**
