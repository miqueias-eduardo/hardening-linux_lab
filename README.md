# Hardening de servidor Linux

Laboratório com Ubuntu 22.04 em VirtualBox e Vagrant.

## Como subir o ambiente

```bash
vagrant up
vagrant ssh
```

## Etapa 0: Estado inicial

![estado inicial](evidencias/etapa-0/01-estado-inicial.png)

![portas abertas](evidencias/etapa-0/02-portas-abertas.png)

![lynis inicial](evidencias/etapa-0/03-lynis-inicial.png)


## Etapa 1: Instalação mínima e remoção de pacotes

### Importância da utilização de instalações mínimas (Minimal/Core)

A utilização de instalações mínimas, também conhecidas como Minimal ou Core, é uma prática importante para a segurança e a eficiência de servidores.

Esse tipo de instalação busca disponibilizar somente os pacotes, serviços e ferramentas necessários para a finalidade do sistema, evitando a presença de programas desnecessários.

Entre suas principais vantagens estão:

- **Redução da superfície de ataque:** menos programas e serviços instalados representam menos componentes que podem apresentar vulnerabilidades e ser explorados por invasores.
- **Menor consumo de recursos:** a redução de softwares desnecessários contribui para economizar espaço em disco, memória e processamento.
- **Facilidade de manutenção:** um sistema com menos componentes tende a exigir menos atualizações e apresentar menos dependências para administrar.
- **Redução de riscos de segurança:** a remoção de ferramentas e serviços que não são utilizados diminui as possibilidades de exploração de vulnerabilidades e de uso indevido do sistema.

Portanto, uma instalação mínima contribui para manter o servidor mais enxuto, organizado e seguro, pois reduz a quantidade de componentes que precisam ser monitorados, atualizados e protegidos.

### Justificativa da remoção do pacote Telnet

Foi removido o pacote **Telnet**, que disponibiliza um cliente de acesso remoto legado. Essa ferramenta não era necessária à finalidade do servidor, pois o acesso administrativo remoto será realizado por meio do SSH.

O Telnet apresenta uma limitação importante de segurança: transmite informações, incluindo nomes de usuário e senhas, sem criptografia. Isso pode permitir que essas informações sejam interceptadas durante a comunicação pela rede.

Dessa forma, sua remoção reduz a quantidade de ferramentas desnecessárias instaladas no servidor e evita manter disponível um cliente de comunicação considerado inseguro para a finalidade proposta.

![remocao telnet](evidencias/etapa-1/01-remocao-telnet.png)


## Etapa 2: Usuário administrativo e SSH

![usuario adminseg](evidencias/etapa-2/01-usuario-adminseg.png)

![chave ssh](evidencias/etapa-2/02-chave-ssh.png)

![configuracao sshd](evidencias/etapa-2/03-configuracao-sshd.png)

![login por chave](evidencias/etapa-2/04-login-por-chave.png)


## Etapa 3: Firewall (UFW)

![firewall ufw](evidencias/etapa-3/01-firewall-ufw.png)


## Etapa 4: Fail2ban

![fail2ban](evidencias/etapa-4/01-fail2ban.png)


## Etapa 5: Atualizações automáticas

![atualizacoes automaticas](evidencias/etapa-5/01-atualizacoes-automaticas.png)


## Etapa 6: Menor privilégio

### Princípio do menor privilégio

Foi criado o usuário administrativo `adminseg`, pertencente ao grupo `sudo`, permitindo executar tarefas administrativas sem utilizar diretamente a conta root.

Também foi criado o diretório `/opt/diretorio-restrito`, com proprietário definido como `adminseg` por meio do comando `chown` e permissões `700` aplicadas com `chmod`.

Essas permissões garantem que somente o proprietário possa ler, modificar e acessar o conteúdo do diretório. Dessa forma, reduz-se o risco de acesso indevido, alterações não autorizadas e exposição de informações a outros usuários do sistema.

O princípio do menor privilégio consiste em conceder a cada usuário somente as permissões necessárias para realizar suas atividades.

![menor privilegio](evidencias/etapa-6/01-menor-privilegio.png)


## Etapa 7: Auditoria final

### Comparação das auditorias de segurança com Lynis

A auditoria inicial do servidor apresentou Hardening Index de 59 pontos, enquanto a auditoria final apresentou 63 pontos, representando um aumento de 4 pontos após a aplicação das medidas de hardening.

Entre as melhorias realizadas estão a criação de um usuário administrativo separado da conta root, a configuração da autenticação SSH por chave pública, a desativação do login root e da autenticação SSH por senha, a configuração do firewall UFW, a implementação do Fail2ban e a habilitação das atualizações automáticas de segurança.

Apesar da evolução, a auditoria final ainda identificou recomendações pendentes e um aviso relacionado à presença de pacotes vulneráveis. Isso demonstra que o hardening é um processo contínuo, que exige monitoramento, atualização e revisão periódica das configurações.

O aumento do índice indica uma evolução nas verificações de segurança realizadas pelo Lynis, mas não significa que o servidor esteja completamente protegido contra ameaças.

### Recomendações pendentes

| Recomendação | Importância | Implementada? |
|---|---|---|
| SSH-7408 — Desativar encaminhamentos SSH desnecessários e reforçar outras opções | Reduz funcionalidades SSH que poderiam ser exploradas indevidamente. | Parcialmente. As quatro configurações exigidas foram aplicadas, mas outras opções sugeridas ficaram pendentes. |
| ACCT-9628 — Habilitar auditd | Permite registrar eventos e atividades importantes do sistema, facilitando auditorias e investigações. | Não. |
| FINT-4350 — Instalar ferramenta de integridade de arquivos | Ajuda a identificar alterações não autorizadas em arquivos importantes. | Não. |

![lynis final](evidencias/etapa-7/01-lynis-final.png)

## Relatórios

Os logs e relatórios do Lynis e a lista de pacotes estão em [`relatorios/`](relatorios/).
