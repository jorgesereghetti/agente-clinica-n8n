# Agente Clínica Estética (n8n Workflow)

Este repositório contém o fluxo de automação do **Agente de Atendimento Virtual para Clínicas de Estética** construído no n8n. Ele funciona como um atendente inteligente (orquestrador principal e subagentes) integrado ao WhatsApp, Google Calendar, Google Drive e banco de dados Supabase.

---

## 🚀 Funcionalidades

- **Orquestração Inteligente**: Agente principal (Jurandir) que detecta a intenção do cliente e aciona o subagente responsável.
- **Suporte a Múltiplos Formatos**: Processamento de mensagens de texto e áudio (com transcrição via Google Gemini).
- **Subagente de Informações (RAG)**: Consulta uma base de conhecimento vetorial no Supabase para tirar dúvidas sobre serviços, preços e horários da clínica.
- **Subagente de Cadastro**: Cria, lê, atualiza e remove dados cadastrais de pacientes diretamente na tabela do Supabase.
- **Subagente de Agendamento**: Gerencia o calendário criando, buscando, atualizando ou cancelando eventos no Google Calendar.

---

## 🛠️ Requisitos e Integrações

Para rodar este fluxo no seu n8n, você precisará configurar as seguintes credenciais e nós:
- **Evolution API** (Integração WhatsApp)
- **Supabase** (Banco de dados e Busca Vetorial/Embeddings)
- **Google Calendar** (Agendamento de consultas)
- **Google Drive** (Carregamento de PDFs da base de conhecimento)
- **Google Gemini** ou **Groq (Llama 3)** (Modelos de Linguagem/LLM)
- **Redis** (Gerenciamento de memória de chat e controle de concorrência/debounce)

---

## 📦 Como Importar

1. Baixe o arquivo [`agente-clinica-n8n.json`](./agente-clinica-n8n.json) deste repositório.
2. Acesse sua instância do n8n.
3. No menu lateral, crie um novo Workflow.
4. Clique nos três pontinhos no canto superior direito e selecione **Import from File** (Importar de arquivo).
5. Selecione o arquivo baixado.
6. Associe as credenciais da sua conta do Google, Supabase, Redis e LLMs nos respectivos nós.

---

## 🔒 Segurança e Sanitização

> [!NOTE]
> Este repositório foi sanitizado para segurança de dados. Todos os UUIDs de Webhook, IDs de agendas do Google Calendar, e-mails de desenvolvedor, tokens da Evolution API e logs de teste (`pinData`) com informações reais foram removidos e substituídos por placeholders padrão.
