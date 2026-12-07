# Entendendo Ransomware e Keylogger - Estudo Teórico e Defensivo

## 1. Objetivo do projeto

Este projeto é um estudo teórico e defensivo sobre dois tipos de malware apresentados no curso: Ransomware e Keylogger.

O objetivo não é criar um malware funcional, e sim entender:
- Como essas ameaças funcionam na teoria
- Por que os exemplos feitos em aula são facilmente bloqueados
- Como o Blue Team detecta esse tipo de comportamento
- Como se prevenir no mundo real

## 2. Ambiente de estudo

Os testes de conceito foram feitos em ambiente controlado, dentro de um container Linux isolado, sem arquivos reais e sem acesso a dados pessoais.

Nesse ambiente foram criados manualmente apenas arquivos de teste para observação:
- `arquivo1.txt`
- `arquivo2.txt`
- `arquivo3.txt`

Foi feita também uma linha de base com `ls -l`, para observar tamanho, data e extensão dos arquivos antes de qualquer alteração.

## 3. Ransomware - Como funciona na teoria

O fluxo teórico do ransomware é o seguinte:

1. O programa é executado pela vítima
2. Ele procura arquivos em uma pasta alvo
3. Ele cifra esses arquivos, tornando o conteúdo ilegível
4. Ele altera a extensão dos arquivos
5. Ele deixa um arquivo de mensagem de "resgate"
6. Ele pede pagamento para entregar a chave de descriptografia

Na teoria, sem a chave, a vítima não consegue recuperar os arquivos. Por isso o ransomware é tão perigoso: ele não rouba o arquivo, ele sequestra o acesso a ele.

### Prova de Conceito (PoC)

O exemplo apresentado em aula funciona como **Prova de Conceito (PoC)**.

Ou seja, ele serve para demonstrar o conceito de como a cifragem funciona, mas não foi feito para funcionar como um ataque real.

## 4. Keylogger - Como funciona na teoria

O fluxo teórico do keylogger é o seguinte:

1. O programa fica rodando em segundo plano
2. Ele escuta tudo que é digitado no teclado
3. Ele salva essas teclas em um arquivo `.txt`
4. Em uma versão mais furtiva, ele tenta se esconder, iniciar junto com o sistema e enviar esse arquivo automaticamente por e-mail

O perigo do keylogger é que ele pode capturar senhas, e-mails, dados bancários e conversas, sem a vítima perceber.

## 5. Por que o exemplo da aula é facilmente bloqueado?

Durante os estudos, ficou claro que o exemplo feito em Python, apesar de didático, **não seria viável para o usuário comum e nem para empresas**. Os motivos são:

### 5.1. Dependência do Python no 【entity-Windows¦canonical_name=Windows】

O exemplo foi feito em Python e testado em ambiente onde o Python já estava instalado.

O usuário comum no 【entity-Windows¦canonical_name=Windows】 **não tem Python instalado**. Sem o Python, o script simplesmente não roda.

Em um ataque real, o invasor não pode depender que a vítima já tenha Python, bibliotecas e dependências instaladas. Por isso, malwares reais normalmente são compilados e empacotados de outra forma.

Isso já inviabiliza o exemplo como ataque real.

### 5.2. Antivírus bloqueia fácil

Até o exemplo da professora foi bloqueado pelo antivírus durante a aula.

Isso acontece porque o comportamento é muito óbvio para a defesa:
- Um programa em Python começando a cifrar vários arquivos de uma vez
- Vários arquivos mudando de extensão ao mesmo tempo
- Criação de arquivo de resgate em várias pastas
- Um programa ficando em segundo plano gravando tudo que é digitado
- Tentativa de envio automático por e-mail

O antivírus não precisa entender o código, ele entende o comportamento. E esse comportamento já é conhecido como malicioso.

### 5.3. Conclusão sobre o exemplo

Como Prova de Conceito, o exemplo funciona muito bem para ensinar o conceito.

Como ataque real, ele não funcionaria, porque:
- Precisa de Python instalado
- Precisa das bibliotecas certas
- É facilmente detectado pelo antivírus
- Tem comportamento muito barulhento e óbvio

Isso mostra que a defesa em camadas funciona.

## 6. Como o Blue Team detecta?

### Ransomware

- Muitos arquivos mudando de tamanho, data e extensão ao mesmo tempo
- Alto uso de CPU e disco sem explicação
- Criação de arquivos de resgate em várias pastas
- Processo desconhecido escrevendo em massa
- Alerta de antivírus / EDR

### Keylogger

- Processo desconhecido rodando em segundo plano
- Arquivo `.txt` crescendo sozinho
- Conexão de saída estranha, principalmente para envio de e-mail / SMTP
- Programa pedindo permissão para monitorar teclado
- Alerta de antivírus como `spyware` / `keylogger`

## 7. Defesa e prevenção

- **Backup 3-2-1 e testado:** ter cópia fora da máquina. Sem backup, o ransomware tem poder. Com backup, ele perde o poder.
- **Antivírus / EDR atualizado:** foi ele que bloqueou o exemplo da aula.
- **Firewall:** bloquear conexões de saída estranhas.
- **Não rodar como administrador no dia a dia:** limita o que um malware consegue fazer.
- **Não abrir anexo ou link suspeito:** mesmo que pareça conhecido.
- **Atualizar sistema e navegador:** fecha brechas conhecidas.
- **MFA em tudo:** principalmente no e-mail, que é a porta de entrada de muitos ataques.
- **Sandboxing:** abrir arquivo suspeito em VM / container isolado, nunca na máquina principal.
- **Conscientização do usuário:** o elo mais fraco ainda é o clique humano. Entender como o ataque funciona já é uma defesa.

## 8. O que eu aprendi

Entendi que o ransomware e o keylogger não precisam ser sofisticados para ensinar o conceito, mas para funcionar de verdade eles precisariam de outras técnicas.

Aprendi que o exemplo em Python serve como Prova de Conceito, para explicar o conceito, mas não seria viável para o usuário comum porque depende do Python instalado no Windows e é facilmente bloqueado pelo antivírus.

Aprendi também que a defesa não é só antivírus. É backup, firewall, sandboxing, atualização e principalmente não executar arquivo desconhecido.

O maior aprendizado foi: quem entende como o ataque funciona, clica menos em coisa suspeita e se defende melhor.

## 9. Aviso legal e educacional

Este projeto tem fins 100% educacionais e defensivos.

Nenhum código malicioso funcional foi criado ou distribuído. O foco é estudo, detecção e prevenção, dentro do conceito de Blue Team.
