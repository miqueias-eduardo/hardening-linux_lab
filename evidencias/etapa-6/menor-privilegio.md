### Princípio do menor privilégio

Foi criado o usuário administrativo `adminseg`, pertencente ao grupo `sudo`, permitindo executar tarefas administrativas sem utilizar diretamente a conta root.

Também foi criado o diretório `/opt/diretorio-restrito`, com proprietário definido como `adminseg` por meio do comando `chown` e permissões `700` aplicadas com `chmod`.

Essas permissões garantem que somente o proprietário possa ler, modificar e acessar o conteúdo do diretório. Dessa forma, reduz-se o risco de acesso indevido, alterações não autorizadas e exposição de informações a outros usuários do sistema.

O princípio do menor privilégio consiste em conceder a cada usuário somente as permissões necessárias para realizar suas atividades.
