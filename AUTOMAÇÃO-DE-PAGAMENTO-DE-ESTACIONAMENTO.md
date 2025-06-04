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

## Fluxo do Cliente:

1. O cliente entra no estacionamento.
   - Cliente se aproxima do estacionamento e é liberado.
   - Caso **não esteja cadastrado**, o sistema automaticamente cadastra e aguarda a finalização do cadastro via mensagem).
2. Após estacionar o veículo:
   - Cliente acessa o local desejado.
3. Durante a saída:
   - O cliente envia mensagem para o whatsapp da aplicação via Qr code espalhados no local.
    -Recebe notificação com as informações para efetuar o pagamento.
   - O cliente realiza o pagamento via pix copia e cola ou qr code.
4. Após o pagamento, o cliente é liberado para sair do estacionamento.

#### Fluxo do Sistema:

1. O sistema captura a placa do carro na **entrada**.
2. O sistema registra a placa no banco de dados.
3. Durante a permanência do veículo, o sistema aguarda o momento em que o cliente solicita o pagamento.
   - O sistema calcula o valor da estadia com base no horário de entrada e no horário da solicitação de pagamento.
4. Ao receber contato do cliente, o sistema finaliza o cadastro requisitando Nome e E-mail.
5. O sistema gera as informações de pagamento (ex.: QR Code Pix) e as envia ao cliente.
6. Após o pagamento, o sistema:
   - Registra o pagamento no banco de dados.
   - Registra o horário máximo que o veículo deve sair (15 minutos a partir do pagamento).
7. Na saída, o sistema captura a placa novamente.
   - Caso o pagamento esteja confirmado e dentro do prazo, o sistema realiza a liberação do carro.
   - Caso contrário, o sistema bloqueia a saída até que o pagamento seja regularizado.

### 2.2 Diagrama de Classes de Domínio

![mermaid-diagram-2025-06-04-182435](https://github.com/user-attachments/assets/a22b1ef1-c315-4e34-85e3-1926ee95bd99)


---

## 3. Casos de Uso e Requisitos

### 3.1 Diagrama de Casos de Uso
![Image](https://github.com/user-attachments/assets/c0673632-68a5-4fb0-9032-4349c4fd3e1a)

### 3.2 Especificação do Cenário de Caso de Uso (opcional)

**Tabela 3 - Descrição do caso de uso**

# Especificação do Cenário de Casos de Uso

| **Ator**               | **Pré-condições**                                                                                           | **Fluxo básico**                                                                                                                                                                                                                                                       | **Fluxo alternativo 1**                                                                                                  | **Pós-condições**                                                                                             |
|-------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Cliente                 | O cliente deve ter um veículo para estacionar e um dispositivo com acesso à internet e WhatsApp instalado. | 1. Cliente entra no estacionamento.<br>2. Cliente escaneia o QR Code disponível no local.<br>3. O QR Code redireciona o cliente para uma conversa no WhatsApp da solução.<br>4. Cliente envia uma mensagem com a placa do veículo.<br>5. Cliente segue as instruções para pagamento. | 1. Cliente não envia a mensagem.<br>2. Sem a mensagem, o sistema não consegue calcular o valor ou liberar o pagamento.   | Cliente realiza o pagamento e consegue sair do estacionamento com o veículo liberado.                         |
| Sistema de Estacionamento | O sistema de reconhecimento de placas deve estar funcionando e integrado ao banco de dados.              | 1. Sistema captura a placa na entrada.<br>2. Sistema registra a placa no banco de dados.<br>3. Sistema aguarda a mensagem do cliente com a placa.<br>4. Calcula o valor da estadia com base no horário de entrada.<br>5. Gera as informações de pagamento e envia ao cliente. | 1. Sistema não consegue capturar a placa automaticamente.<br>2. O cliente é instruído a informar a placa manualmente via WhatsApp. | Sistema registra o pagamento e o horário máximo de saída, encerrando o processo.                             |


### 3.3 Diagrama de Estados

![mermaid-diagram-2025-06-03-224329](https://github.com/user-attachments/assets/53f46bee-ae4a-4895-b8b1-f3eb22b16f53)



## Explicação dos Estados do Diagrama de Automação de Estacionamento

### 1. **Aguardando_Aproximacao**
Estado inicial do sistema. O equipamento/sistema está aguardando que um veículo se aproxime para iniciar o processo de leitura e validação.

### 2. **Realizando_Leitura**
O sistema detectou a aproximação de um veículo e está realizando a leitura dos dados necessários (ex: placa, tag RFID, QR code, etc.).

### 3. **Validando_Leitura**
Neste estado, o sistema valida se a leitura dos dados do veículo foi realizada com sucesso e se os dados coletados são válidos.

### 4. **Validando_Pendencias_Placa**
Após validar a leitura, o sistema verifica se há pendências associadas à placa do veículo (ex: mensalidade em atraso, bloqueios, notificações).

### 5. **Liberado**
O veículo foi validado e não possui pendências. O acesso está liberado, podendo seguir para etapas adicionais caso necessário (ex: contato via WhatsApp ou coleta de informações do veículo).

### 6. **Aguardando_Contato_Whatsapp**
O sistema aguarda que o cliente realize contato via WhatsApp, geralmente para prosseguir com alguma etapa do processo, como cadastro, validação de informações ou recebimento de instruções.

### 7. **Aguardando_Informacoes_Veiculo**
Após o contato inicial, o sistema aguarda que o cliente forneça informações adicionais sobre o veículo, caso sejam necessárias para liberar o acesso.

### 8. **Gerando_Dados_Pagamento**
O sistema está gerando os dados necessários para o pagamento (ex: valor, forma de pagamento, código, link).

### 9. **Aguardando_Pagamento**
O sistema aguarda a confirmação do pagamento pelo cliente, seja via aplicativo, QR code, cartão, etc.

### 10. **Confirmacao_Pagamento_Operadora**
Após o cliente efetuar o pagamento, o sistema aguarda a confirmação da operadora ou gateway de pagamento para seguir com a liberação.

### 11. **Confirmado**
O pagamento foi confirmado com sucesso. O processo pode finalizar com a liberação do veículo ou preparar o sistema para o próximo atendimento.

### 12. **(Final)_Liberado**
Estado final de sucesso. Todo o fluxo foi completado e o acesso foi liberado ao veículo.

### 13. **Validando_Desejo_Nova_Tentativa**
Se o pagamento não for confirmado, o sistema verifica se o cliente deseja tentar realizar o pagamento novamente ou encerrar o processo.

### 14. **Aguardando_Nova_Tentativa_Pagamento**
O sistema aguarda uma nova tentativa de pagamento por parte do cliente, retornando ao fluxo de pagamento.

### 15. **Nao_Confirmado**
Estado final. O pagamento não foi confirmado e o cliente optou por não tentar novamente, encerrando o processo sem liberação.

### 16. **Nao_Liberado**
Estado final. O veículo possui pendências que não foram regularizadas, impossibilitando a liberação do acesso.

### 17. **Aguardando_Regularizacao_Pendencias**
Quando são encontradas pendências na placa, o sistema aguarda que o cliente realize as ações necessárias para regularizar a situação (ex: pagamento de multa, envio de documentos).

### 18. **Regularizacao_Concluida**
O cliente realizou a regularização das pendências. O sistema retorna para a validação das pendências da placa para verificar se está tudo correto antes de seguir o fluxo.

### 3.4 Protótipo
Imaginamos uma tela para administradores, representada pela figura abaixo (Alto nível).

```
+------------------------------------+
|         Painel do Administrador    |
+------------------------------------+
|   Veículos Estacionados:           |
|   1. Placa: ABC-1234               |
|      Horário de Entrada: 14:00     |
|   2. Placa: DEF-5678               |
|      Horário de Entrada: 15:30     |
|                                    |
|   [Consultar Placa]                |
|   [Gerar Relatório Diário]         |
+------------------------------------+
```

### 3.5 Requisitos Funcionais
**Tabela 1 - Lista de Requisitos Funcionais**

## Requisitos Funcionais

| **ID RF** | **Descrição**                                                                 |
|-----------|-------------------------------------------------------------------------------|
| RF01      | O sistema deve capturar a placa do veículo automaticamente ao entrar no estacionamento. |
| RF02      | O sistema deve registrar a placa no banco de dados ao capturá-la na entrada. |
| RF03      | O sistema deve calcular o valor da estadia com base no horário de entrada e no horário de solicitação de pagamento. |
| RF04      | O sistema deve gerar as informações de pagamento (ex.: QR Code Pix) e enviá-las ao cliente. |
| RF05      | O sistema deve registrar o pagamento no banco de dados após sua confirmação. |
| RF06      | O sistema deve registrar o horário máximo permitido para saída do veículo (15 minutos após o pagamento). |
| RF07      | O sistema deve capturar a placa do veículo novamente ao sair e verificar se o pagamento foi realizado. |
| RF08      | O sistema deve liberar a saída do veículo se o pagamento for confirmado e estiver dentro do prazo permitido. |
| RF09      | O sistema deve permitir a consulta manual de placas não reconhecidas automaticamente. |

### 3.6 Requisitos Não Funcionais
**Tabela 2 - Lista de Requisitos Não Funcionais**

## Requisitos Não Funcionais

| **ID RNF** | **Descrição**                                                                 | **Classificação**       |
|------------|-------------------------------------------------------------------------------|-------------------------|
| RNF01      | O sistema deve estar disponível 99,9% do tempo, garantindo alta disponibilidade. | Alta Prioridade         |
| RNF02      | O sistema deve proteger os dados dos clientes, garantindo conformidade com a LGPD (Lei Geral de Proteção de Dados). | Alta Prioridade         |
| RNF03      | O sistema deve suportar até 1.000 transações simultâneas sem perda de desempenho. | Média Prioridade        |
| RNF04      | O tempo médio de resposta do sistema deve ser inferior a 2 segundos.         | Alta Prioridade         |
| RNF05      | O sistema deve utilizar criptografia para todas as transações financeiras realizadas via Pix. | Alta Prioridade         |
| RNF06      | A interface do sistema deve ser intuitiva e acessível, seguindo padrões de usabilidade. | Média Prioridade        |
| RNF07      | O sistema deve ser compatível com diferentes navegadores (Chrome, Firefox, Edge e Safari). | Baixa Prioridade        |
| RNF08      | O sistema deve permitir integração com APIs externas, como sistemas de câmeras de reconhecimento de placas. | Média Prioridade        |
| RNF09      | O sistema deve garantir que as capturas de placas sejam feitas com uma precisão mínima de 95%. | Alta Prioridade         |
| RNF10      | O sistema deve garantir que a validação e liberação do veículo na saída ocorram em menos de 3 segundos. | Alta Prioridade         |

---


## 4. Modelos de Projeto

[Para dois casos de uso que façam parte principal do negócio, desenvolver os respectivos diagramas de sequência.]

**Figura 3.1 – Diagrama de Sequência Casos de Uso X**  
**Figura 3.2 – Diagrama de Sequência Casos de Uso Y**

[Elaborar o Diagrama de Classes de Projeto a partir dos diagramas de sequência.]

### Diagrama de Modelos de Interação
Caso de uso para entrada de veículo:
![mermaid-diagram-2025-06-03-225059](https://github.com/user-attachments/assets/2ad5fec9-f1a5-45d1-809b-849090cd6cb5)

Caso de uso para pagamento:

![mermaid-diagram-2025-06-04-184100](https://github.com/user-attachments/assets/89e6760d-6f43-45d9-bee4-77ba1ffa06b0)

Caso de uso para saída do estacionamento:
![mermaid-diagram-2025-05-09-232819](https://github.com/user-attachments/assets/fbdf7854-4486-4314-b647-739e963cca62)


**Figura 3.3 – Diagrama de Classes**

![mermaid-diagram-2025-05-14-214159](https://github.com/user-attachments/assets/5bbdbcdf-d829-431f-94e7-77a5f7d51fa4)



## 5. Modelos de Componentes

![Image](https://github.com/user-attachments/assets/9e56f350-c276-46c6-8fea-ec957e15c20e)
**Figura 4 – Diagrama de Componentes**

Especificação de interface:

Cliente:

  - id: Identificador único do cliente.
  - nome: Nome do cliente.
  - cpf: Número do CPF do cliente.
  - veiculo: Associação com a classe Veiculo (um cliente pode ter um ou mais veículos).
  - pagamento: Associação com a classe Pagamento (um cliente pode ter um ou mais pagamentos).

Veiculo:

  - placa: Placa do veículo.
  - modelo: Modelo do veículo.
  - cor: Cor do veículo.
  - cliente: Associação com a classe Cliente (um veículo pertence a um cliente).
   
Reconhecimento de Placa:

  - imagem: Imagem da placa.
  - placaReconhecida: Placa reconhecida na imagem.
  - dataHora: Data e hora do reconhecimento.

Pagamento:

  - id: Identificador único do pagamento.
  - valor: Valor do pagamento.
  - dataHora: Data e hora do pagamento.
  - formaPagamento: Forma de pagamento utilizada.
  - cliente: Associação com a classe Cliente.

Estacionamento:

  - nome: Nome do estacionamento.
  - endereço: Endereço do estacionamento.
  - capacidadeTotal: capacidade total do estacionamento.
  - vagasDisponiveis: número de vagas que estão disponíveis.
  - precoHora: preço por hora do estacionamento.


Cancela:

  - id: Identificador único da cancela.
  - status: Status da cancela (aberta ou fechada).
  - dataHoraAbertura: Data e hora da última abertura.
  - dataHoraFechamento: Data e hora do último fechamento.

Registro:

  - id: Identificador único do registro.
  - dataHoraEntrada: Data e hora de entrada.
  - dataHoraSaida: Data e hora de saída.
  - placa: Placa do veículo.
  - valorPago: Valor pago. 

---

## 6. Arquitetura em Camadas

[Explicitar a divisão em camadas lógicas e a distribuição dos componentes e módulos em cada camada.]
![image](https://github.com/user-attachments/assets/995a1900-f52c-4a43-afc0-a4fbb2e4c784)

### Usuário/Condutor
- **Descrição**: Representa o usuário final que interage com o sistema para entrada e saída do veículo em um estacionamento.
- **Função**: Realiza ações como aproximar o veículo das cancelas, efetuar pagamentos ou aguardar a liberação da saída.

---

### Entradas/Saídas
- **Descrição**: Ponto de interação inicial entre o usuário e o sistema, responsável por capturar os eventos (entrada ou saída do veículo) e encaminhá-los para o sistema através do **API REST**.
- **Função**: Serve como o gatilho para os processos subsequentes, como validação de placa, registro de logs e liberação de cancelas.

---

### API REST
- **Descrição**: Interface central para comunicação entre os módulos do sistema. Todos os dados e comandos transitam por esta camada.
- **Função**: 
  - Receber solicitações de entrada ou saída de veículos.
  - Encaminhar essas solicitações para os módulos responsáveis (Ex.: Módulo de Pagamento e Pix).
  - Garantir que os dados sejam processados de maneira padronizada.

---

### Módulo de Entrada de Veículos
- **Descrição**: Gerencia todas as operações relacionadas à entrada de veículos, incluindo validação de placa e registro da entrada no sistema.
- **Função**: 
  - Registrar a entrada do veículo.
  - Interagir com o **Serviço de Logs Singleton** para manter o histórico de acessos.
  - Atualizar o **Banco de Dados** com os dados do veículo.

---

### Módulo de Saída de Veículos
- **Descrição**: Gerencia as operações relacionadas à saída de veículos, incluindo validação de pagamento e liberação de saída.
- **Função**: 
  - Validar se o pagamento foi realizado.
  - Interagir com o **Serviço de Logs Singleton** para registrar a saída.
  - Atualizar o **Banco de Dados** com os dados de saída.

---

### Serviço de Logs Singleton
- **Descrição**: Implementado como um **Singleton**, este serviço garante que uma única instância seja responsável por centralizar os registros de entrada, saída e eventos no sistema.
- **Função**: 
  - Registrar eventos de entrada e saída de veículos.
  - Fornecer logs para auditoria e geração de relatórios.
- **Padrão Utilizado**: **Singleton** - Garante que haja apenas uma instância do serviço de logs em todo o sistema.

---

### Módulo de Pagamento e Pix
- **Descrição**: Responsável por gerenciar todas as operações relacionadas a pagamentos, incluindo a geração de QR Codes Pix e integração com APIs externas.
- **Função**: 
  - Validar e processar pagamentos.
  - Integrar-se com APIs de Pix e WhatsApp.
  - Garantir que o pagamento seja registrado no sistema.

---

### Adapter para API Pix
- **Descrição**: Um **Adapter** que converte a interface da API Pix para o formato esperado pelo sistema.
- **Função**:
  - Facilitar a comunicação com serviços externos de pagamento Pix.
  - Garantir que o sistema seja independente de mudanças na API da integração.
- **Padrão Utilizado**: **Adapter** - Permite que o sistema converse com a API Pix, mesmo que a interface dela seja incompatível com o sistema.

---

### Façade para Serviços Pix
- **Descrição**: Uma **Façade** que encapsula a complexidade da comunicação com a API Pix, oferecendo uma interface simplificada para o **Módulo de Pagamento e Pix**.
- **Função**:
  - Simplificar chamadas para a API Pix.
  - Gerenciar tarefas como autenticação e envio de solicitações em uma única interface.
- **Padrão Utilizado**: **Façade** - Fornece uma interface de alto nível para interagir com o subsistema de Pix.

---

### Adapter para API WhatsApp
- **Descrição**: Um **Adapter** que traduz a interface da API WhatsApp para o formato esperado pelo sistema.
- **Função**:
  - Enviar notificações ou atualizações via WhatsApp.
  - Garantir compatibilidade com mudanças futuras na API WhatsApp.
- **Padrão Utilizado**: **Adapter** - Facilita a integração com a API WhatsApp.

---

### Façade para Serviços WhatsApp
- **Descrição**: Uma **Façade** que encapsula a complexidade da comunicação com a API WhatsApp, oferecendo uma interface simplificada para o **Módulo de Pagamento e Pix**.
- **Função**:
  - Simplificar o envio de mensagens via WhatsApp.
  - Gerenciar tarefas como autenticação e envio de mensagens em uma única interface.
- **Padrão Utilizado**: **Façade** - Fornece uma interface de alto nível para interagir com o subsistema de WhatsApp.

---

### Factory Method Gerador de QR Code
- **Descrição**: Um **Factory Method** usado para criar instâncias de geradores de QR Codes Pix.
- **Função**:
  - Permitir flexibilidade ao criar diferentes implementações de geradores de QR Code.
  - Facilitar a substituição ou extensão de funcionalidades no futuro.
- **Padrão Utilizado**: **Factory Method** - Define uma interface para criar objetos, mas permite que subclasses decidam qual classe instanciar.

---

### Instância de Gerador Prototype
- **Descrição**: Um **Prototype** usado para criar clones de objetos geradores de QR Code com configurações padrão.
- **Função**:
  - Evitar recriação de objetos do zero, utilizando a clonagem de instâncias existentes.
- **Padrão Utilizado**: **Prototype** - Especifica novos objetos copiando protótipos já existentes.

---
### Decorator Validação e Logs
- **Descrição**: Um **Decorator** que adiciona funcionalidades de validação e registro de logs às operações realizadas pelo **Módulo de Pagamento e Pix**.
- **Função**:
  - Adicionar responsabilidades extras (como validações e logs) de maneira dinâmica, sem alterar a estrutura original do objeto.
- **Padrão Utilizado**: **Decorator** - Anexa funcionalidades adicionais a um objeto dinamicamente.
---

# Fluxo de Teste: Pagamento via Pix

## Objetivo
Validar o fluxo completo de pagamento de estacionamento utilizando Pix, desde a solicitação até a confirmação do pagamento e liberação da saída.

## Pré-condições
- Usuário/condutor cadastrado no sistema, com veículo associado.
- Veículo já realizou entrada e possui cobrança pendente.
- API do Pix e WhatsApp disponíveis (ou mockadas/fake).

---

## Passos do Teste

1. **Solicitação detalhada do usuário**
   - Usuário acessa o whatsapp via QR Code e informa:
     - Identificação (pode ser login, CPF, e-mail e placa).
     - Confirmação do desejo de sair do estacionamento.
   - O sistema valida a identidade do usuário e o registro de entrada do veículo.

2. **Verificação de pendências**
   - O sistema consulta se há valores pendentes para aquele veículo/usuário.
   - Caso existam pendências, exibe o valor e solicita confirmação do pagamento.

3. **Geração do QR Code Pix**
   - Sistema solicita ao módulo “Pagamento Pix” a geração de um QR Code para pagamento.
   - Factory Method cria instância do gerador de QR Code.
   - QR Code é gerado com informações da cobrança.

4. **Exibição do QR Code ao Usuário**
   - O QR Code é enviado ao usuário via conversa pelo WhatsApp.

5. **Realização do pagamento**
   - Usuário realiza o pagamento via aplicativo bancário utilizando o QR Code Pix.

6. **Confirmação automática**
   - Adapter da API Pix recebe a confirmação do pagamento.
   - O sistema atualiza o status do pagamento para “pago” e registra o evento.

7. **Liberação da saída**
   - Sistema libera a saída do veículo (cancela automática).
   - Log de evento é registrado (pagamento, saída).

8. **Notificação ao usuário**
   - Sistema envia mensagem de confirmação (WhatsApp ou interface) informando que a saída está liberada.

---

## Pós-condições
- Pagamento registrado e associado à entrada/saída do veículo.
- Evento logado no sistema.
- Mensagem de confirmação enviada ao usuário.
- Veículo liberado para saída.

---

## Validações
- QR Code corresponde à cobrança correta.
- Status do pagamento atualizado somente após confirmação do Pix.
- Logs completos de todas as operações.
- Usuário recebe confirmação pelo canal correto.
- Timout de PIX.
---

## Possíveis Testes Negativos
- Falha na geração de QR Code Pix (simular indisponibilidade do serviço).
- Pagamento não confirmado (timeout ou rejeição).
- Falha na integração com WhatsApp (mensagem não enviada).
- Falha na atualização do banco de dados.
- Falha na integração com o banco de dados.


### 7. Modelo de Implantação

Elaborar um diagrama de Deployment para o projeto apresentando a tecnologia que será utilizada em cada camada da arquitetura.

**Figura X – Diagrama de Implantação**
