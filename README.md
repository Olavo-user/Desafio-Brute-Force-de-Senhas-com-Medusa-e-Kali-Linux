# Desafio-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux

Laboratório de Segurança: Testes de Força Bruta com Kali Linux e Medusa
Descrição do Projeto

Este projeto tem como objetivo a criação de um ambiente controlado de testes de segurança utilizando Kali Linux, a ferramenta Medusa e máquinas vulneráveis como Metasploitable 2 e DVWA (Damn Vulnerable Web Application).

O foco principal é simular cenários de ataques de força bruta em serviços como FTP, SMB e autenticação web, com o objetivo de compreender vulnerabilidades comuns e propor medidas de mitigação.

Todo o ambiente foi utilizado exclusivamente para fins educacionais em laboratório isolado.

Objetivos de Aprendizagem
Entender o funcionamento de ataques de força bruta em diferentes serviços.
Utilizar ferramentas de auditoria de segurança em ambiente controlado.
Simular cenários reais de exploração de credenciais fracas.
Documentar testes técnicos de forma clara e estruturada.
Desenvolver visão crítica sobre segurança e mitigação de falhas.
Tecnologias e Ferramentas Utilizadas
Kali Linux
Metasploitable 2
DVWA (Damn Vulnerable Web Application)
Medusa (ferramenta de teste de autenticação)
VirtualBox
Serviços testados: FTP, SMB e autenticação web
Estrutura do Ambiente

O laboratório foi montado com as seguintes características:

Duas máquinas virtuais:
Kali Linux → máquina atacante (auditoria)
Metasploitable 2 / DVWA → máquina alvo (vulnerável)
Rede configurada em modo Host-Only, garantindo isolamento da rede externa
Comunicação direta entre atacante e alvo dentro do ambiente virtual
Metodologia dos Testes

Os testes foram conduzidos de forma controlada seguindo os seguintes cenários:

1. Teste em serviço FTP
Verificação de autenticação com credenciais fracas
Simulação de tentativas automatizadas de login
2. Teste em aplicação web (DVWA)
Avaliação de formulários de login com baixa segurança
Simulação de tentativas repetidas de autenticação
3. Teste em SMB
Simulação de ataque de password spraying
Enumeração básica de usuários no ambiente
Resultados Observados

Durante os testes, foi possível identificar:

Existência de credenciais fracas ou previsíveis
Falta de limitação de tentativas de login
Ausência de mecanismos de bloqueio por múltiplas falhas
Serviços expostos sem proteção adicional
Recomendações de Mitigação

Com base nos testes realizados, recomenda-se:

Implementação de políticas de senha forte (complexidade e expiração)
Bloqueio de contas após múltiplas tentativas falhas
Uso de autenticação multifator (MFA)
Monitoramento de logs de autenticação
Restrição de acesso a serviços sensíveis (FTP/SMB)
Desativação de serviços não utilizados
Aprendizados

Este projeto reforça a importância de:

Segurança por padrão em sistemas e serviços
Controle de autenticação e políticas de acesso
Testes de intrusão como ferramenta preventiva
Documentação como parte essencial da segurança da informação
📁 Estrutura do Repositório
📦 projeto-seguranca-bruteforce
 ┣ 📜 README.md
 ┣ 📂 evidencias
 ┣ 📂 relatorios
 ┣ 📂 wordlists (opcional - apenas exemplos simples)
 ┗ 📂 prints-do-lab
Conclusão

Este laboratório demonstrou, de forma prática, como ataques de força bruta podem comprometer sistemas mal configurados e reforçou a importância de boas práticas de segurança.
