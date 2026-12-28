### Comparação das auditorias de segurança com Lynis

A auditoria inicial do servidor apresentou Hardening Index de 59 pontos, enquanto a auditoria final apresentou 63 pontos, representando um aumento de 4 pontos após a aplicação das medidas de hardening.

Entre as melhorias realizadas estão a criação de um usuário administrativo separado da conta root, a configuração da autenticação SSH por chave pública, a desativação do login root e da autenticação SSH por senha, a configuração do firewall UFW, a implementação do Fail2ban e a habilitação das atualizações automáticas de segurança.

Apesar da evolução, a auditoria final ainda identificou recomendações pendentes e um aviso relacionado à presença de pacotes vulneráveis. Isso demonstra que o hardening é um processo contínuo, que exige monitoramento, atualização e revisão periódica das configurações.

O aumento do índice indica uma evolução nas verificações de segurança realizadas pelo Lynis, mas não significa que o servidor esteja completamente protegido contra ameaças.
