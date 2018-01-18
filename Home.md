## Comandos Linux

### Mudar para Directório
`cd [dir]`
muda o cursor para o directorio [dir]

### Lista Directórios
`ls`
Lista os conteúdos de um directório.
**Argumentos**

| arg | desc|
|---|---|
|l | descrição de `l`|
|a | descrição de `a`|

## Exemplos de Comandos
* `sudo su`
* `sudo apt-get install supertux`
`grip` "nome do ficheiro markdown" `--user` "user da conta GIthHub" `--pass` 
"password da conta GitHub"
* `export http_proxy=http://(ip):8080
* `export https_proxy=https://(ip):8080`
* `nano .bshrc` 


## Porque o Linux é o Sistema Operativo mais seguro do mundo?

A razão por isso acontecer é porque a Arquitetura  do computador não deixa por raiz verem ficheiros que não lhe diz respeito.



### Mierarquia até chegarmos a um ficheiro:

O File system determina a forma como os dados são gravados a nível físico e lógico no disco rigido.
* Exemplos de File System:
      * FAT32
      * NTFS
      * SWAP
      * EXT3
      * EXT4


## Estrutura de directóriosem Linux

| Caminho | Descrição |
|---|---|
| `~` | home, ou raiz do utilizador |
|`/` | root ou raiz do sistema |
| `/bin` | binários/executáveis transversais ao sistema |
| `/etc` | Ficheiros de configuração de aplicações instaladas no sistema |


### O que é um file system
O File system determina como os  programas vão ser instalados nas pastas.
Exemplos de File System:
* EXT'S
* NTFS
* FAT 32

## Tipos de Ficheiros:
/Ficheiros de Janelas `/usr /lib`   `/usr /share`

/Ficheiros de hardware `/DEV`

/Ficheiros de BaseDeDados `/YAR`
 
/ficheiros de configuração `/etc`

/ficheiro de Nomes de Directorio `/opt`

**/home - é onde se localiza os ficheiros de um utilizador**

### Como criar users/grupos 


`sudo su`- para entrar na permissão de admin
`adduser (nome do user)`- para criar um utilizador

* Exemplo:
 
**trainee-VirtualBox trainee**# adduser
adduser: Only one or two names allowed.
**trainee-VirtualBox trainee** # adduser rui
Adding user `rui' ...
Adding new group `rui' (1001) ...
Adding new user `rui' (1001) with group `rui' ...
Creating home directory `/home/rui' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for rui
Enter the new value, or press ENTER for the default
	Full Name []: Rui Marrao
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []
Is the information correct? [Y/n] y

**Para entrar no user criado** `su (nome do user)`

**Para entrar na home do user** `cd /home/rita/`

**Para criar um directorio**  `mkdir (nome)`

**Para trocar um nome de um directorio** `mv (nome do directorio)  (novo nome)`

**Para criar um novo grupo** `sudo addgroup (nome)`

**Para dar premissões a um grupo de um user** `usermod (nome do user) -a -G (nome do grupo)` depois `sudo !!`

**Para colocar directorio no grupo** `chown (nome do utilizador): (grupo) (grupo)/`

**Para tirar as permissoes dos users** `sudo chmod o-r (nome do user) -R`

**Para apagar pastas/ficheiros** `rm (nome da pasta/ficheiro)`

**Para apagar grupo** `rm -R (nome da grupo)/`



