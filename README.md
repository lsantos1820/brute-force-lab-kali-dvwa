# 🔐 Brute Force Lab Kali DVWA

# 🔐 Authentication Security Assessment Lab
### Brute Force Simulation using Kali Linux, Medusa, and DVWA

---

## 📌 Executive Summary

This project presents a controlled authentication security assessment conducted in a lab environment using intentionally vulnerable systems.

The objective was to simulate brute force attack scenarios against multiple services, validate unauthorized access, and analyze the security weaknesses that enable such attacks.

The lab demonstrates both offensive techniques (attack execution) and defensive insights (mitigation strategies) aligned with real-world cybersecurity practices.

---

## 🎯 Scope & Objectives

The assessment focused on:

- Evaluating authentication mechanisms exposed via network services  
- Simulating brute force attacks against FTP and web applications  
- Validating access using compromised credentials  
- Analyzing system weaknesses and misconfigurations  
- Providing actionable mitigation strategies  

---

## 🏗️ Lab Architecture

Attacker: Kali Linux → 192.168.x.x
Target: Metasploitable2 → 192.168.x.x

Environment:

VirtualBox
Host-Only Network (Isolated)
No external exposure


---

## 🛠️ Tooling

| Category         | Tools                          |
|----------------|--------------------------------|
| Reconnaissance | Nmap                           |
| Brute Force    | Medusa, Hydra                  |
| Web Testing    | cURL                           |
| Target Systems | DVWA, MResult
Valid credentials identified: msfadmin / msfadmin
Successful unauthorized access to FTP service
📂 Post-Exploitation Findings
Directory enumeration
Exposure of application files
Download of legacy web applications (TikiWiki)
🚨 Risk Identified
Use of outdated software versions
Potential exposure to known vulnerabilities (CVE-based exploitation)
🌐 Attack Scenario 2 — Web Authentication (DVWA)
Context

The DVWA application was configured with:

Security Level: LOW
No protection against brute force attempts
🔎 Request Analysis

Identified parameters:

username
password
Login

Method: GET

🧪 Authentication Validation (HTTP Replay)
✅ Successful Authentication

        curl -i 'http://TARGET_IP/dvwa/vulnerabilities/brute/?username=admin&password=password&Login=Login' \
-H 'Cookie: security=low; PHPSESSID=SESSION_ID'

Indicator: Welcome to the password protected area admin

❌ Failed Authentication

curl -i 'http://TARGET_IP/dvwa/vulnerabilities/brute/?username=admin&password=invalid&Login=Login' \
-H 'Cookie: security=low; PHPSESSID=SESSION_ID'

Indicator: Username and/or password incorrect.

🧠 Security Analysis
Key Findings
Weak/default credentials
Absence of brute force protection
Lack of session validation controls
Exposure of sensitive services (FTP)
Use of outdated applications

⚠️ Risk Impact
Unauthorized access to systems
Data exposure and exfiltration
Increased attack surface
Potential lateral movement

🛡️ Mitigation Recommendations

🔐 Authentication Hardening
Enforce strong password policies
Implement Multi-Factor Authentication (MFA)

🚪 Access Control
Apply account lockout policies
Implement rate limiting

🌐 Application Security

Deploy CAPTCHA mechanisms
Use secure authentication flows (POST + CSRF protection)

🏗️ Infrastructure Security
Replace FTP with SFTP/FTPS
Disable unnecessary services

📊 Monitoring & Detection
Centralize logs and monitor authentication attempts
Use SIEM solutions such as Microsoft Sentinel

🔁 Attack Lifecycle

Recon → Enumeration → Credential Attack → Access → Post-Exploitation → Validation

## 🧠 Key Takeaways

- Brute force attacks remain effective against weak authentication  
- Session handling is critical in web security  
- Tool limitations require manual validation (e.g., HTTP replay)  
- Defense-in-depth is essential to mitigate simple attack vectors  

---

## ⚠️ Security & Ethics Disclaimer

This project was conducted in a controlled lab environment using intentionally vulnerable systems.

No real systems or unauthorized targets were involved.

All techniques demonstrated are strictly for:

- Educational purposes  
- Ethical cybersecurity practice  
- Authorized testing environments  

---

## 👨‍💻 Author

**Leonardo Silveira dos Santos**  
Cybersecurity | Cloud Security | Blue Team

---

🔐 Laboratório de Força Bruta Kali + DVWA

🔐 Avaliação de Segurança de Autenticação

Simulação de ataque de força bruta usando Kali Linux, Medusa e DVWA

------------------------------------------------------------------------

📌 Resumo Executivo

Este projeto apresenta uma avaliação controlada de segurança de
autenticação conduzida em um ambiente de laboratório utilizando sistemas
intencionalmente vulneráveis.

O objetivo foi simular cenários de ataque de força bruta contra
múltiplos serviços, validar acessos não autorizados e analisar as
fragilidades de segurança que permitem tais ataques.

O laboratório demonstra tanto técnicas ofensivas (execução de ataques)
quanto insights defensivos (estratégias de mitigação), alinhados com
práticas reais de cibersegurança.

------------------------------------------------------------------------

🎯 Escopo e Objetivos

-   Avaliar mecanismos de autenticação expostos em serviços de rede
-   Simular ataques de força bruta contra FTP e aplicações web
-   Validar acesso com credenciais comprometidas
-   Analisar falhas de configuração e vulnerabilidades
-   Propor estratégias de mitigação

------------------------------------------------------------------------

🏗️ Arquitetura do Laboratório

Atacante: Kali Linux → 192.168.x.x
Alvo: Metasploitable2 → 192.168.x.x

Ambiente: - VirtualBox
- Rede isolada (Host-Only)
- Sem exposição externa

------------------------------------------------------------------------

🛠️ Ferramentas Utilizadas

Reconhecimento: Nmap
Força Bruta: Medusa, Hydra
Teste Web: cURL
Sistemas Alvo: DVWA, Metasploitable2

------------------------------------------------------------------------

⚔️ Cenário de Ataque 1 — FTP

Resultado: Credenciais válidas encontradas: msfadmin / msfadmin
Acesso não autorizado obtido com sucesso

------------------------------------------------------------------------

📂 Pós-Exploração

-   Enumeração de diretórios
-   Exposição de arquivos
-   Download de aplicações legadas

Riscos: - Software desatualizado
- Possíveis vulnerabilidades conhecidas (CVE)

------------------------------------------------------------------------

🌐 Cenário de Ataque 2 — DVWA

Configuração: - Nível de segurança: LOW
- Sem proteção contra força bruta

------------------------------------------------------------------------

🧪 Validação de Autenticação

Sucesso: curl com credenciais válidas retornando acesso autorizado

Falha: curl com credenciais inválidas retornando erro de login

------------------------------------------------------------------------

🧠 Análise de Segurança

Principais achados: - Credenciais fracas/padrão
- Ausência de proteção contra brute force
- Falhas de controle de sessão
- Serviços expostos (FTP)
- Sistemas desatualizados

------------------------------------------------------------------------

⚠️ Impacto

-   Acesso não autorizado
-   Vazamento de dados
-   Aumento da superfície de ataque
-   Possível movimentação lateral

------------------------------------------------------------------------

🛡️ Recomendações

Autenticação: - Políticas de senha forte
- Implementação de MFA

Controle de acesso: - Bloqueio por tentativas
- Rate limiting

Aplicação: - CAPTCHA
- Uso de POST + proteção CSRF

Infraestrutura: - Substituir FTP por SFTP/FTPS
- Desativar serviços desnecessários

Monitoramento: - Centralizar logs
- Utilizar SIEM (Microsoft Sentinel)

------------------------------------------------------------------------

🔁 Ciclo do Ataque

Recon → Enumeração → Ataque → Acesso → Pós-exploração → Validação

------------------------------------------------------------------------

🧠 Principais Aprendizados

-   Ataques de força bruta ainda são eficazes
-   Controle de sessão é crítico
-   Ferramentas exigem validação manual
-   Defesa em profundidade é essencial

------------------------------------------------------------------------

⚠️ Aviso Ético

Este projeto foi realizado em ambiente controlado com sistemas
vulneráveis.

Nenhum sistema real foi afetado.

Uso exclusivo para fins: - Educacionais
- Éticos
- Ambientes autorizados

------------------------------------------------------------------------

👨‍💻 Autor

Leonardo Silveira dos Santos
Cybersecurity | Cloud Security | Blue Team
