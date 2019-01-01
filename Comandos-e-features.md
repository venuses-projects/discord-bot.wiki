## Gerenciando o servidor

### Log de novos usuários

Quando um novo usuário for convidado e iniciado em seu servidor, o Bot irá logar informando que um novo usuário está presente no servidor. E irá enviar ao novo usuário uma mensagem via DM, com as boas-vindas ao servidor.

### Log de quando um usuário for removido ou sair do servidor

Quando um usuário for removido ou sair do servidor, o Bot irá logar informando o usuário que saiu do servidor no canal de texto configurado. O Bot não enviará DM ao usuário desconectado do servidor.

## Música

Permitir que o usuário reproduza vídeos e músicas do YouTube junto de seus amigos em canal de voz do Discord.

### Comando: +play 

Este comando recebe um link de um vídeo do youtube como parâmetro e permitir com que o Bot se conecte a um canal de voz e reproduza o áudio do vídeo.

* Exemplo de utilizaçao: `+play https://youtu.be/NLZRYQMLDW4`

> Enquanto um vídeo é reproduzido, é possível utilizar o comando +play novamente, inserindo um novo vídeo na fila para ser próximo a tocar.

### Comando: +queue

Exibe a fila de próximos vídeos a serem reproduzidos pelo Bot. Caso a fila seja muito extensa, com mais de 10 vídeos, o Bot irá exibir apenas 10 por vez, separando a visualização da fila em páginas. Assim, a primeira página mostrará os vídeos de 1 a 10, a segunda página mostrará de 10 a 20 e assim por diante.

* Exemplo de utilização: `+queue 1` (Mostrará a página 1).

> O parâmetro de página não é obrigatório, caso nenhum parâmetro seja passado no comando, por padrão o Bot mostrará a primeira página 

### Comando: +remove

Este comando recebe o índice de um vídeo da fila para removê-lo da fila.

* Exemplo de utilização: `+remove 3`

## Playlists Customizáveis

## Consumindo APIs

## Extras

