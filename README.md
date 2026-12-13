# 🛡️ Simulação de Ataques de Força Bruta com Medusa e Kali Linux

> **Aviso Legal e Ético:** Este projeto foi desenvolvido exclusivamente para fins educacionais e de auditoria de segurança em um ambiente de laboratório isolado e controlado (máquinas virtuais locais). Nunca execute testes de intrusão ou ataques de força bruta contra sistemas ou redes sem autorização prévia e explícita.

---

## 📋 Sobre o Projeto

Este repositório documenta a implementação prática de cenários de **ataque de força bruta (Brute Force)** e **Password Spraying** utilizando a ferramenta **Medusa** no **Kali Linux**, tendo como alvo serviços vulneráveis hospedados no **Metasploitable 2** (incluindo o **DVWA - Damn Vulnerable Web Application**).

O objetivo é compreender o funcionamento desses vetores de ataque em diferentes protocolos de rede e aplicações web, validar o impacto da ausência de controles de autenticação e propor contramedidas defensivas aplicáveis em ambientes corporativos.

---

## 🏗️ Arquitetura do Laboratório

O ambiente foi configurado em rede isolada (**Host-Only** / rede interna) para garantir que todo o tráfego gerado permaneça restrito às máquinas virtuais de teste:

| Componente | Sistema / Ferramenta | Função no Laboratório | Exemplo de IP |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Reconhecimento, enumeração e execução dos ataques com Medusa | `192.168.56.101` |
| **Alvo** | Metasploitable 2 | Hospedagem de serviços vulneráveis (FTP, SMB, HTTP/DVWA) | `192.168.56.102` |
| **Rede** | VirtualBox Host-Only (`vboxnet0`) | Comunicação isolada entre as VMs sem exposição externa | `192.168.56.0/24` |

---

## 🔍 Etapa 1: Reconhecimento e Enumeração

Antes de iniciar qualquer tentativa de autenticação, foi realizado o mapeamento de portas e serviços ativos no alvo utilizando o **Nmap**:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
```

### Resultados identificados:
* **Porta 21/tcp (FTP):** `vsftpd 2.3.4`
* **Porta 80/tcp (HTTP):** `Apache httpd 2.2.8` (hospedando o **DVWA**)
* **Portas 139/445/tcp (SMB):** `Samba smbd 3.X - 4.X`

Para confirmar os módulos suportados pelo **Medusa** no Kali Linux, utilizou-se:

```bash
medusa -d
```

---

## ⚔️ Etapa 2: Execução dos Cenários de Ataque

### Cenário 1: Força Bruta no Serviço FTP

Neste cenário, testamos combinações de usuários e senhas definidas nas wordlists locais (`wordlists/users.txt` e `wordlists/passwords.txt`) contra o servidor FTP do Metasploitable 2.

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4 -f
```

**Parâmetros utilizados:**
* `-h`: Endereço IP do host alvo.
* `-U`: Caminho para a wordlist de nomes de usuário.
* `-P`: Caminho para a wordlist de senhas.
* `-M ftp`: Módulo correspondente ao protocolo FTP.
* `-t 4`: Número de threads simultâneas para acelerar os testes sem derrubar o serviço.
* `-f`: Interrompe a execução assim que a primeira credencial válida for encontrada.

**Validação do acesso:**
Após o Medusa identificar a credencial válida (`msfadmin:msfadmin`), o acesso foi validado manualmente via cliente FTP:

```bash
ftp 192.168.56.102
```

---

### Cenário 2: Automação de Tentativas em Formulário Web (DVWA)

Com o **DVWA** configurado no nível de segurança **Low**, analisou-se o formulário de autenticação (`/dvwa/login.php`) para mapear os parâmetros enviados na requisição HTTP `POST` (`username`, `password` e `Login`) e a mensagem de resposta para falha de autenticação (`Login failed`).

```bash
medusa -h 192.168.56.102 \
  -U wordlists/users.txt \
  -P wordlists/passwords.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php" \
  -m DENY-SIGNAL:"Login failed" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -t 4
```

**Parâmetros específicos do módulo `web-form`:**
* `FORM`: Caminho relativo da página de login na aplicação web.
* `DENY-SIGNAL`: String presente na resposta HTTP que indica falha na autenticação.
* `FORM-DATA`: Estrutura dos campos enviados no corpo da requisição `POST`.

**Validação do acesso:**
Com as credenciais obtidas (`admin:password`), foi realizado o login via navegador na interface do DVWA, confirmando acesso ao painel autenticado.

---

### Cenário 3: Enumeração de Usuários e Password Spraying em SMB

Em ambientes corporativos, testar várias senhas para um único usuário rapidamente causa bloqueio de conta (*Account Lockout*). Para contornar esse comportamento, aplicou-se a técnica de **Password Spraying** — testando uma única senha comum contra uma lista de usuários enumerados.

#### 3.1. Enumeração de usuários SMB com `enum4linux` / Nmap:
```bash
enum4linux -U 192.168.56.102
```

#### 3.2. Execução do Password Spraying com Medusa:
```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -p msfadmin -M smbnt -t 2
```

**Parâmetros utilizados:**
* `-U wordlists/users.txt`: Lista de usuários identificados na enumeração.
* `-p msfadmin`: Senha única testada contra todos os usuários da lista.
* `-M smbnt`: Módulo do Medusa para autenticação SMB/NTLM.

**Validação do acesso:**
A validação do acesso aos compartilhamentos foi realizada com o utilitário `smbclient`:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

---

## 📊 Resumo dos Resultados Obtidos

| Serviço / Alvo | Porta | Módulo Medusa | Credencial Identificada | Status |
| :--- | :--- | :--- | :--- | :--- |
| **FTP (`vsftpd`)** | `21/tcp` | `ftp` | `msfadmin` : `msfadmin` | ✅ Validado |
| **Web (`DVWA`)** | `80/tcp` | `web-form` | `admin` : `password` | ✅ Validado |
| **SMB (`Samba`)** | `445/tcp` | `smbnt` | `msfadmin` : `msfadmin` | ✅ Validado |

---

## 🛡️ Recomendações de Mitigação e Hardening

Os testes demonstraram como serviços expostos sem limites de tentativas ou políticas rígidas de senhas podem ser comprometidos em poucos segundos. Abaixo estão as principais medidas de mitigação recomendadas:

1. **Bloqueio e Limitação de Tentativas (Rate Limiting & Account Lockout):**
   * Implementar ferramentas como **Fail2Ban** no Linux para bloquear automaticamente IPs após múltiplas falhas de autenticação em serviços como FTP, SSH e HTTP.
   * Configurar políticas de *Account Lockout* no Active Directory / Samba com tempo de espera progressivo.

2. **Políticas de Senhas Fortes e Eliminação de Credenciais Padrão:**
   * Exigir senhas longas e complexas (mínimo de 12–14 caracteres), proibindo senhas previsíveis ou presentes em dicionários conhecidos.
   * Alterar imediatamente credenciais padrão de instalação (`admin:password`, `msfadmin:msfadmin`).

3. **Autenticação Multifator (MFA):**
   * Habilitar **MFA/2FA** em aplicações web, VPNs e acessos administrativos, neutralizando o impacto mesmo que uma senha seja descoberta.

4. **Proteção Específica para Aplicações Web:**
   * Utilizar mecanismos de **CAPTCHA** após tentativas falhas consecutivas.
   * Aplicar **WAF (Web Application Firewall)** para detectar e mitigar padrões automatizados de enumeração e força bruta.

5. **Segmentação de Rede e Desativação de Serviços Legados:**
   * Substituir protocolos inseguros sem criptografia (como **FTP** puro) por **SFTP** ou **FTPS**.
   * Restringir o acesso ao **SMB** apenas às sub-redes internas estritamente necessárias por meio de regras de firewall e desabilitar a enumeração anônima (`restrict anonymous = 2` no Samba).

---

## 📸 Evidências (Capturas de Tela)

> *Adicione as capturas de tela da sua execução na pasta `/images` e referencie-as abaixo:*

* `images/01-nmap-scan.png` — Descoberta de portas e serviços no Metasploitable 2.
* `images/02-medusa-ftp.png` — Execução e descoberta de credencial no serviço FTP.
* `images/03-medusa-dvwa.png` — Ataque automatizado ao formulário de login do DVWA.
* `images/04-medusa-smb.png` — Password spraying no protocolo SMB e validação via `smbclient`.

---

## 📚 Referências

* [Kali Linux Documentation](https://www.kali.org/docs/)
* [Medusa Parallel Network Login Auditor](https://github.com/jmk-foofus/medusa)
* [OWASP – Blocking Brute Force Attacks](https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks)
* [DVWA – Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
