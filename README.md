# Bot de Atendimento e Vendas - Discord

Este é um bot para Discord que gerencia tickets de atendimento e vendas de pacotes via PIX.

## Funcionalidades

- **Painel de Atendimento:** Botões para abrir tickets de Compra e Suporte.
- **Sistema de Compras:** Seleção de pacotes (Básico e Premium), geração de códigos PIX pré-definidos, confirmação via comprovante.
- **Controle de Tickets:** Conclusão de tickets por admins, transcrições automáticas.
- **Logs:** Registros de compras e tickets em canais específicos.

## Pré-requisitos

- Python 3.8 ou superior
- Conta no Discord com permissões para criar bots
- Token do bot do Discord

## Instalação

1. Clone ou baixe este repositório.
2. Instale as dependências:
   ```
   pip install discord.py
   ```
3. Configure as variáveis de ambiente (veja abaixo).

## Configuração

### Variáveis de Ambiente

Configure as seguintes variáveis de ambiente no seu sistema ou em um arquivo `.env`:

- `DISCORD_TOKEN`: Token do seu bot do Discord.
- `LOG_CHANNEL_ID`: ID do canal para logs de tickets (padrão: 1461184588159254720).
- `ALLOWED_ROLE_IDS`: IDs dos cargos autorizados para concluir tickets, separados por vírgula (ex: 1460882840018358417).

### IDs do Servidor e Canais

No código, ajuste:
- `GUILD_ID`: ID do seu servidor Discord.
- `CATEGORY_IDS`: IDs das categorias para "Compra" e "Suporte".
- `PURCHASES_LOG_CHANNEL_ID`: ID do canal para logs de compras.

## Como Usar

1. Execute o bot:
   ```
   python bot.py
   ```
2. No servidor, use o comando `!painel` para criar o painel de atendimento.
3. Usuários podem clicar em "Comprar" para iniciar uma compra ou "Suporte" para abrir um ticket.
4. Para compras: Selecione o pacote, copie o PIX, pague e envie a print do comprovante.
5. Admins podem concluir tickets clicando em "Concluir".

## Estrutura dos Arquivos

- `bot.py`: Código principal do bot.

## Suporte

Para dúvidas ou problemas, abra um ticket no bot ou entre em contato com o desenvolvedor.

## Licença

Este projeto é de uso pessoal. Não redistribua sem permissão.