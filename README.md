# Aprendizados: Assistente de Delivery com AWS Step Functions e Bedrock

Registro do que aprendi no desafio de projeto do bootcamp **AWS - Agentes de IA em Campo** (DIO), que propõe a construção de um assistente de delivery utilizando o **Amazon Bedrock** (Inteligência Artificial Generativa) integrado ao **AWS Step Functions** (orquestração de fluxo de trabalho).

Este documento não é o projeto em si, e sim um resumo dos conceitos e aprendizados que tive ao estudar o tema proposto pelo desafio.

## 📌 Sobre o desafio

O desafio propõe construir um assistente de delivery combinando o **Amazon Bedrock** (para a parte de Inteligência Artificial Generativa) com o **AWS Step Functions** (para orquestrar o fluxo de trabalho da aplicação). Abaixo estão os principais conceitos que estudei para entender como essa integração funciona.

## 🧠 O que eu aprendi

### Microsserviços vs. Monolito

- Em uma arquitetura **monolítica**, toda a aplicação funciona como um único bloco.
- Em uma arquitetura de **microsserviços**, a aplicação é quebrada em várias partes menores e independentes, que funcionam em conjunto — como um conjunto de ferramentas que se comunicam entre si.
- Cada etapa/serviço geralmente depende de outro para funcionar. Para que esses serviços se comuniquem, normalmente se usam **serviços de mensageria** (como o RabbitMQ), em que alguns sistemas publicam mensagens e outros ficam "ouvindo" essas mensagens.

### AWS Step Functions

O nome já resume a proposta: **Step** (passo) + **Function** (função). É um serviço da AWS que permite orquestrar esses passos e funções de forma visual, no estilo *clique e arraste*, sem precisar montar toda a infraestrutura de mensageria manualmente.

**Principais benefícios:**
- Integração rápida entre serviços
- Processamento simples de tarefas
- Automação de processos
- Processamento de dados sob demanda
- Visualização da arquitetura de forma orientada a elementos (fluxograma visual)

Na prática, o Step Functions serve para **automatizar processos** e **orquestrar as automações** entre diferentes serviços da AWS.

### Máquina de Estado (State Machine)

- O projeto criado no Step Functions é chamado de **máquina de estado**, e é ela quem controla o **fluxo de trabalho (workflow)** da aplicação.
- Ou seja: **fluxos de trabalho são máquinas de estado**.
- É possível criar tomadas de decisão dentro do fluxo (como um `if`), além de definir ações e padrões específicos para cada etapa.
- Criar uma máquina de estado é, na prática, **criar um aplicativo**.

### Amazon States Language (ASL)

- É a linguagem usada para definir os estados da máquina, baseada em **JSON**.
- Cada bloco de estado é escrito em ASL e define os valores de entrada e saída daquela etapa.
- O funcionamento é bem direto: **entra um JSON, sai um JSON** — cada bloco recebe uma informação, processa e repassa para o próximo.

### Custos e permissões

- A execução de uma máquina de estado **gera custo por execução**.
- É necessário configurar corretamente as **permissões de perfil (IAM)** da máquina de estado, para que ela tenha acesso aos serviços com os quais precisa se comunicar (como o Bedrock, por exemplo).

### Prompt Chaining

- **Encadeamento de prompts**: técnica em que a saída de um prompt (resposta do modelo) é usada como entrada para o próximo prompt, permitindo construir fluxos de raciocínio mais complexos com a IA generativa, passo a passo — o que se conecta diretamente com a lógica do Step Functions.

## 🎯 Principais aprendizados

Estudando esse desafio, entendi como é possível sair de uma arquitetura de aplicação única (monolítica) para um modelo orquestrado por eventos e estados, usando o Step Functions como "cola" entre os serviços — e como essa orquestração se aplicaria a um fluxo de IA generativa com o Bedrock, permitindo montar um assistente que recebe uma solicitação, processa com IA e devolve uma resposta estruturada, de forma visual e sem precisar gerenciar infraestrutura de mensageria manualmente.

## 🔗 Referências

- Bootcamp: [AWS - Agentes de IA em Campo](https://web.dio.me) (DIO)
- Desafio de projeto: Criando um Assistente de Delivery com AWS Step Functions e Bedrock
