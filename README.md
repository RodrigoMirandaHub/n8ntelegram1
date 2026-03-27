🚀 Automação com n8n + Google Sheets + Telegram
<img width="720" height="299" alt="heeet" src="https://github.com/user-attachments/assets/09740f97-45ec-4fd2-a3af-06d7df17aa01" />
<img width="1109" height="511" alt="telegram n8n" src="https://github.com/user-attachments/assets/1d8cb5d9-99a3-4af8-83ee-abd4b9816e0f" />

Este projeto utiliza o n8n para automatizar o envio de mensagens no Telegram com base em dados armazenados no Google Sheets.

📌 📖 Como funciona
  Um gatilho diário executa o workflow às 9h
  O n8n busca linhas na planilha
  Filtra registros com status "Não Enviado"
  Limita o envio para 1 item por dia

Envia mensagem para o Telegram contendo:
  Título
  Resumo do texto
  Link do artigo
  (Opcional) Atualiza o status para "Enviado"
  🧩 🛠️ Tecnologias utilizadas
  n8n
  Google Sheets
  Telegram
  API do Telegram (Bot)


📷 📸 Demonstração
  Planilha (dados de entrada)
  Título
  Texto
  URL
  Status
  Workflow no n8n
  Trigger (Cron)
  Google Sheets node
  Filtro
  Telegram node  

⚙️ ⚡ Como configurar
1. Criar bot no Telegram

Use o BotFather para gerar o token

2. Configurar n8n
  Adicione credenciais do Telegram
  Configure o node "Send Message"
  Insira seu chat_id
3. Configurar Google Sheets
  Criar colunas:
  TITULO
  TEXTO
  URL
  ENVIO

💡 💼 Possíveis melhorias
  Atualizar status para "Enviado" automaticamente
  Enviar para múltiplos usuários
  Integrar com WhatsApp
  Criar dashboard com métricas
  Adicionar IA para resumir textos
🎯 Objetivo do projeto

Demonstrar habilidades em:

  Automação de processos
  Integração de APIs

  Manipulação de dados
  Criação de workflows
