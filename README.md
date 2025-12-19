# 🏥 Aura - Sistema de Teletriagem Inteligente

Aura é um chatbot de teletriagem que utiliza inteligência artificial para classificar a gravidade de casos de saúde e direcionar pacientes para o serviço de saúde mais adequado.

## 🎯 Sobre o Projeto

O Aura foi desenvolvido para otimizar o fluxo de atendimento em saúde pública, realizando uma triagem inicial automatizada através do WhatsApp. O sistema classifica os casos por gravidade e encaminha os pacientes para a unidade de saúde mais próxima e adequada.

### Características Principais

- 🗣️ **Processamento de Linguagem Natural**: Compreende mensagens mesmo com erros ortográficos, gírias e abreviações
- 🎤 **Transcrição de Áudio**: Aceita mensagens de voz, transcrevendo-as automaticamente para texto
- 🚦 **Classificação de Gravidade**: Classifica casos em três níveis:
  - 🟢 **VERDE**: Casos leves
  - 🟠 **LARANJA**: Casos moderados
  - 🔴 **VERMELHO**: Casos graves
- 📍 **Geolocalização**: Identifica automaticamente o serviço de saúde mais próximo
- 🔒 **Privacidade**: Não coleta dados pessoais sensíveis, apenas telefone e ID da conversa

## 🏗️ Arquitetura

### Tecnologias Utilizadas

- **IA**: OpenAI Assistants API (GPT)
- **Transcrição de Áudio**: OpenAI Whisper
- **Banco de Dados**: Supabase (PostgreSQL)
- **Orquestração**: n8n (workflow automation)
- **Mensageria**: Evolution API (WhatsApp)

### Fluxo de Funcionamento

```
Usuário envia mensagem → Webhook recebe → Verifica/Cria usuário → 
Transcreve áudio (se necessário) → Envia para OpenAI Assistant → 
IA classifica gravidade → Solicita localização → 
Busca serviço de saúde adequado → Envia resposta ao usuário
```

## 🚀 Como Executar

### Pré-requisitos

- Conta no Supabase
- Chave da API OpenAI
- Instância do n8n
- Instância da Evolution API (WhatsApp)

### Configuração

1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/aura.git
cd aura
```

2. Configure o banco de dados Supabase
   - Crie uma tabela `users` com os campos:
     - `id` (uuid, primary key)
     - `cell_number` (text)
     - `thread_id` (text)

3. Importe o workflow para o n8n
   - Acesse seu n8n
   - Importe o arquivo `AI4GOOD___BOT.json`
   - Configure as credenciais:
     - OpenAI API
     - Supabase API
     - Evolution API

4. Configure o webhook da Evolution API apontando para o endpoint do n8n

5. Atualize o ID do Assistant da OpenAI no workflow

## 🔐 Privacidade e Segurança

O Aura foi desenvolvido com foco em privacidade:

- Não solicita nome, CPF, ou outros dados pessoais identificáveis
- Armazena apenas:
  - Número de telefone (para manter a sessão)
  - Thread ID (para histórico da conversa)
- Todas as conversas são processadas de forma segura através de APIs criptografadas

## 📊 Casos de Uso

### Exemplo 1: Caso Grave
**Entrada**: "Estou com uma dor forte no peito e falta de ar"
**Classificação**: 🔴 VERMELHO
**Encaminhamento**: Hospital mais próximo

### Exemplo 2: Caso Leve
**Entrada**: "Tô com uma dor nas costas de leve"
**Classificação**: 🟢 VERDE
**Encaminhamento**: UBS mais próxima

## 🤝 Contribuindo

Este é um projeto **open source**! Contribuições são bem-vindas para melhorar e evoluir a solução de forma colaborativa.

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## 👥 Autores

- **Fernanda Barma Leitzke** - Mente criativa e porta-voz da ideia
- **Leticia D'Ordaz Lhano Santos** - Mente estratégica e pesquisadora
- **Matheus Ribeiro Adorno Silva** - Desenvolvimento e Arquitetura

## 🙏 Agradecimentos

Projeto desenvolvido para otimizar o acesso à saúde pública através da tecnologia e inteligência artificial.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório!
