🧠 Agente de IA para Análise de Reembolsos

Automação inteligente com n8n + IA (Gemini) + Google Sheets + Gmail + Telegram

<img width="933" height="552" alt="image" src="https://github.com/user-attachments/assets/224cbf75-2ddf-416d-88a0-cd91a7639d3b" />
<img width="3698" height="2778" alt="image" src="https://github.com/user-attachments/assets/92544926-857f-47d6-988c-8e0dfb8aba79" />

<img width="1520" height="760" alt="image" src="https://github.com/user-attachments/assets/d1f4b66c-0ae0-4f18-8210-6e3abebebd7d" />


4
📌 Visão Geral

Este projeto implementa um agente de IA para análise de pedidos de reembolso, utilizando:

n8n para automação e orquestração do fluxo

IA (Google Gemini Chat Model) para classificação de clientes

Google Sheets como base de dados

Gmail e Telegram para envio de notificações personalizadas

O objetivo é criar um fluxo automático que recebe solicitações via Webhook, processa o texto com IA, classifica o tipo de cliente e envia mensagens adequadas para cada perfil.

🚀 Funcionalidades

Processamento automático de solicitações enviadas por Webhook

Consulta de registros no Google Sheets

Classificação inteligente da solicitação (Cliente Comum, VIP, Reclamão)

Respostas personalizadas enviadas via:

📧 Gmail

📲 Telegram

Fluxo modular, escalável e de fácil manutenção

🧩 Arquitetura do Fluxo (n8n)

A automação é composta por:

1. Webhook (Entrada)

Recebe uma requisição externa com os dados do pedido de reembolso.

2. AI Agent (Google Gemini)

Interpreta a solicitação e classifica o cliente com base no conteúdo enviado.

3. Google Sheets (Base de Dados)

Obtém dados adicionais para complementar a análise.

4. Structured Output Parser

Normaliza e valida o retorno estruturado da IA.

5. Blocos IF (3 verificações)

Controlam o fluxo com base no tipo de cliente:

If1 — Cliente Comum

If2 — Cliente VIP

If3 — Cliente Reclamão

6. Envio de Mensagens

Cada categoria dispara ações distintas via:

Gmail

Telegram

🖼️ Diagrama do Fluxo

Abaixo, a imagem de referência do fluxo desenvolvido no n8n:

(Utilize sua imagem original ao subir no GitHub — agente de IA para análise de reembolsos.png.)

🛠️ Tecnologias Utilizadas

n8n (orquestração)

Google Gemini Chat Model (IA generativa)

Google Sheets (base de dados)

Gmail API

Telegram Bot API

Structured Output Parser

📂 Estrutura do Repositório
├── agente de IA para análise de reembolsos.json   # Export do fluxo n8n
├── agente de IA para análise de reembolsos.png    # Imagem do fluxo
└── README.md

📥 Importando o Workflow no n8n

Acesse seu n8n

Vá em Import > From File

Selecione o arquivo:

agente de IA para análise de reembolsos.json


Publique e configure as credenciais de cada nó (Gmail, Google Sheets, Telegram etc.)

⚙️ Configuração Necessária
🔑 APIs e Credenciais

Você deverá configurar:

Credenciais Google (Gmail + Sheets)

Token do Telegram Bot

Webhook público (n8n Cloud, Tunneling ou servidor próprio)

Chave de API do Google Gemini

📝 Exemplos de Uso

Envie um POST para o Webhook:

{
  "cliente": "João Pereira",
  "mensagem": "Gostaria de pedir reembolso pois o produto chegou danificado."
}


O fluxo irá:

Processar com IA → Detectar tipo de cliente

Selecionar o caminho correto (Comum/VIP/Reclamão)

Enviar mensagens automáticas personalizadas

🤝 Contribuições

Pull requests são bem-vindos!
Sinta-se à vontade para sugerir melhorias ou novas funcionalidades.

📄 Licença

Este projeto está sob a licença MIT.
