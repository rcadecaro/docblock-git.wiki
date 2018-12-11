
## Customizar seu ambiente Git. 
Via de regra você só precisará fazer uma vez; as configurações serão mantidas entre atualizações. Mas você também poderá alterá-las a qualquer momento executando os comandos novamente.

## Sua Identidade
A primeira coisa que você deve fazer quando instalar o Git é definir o seu nome de usuário e endereço de e-mail. Isso é importante porque todos os commits no Git utilizam essas informações, e está imutavelmente anexado nos commits que você realiza:

`$ git config --global user.name "Renato Cadecaro"`

`$ git config --global user.email <user-email>`

Em alguns casos é necessário colocar essas configurações de forma local, ou seja, por projeto:

`$ git config --local user.name "Renato Cadecaro"`

`$ git config --local user.email <user-email>`

### Verificando Suas Configurações
Caso você queira verificar suas configurações, você pode utilizar o comando git config --list para listar todas as configurações que o Git encontrar naquele momento:

`$ git config --list`

As configurações podem ser armazenadas em três lugares diferentes:

### arquivo /etc/gitconfig: 
Contém valores para todos usuários do sistema e todos os seus repositórios. Se você passar a opção --system para git config, ele lerá e escreverá a partir deste arquivo especificamente.
### arquivo ~/.gitconfig: 
É específico para seu usuário. Você pode fazer o Git ler e escrever a partir deste arquivo especificamente passando a opção --global.
### arquivo de configuração no diretório git (ou seja, .git/config) 
Específico para aquele único repositório. Cada nível sobrepõem o valor do nível anterior, sendo assim valores em .git/config sobrepõem aqueles em /etc/gitconfig.
