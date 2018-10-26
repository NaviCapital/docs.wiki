# Como pausar/ativar o Monitor?

- acesse o servidor usando Remote Desktop
- pressione a tecla `<super>` e busque por Task Scheduler
- dentro de Task Scheduler Library > Navi você encontra a tarefa Importa Trades
- clique direito e selecione Disable para interromper a execução
- clique direito e selecione Enable para retomar a execução

# Como adicionar ativos à Blacklist?

- acesse o servidor usando Remote Desktop
- localize a pasta `Documents/SmartBbiToAlphaTools`
- clique direito sobre o arquivo `dev.env` e selecione `Edit with Notepad++`
- adicione o ativo à lista `BLACKLIST="PETR3,LAME4"`
- salve o arquivo e feche o editor de texto

# Como atualizar o código (fazer deploy) da aplicação?

- acesse o servidor usando Remote Desktop
- abra a pasta `Documents` 
- clique direito na pasta da aplicação desejada e selecione `Git Bash Here`
- no terminal, execute o comando `git pull`
- para verificar o histórico de modificações use o comando `git log`