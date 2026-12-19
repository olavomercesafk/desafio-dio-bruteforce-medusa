# Desafio de Projeto: Simulação de Ataque de Brute Force com Medusa e Kali Linux

Este repositório documenta a execução prática de um laboratório controlado de **Ethical Hacking**, simulando a enumeração e o ataque de força bruta (*Password Spraying / Brute Force*) contra o serviço **SMB** utilizando **Kali Linux**, **Metasploitable 2** e **Medusa**.

---

## Objetivo do Laboratório
* Compreender o funcionamento de ataques automatizados baseados em dicionário (wordlists).
* Identificar falhas de configuração e políticas de senhas fracas em serviços de rede corporativos (SMB - portas 139/445).
* Validar o comprometimento de credenciais e propor medidas eficazes de mitigação.

---

## Ambiente Utilizado
* **Máquina Atacante:** Kali Linux (VirtualBox)
* **Máquina Alvo:** Metasploitable 2 (VirtualBox em rede interna/Host-Only)
* **Ferramentas:** `nmap`, `medusa`, `smbclient`

---

## Passo a Passo Executado

### 1. Reconhecimento e Enumeração SMB
Varredura inicial para confirmar as portas SMB ativas e enumerar contas válidas no sistema alvo:
```bash
nmap -p 139,445 --script=smb-enum-users <IP_DO_ALVO>
```

### 2. Criação das Wordlists
Criação das listas `usuarios.txt` e `senhas.txt` contendo credenciais comuns e padrões de fábrica:
* **usuarios.txt:** `msfadmin`, `user`, `service`, `postgres`, `root`
* **senhas.txt:** `123456`, `password`, `msfadmin`, `user`, `admin`

### 3. Ataque de Força Bruta Paralelo com Medusa
Execução do Medusa apontando para o módulo `smbnt` com 4 threads simultâneas:
```bash
medusa -h <IP_DO_ALVO> -U usuarios.txt -P senhas.txt -M smbnt -t 4
```
* **Resultado:** O Medusa identificou credenciais válidas (`msfadmin:msfadmin` e `user:user`) com status `[SUCCESS]`.

### 4. Validação de Acesso via `smbclient`
Comprovação prática do acesso aos compartilhamentos de rede utilizando a credencial comprometida:
```bash
smbclient -L //<IP_DO_ALVO> -U msfadmin
```

---

## Análise Crítica e Mitigações
* **Limitações em Interfaces Web Modernas:** Diferente de serviços de rede legados como o SMB sem proteção, aplicações web modernas utilizam tokens CSRF, CAPTCHA, rate limiting e Web Application Firewalls (WAF) que bloqueiam requisições automatizadas do Medusa e geram falsos-positivos ou bloqueios imediatos de IP.
* **Relevância na Era da IA e MFA:** Mesmo com o avanço da Inteligência Artificial e do Múltiplo Fator de Autenticação (MFA), serviços internos mal configurados e protocolos legados sem MFA continuam sendo portas de entrada críticas para movimentação lateral em redes corporativas.
* **Boas Práticas de Defesa:**
  1. Implementar **política de bloqueio de conta** (*Account Lockout*) após tentativas falhas consecutivas.
  2. Exigir **senhas fortes e complexas**, eliminando credenciais padrão.
  3. Desativar protocolos obsoletos (**SMBv1**) e restringir acesso às portas `139` e `445` via firewall.
  4. Habilitar **MFA** e monitoramento contínuo de logs de autenticação (SIEM/Blue Team).
