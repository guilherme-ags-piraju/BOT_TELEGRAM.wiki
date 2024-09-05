# Painel Telegram V6
O **Painel Telegram V6** é uma aplicação GUI desenvolvida em Python utilizando o Tkinter e a biblioteca python-telegram-bot para interagir com bots do Telegram. O painel permite o envio de mensagens, fotos e documentos para chats do Telegram, além de possibilitar o agendamento de mensagens e a visualização da última mensagem recebida.

## Funcionalidades
Enviar Mensagem: Envia uma mensagem para o chat especificado.

Exibir Última Mensagem: Mostra a última mensagem recebida no chat especificado.

Agendar Mensagem: Permite agendar uma mensagem para ser enviada em um horário específico.

Enviar Foto: Permite o envio de uma foto para o chat.

Enviar Documento: Permite o envio de um documento para o chat.

Exibir Chat ID: Mostra o Chat ID atual usado no painel.

Barra de Progresso: Exibe uma barra de progresso durante a execução de ações.

## Requisitos
Python 3.7 ou superior

Bibliotecas Python: _tkinter_, _telegram_, _Pillow_, _asyncio_

## Instalação
**Clone o repositório:**

`git clone https://github.com/seu_usuario/telegram-bot-panel.git`

**Navegue até o diretório do projeto:**

`cd telegram-bot-panel`

**Instale as dependências:**

`pip install python-telegram-bot pillow`

**Substitua o token do bot no arquivo _main()_ com o seu próprio token do bot do Telegram:**

`bot_token = 'SEU_TOKEN_AQUI'`

**Execute o script:**

`python telegram_bot_panel.py`


## Uso
Inicie a aplicação. A interface gráfica será exibida.

Insira a mensagem desejada na entrada de texto.

Utilize os botões disponíveis para enviar mensagens, fotos ou documentos.

Para agendar uma mensagem, insira a hora e minuto no formato _HH:MM_.

Utilize a barra de progresso para monitorar a execução das ações.

## Contribuição
Se você deseja contribuir para o projeto, sinta-se à vontade para abrir uma issue ou enviar um pull request.

## Contato
Desenvolvido por Guilherme Augusto.