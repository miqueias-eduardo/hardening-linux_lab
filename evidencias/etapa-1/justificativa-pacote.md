### Justificativa da remoção do pacote Telnet

Foi removido o pacote **Telnet**, que disponibiliza um cliente de acesso remoto legado. Essa ferramenta não era necessária à finalidade do servidor, pois o acesso administrativo remoto será realizado por meio do SSH.

O Telnet apresenta uma limitação importante de segurança: transmite informações, incluindo nomes de usuário e senhas, sem criptografia. Isso pode permitir que essas informações sejam interceptadas durante a comunicação pela rede.

Dessa forma, sua remoção reduz a quantidade de ferramentas desnecessárias instaladas no servidor e evita manter disponível um cliente de comunicação considerado inseguro para a finalidade proposta.
