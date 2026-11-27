# Teste de ataque de dicionário via SSH com Medusa em Ambiente Ubuntu
Atividade prática desenvolvida pela plataforma da DIO com o objetivo de simular um ataque de intrusão de forma ética em um ambiente controlado, para ver os possiveis riscos quando se utiliza credenciais fracas em serviço de acesso remoto (SSH).

---

## Explicação Rapida de Brute-Force

**Força bruta:** Testa todas as combinações matemáticas possiveis utilizando letras, numeros e caracteres especiais, é muito demorado para senhas longas

**Ataque de Dicionário:** Utiliza uma lista prévia de nome de usuários e senhas comuns, é muito mais rápido porque as pessoas costumam a utilizar senhas comuns 

---

## Cenário
**Alvo:** Maquina Virtual / host com Ubuntu desktop

**Serviço Auditado:** SSH (Porta padrão 22)

**Conta Alvo:** Usuário de departamanto (`financeiro`)

**Objetivo:** Demonstrar como se pode invadir um sistema e obter informações conficendiciais com uma credencial fraca utilizando o Medusa

---

## Ferramentas Utilizadas

**Sistema Operacional do Alvo:** Ubuntu

**Sistema Operacional Atacante:** Kali Linux

**Ferramenta de Ataque:** Medusa


**Serviço Utilizado:** OpenSSH Server (`sshd`)

**Wodlist:** Dicionário de senhas e usuários comuns

---

## Passo a Passo da Execução

### 1. Preparação do Ambiente no Unbuntu
Configurando o Usuário e criando o repositório confidencial

```bash
#Criação do usuário do departamento financeiro
sudo adduser isa_financeiro

#Criação do repositório confidencial

sudo su - isa_financeiro
mkdir relatorios
cd relatorios
cat << 'EOF' > relatorios/lucro_anual.txt
========================================
RELATÓRIO CONFIDENCIAL - DIRETORIA
Lucro Líquido Q3/Q4: R$ 1.450.000,00
Status: Aprovado
========================================
EOF

exit

```
---

### 2. Execução do Teste

**Criação da Wordlist**

Aqui criamos o nosso dicionário utilizando o Kali-Linux 

![Criando Wordlist](Wordlist.jpeg)


**Executando o comando no Medusa**

Aqui o medusa foi configurado para testar as senhas e usuário contra o serviço remoto SSH do Ubuntu

```bash
medusa -h 192.168.56.104 -U users.txt -P senhas.txt -M ssh -t 4
```
**parâmetros utilizados**
> - `-h` IP da máquina alvo
> - `-U` Nome do usário a ser testado
> - `-P` Senha do usuário a ser testado
> - `-M` Módulo do serviço
> - `ssh` Protocolo SSH


![Execução do Medusa](Account_Found.jpeg)

---

### 3. Pós Exploração (Acesso Remoto via SSH)

Após ter a credencial obtida, podemos navegar pela conta do usuário e procurar por repositórios com informçaões confidencias!
```bash
#Logando com a credencial encontrada
ssh isa_financeiro@192.168.56.104

#Navegação e vizualização de dados confidenciais!

cd relatorios
cat relatorio_mensal.txt
```
![Pós Exploração](Pos_exploracao.jpeg)

## Análise de Risco

1. **Compromentimento de Conta:**  O sistema financeiro lida com dados confidenciais e conformidade **LGP** o vazamento desses dados pode comprometer tanto a empresa como os seus clientes tendo seus dados expostos e vendidos para o mercado negro de dados e até levar a espionagem industrial.

2. **Ausência de Restrições:** Serviços SSH sem controle de tentativas permitem que o atacante posssa utilizar várias tentativas de invasão por ataque de força bruta.

---

## Medidas de Defesa

1.**Desabilitar Login por Senha:**
   Configurar autenticação exclusiva via chaves públicas no `/etc/ssh/sshd_config`:
   ```text
   PasswordAuthentication no
   PubkeyAuthentication yes
   ```

2. **Implementar Bloqueio com Fail2ban:**
   Instalar e configurar o Fail2ban para monitorar o log do SSH (`/var/log/auth.log`) e banir temporariamente IPs após 3 a 5 tentativas falhas.

3. **Alterar a Porta Padrão (22):**
   Reduz o ruído de scanners automáticos da internet (embora não substitua uma autenticação forte).

---

## Reflexão Ética

> "O mundo da cybersegurança é mais vunerável do que parece, pois não existe sistemas 100% seguro, alguma brecha tem! Como hacker ético tenho que desenvolver métodos e práticas para preservar informações, para manter a confidencialidade, integridade e disponibilidade dessas informações sem comprometer danos a empresas e a clientes, sendo uma hacker ético e tendo a ciência de tecnologias de invasão devo usa-las somente para o bem sem prejudicar o próximo expondo suas informações ou segredos. Afinal nem toda informção tem que estar em minhas mãos!"

---

## 👨‍💻 Autor
- **Gabriel Camargo**
- GitHub: [@GabrielCamargocoder](https://github.com/GabrielCamargocoder)








