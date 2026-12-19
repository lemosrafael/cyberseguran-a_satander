# cyberseguran-a_satander
Projeto do curso de cybersegurança do satander
# Desafio: Ataque de Força Bruta com Medusa e Kali Linux

Este repositório documenta o laboratório prático de segurança ofensiva desenvolvido para o desafio da DIO, demonstrando técnicas de enumeração e ataque de força bruta em ambiente controlado.

---

## 🛠️ Ambiente e Ferramentas Utilizadas
* **Máquina Atacante:** Kali Linux
* **Máquina Alvo:** Metasploitable 2 (Ambiente Virtualizado)
* **Nmap:** Descoberta de hosts, portas abertas e serviços
* **Medusa:** Ferramenta modular para testes de força bruta

---

## 🚀 Passo a Passo da Execução

### 1. Reconhecimento da Rede (Nmap)
Para identificar o endereço IP do alvo e os serviços vulneráveis ativos na rede local (`192.168.56.0/24`), foi executada a varredura:

```bash
sudo nmap -v -T4 -sS -sV -Pn --open 192.168.56.0/24
```

**Resultado obtido:**
*(Certifique-se de que o nome do arquivo abaixo seja igual ao print que você subiu na pasta `images`)*
![Varredura Nmap](images/nmap.png)

---

### 2. Preparação das Wordlists
Foram criadas listas personalizadas de usuários e senhas (disponíveis na pasta `/wordlists`) para otimizar o tempo de teste no laboratório:

* `wordlists/users.txt`
* `wordlists/passwords.txt`

---

### 3. Execução do Ataque Brute Force (Medusa)
Com o serviço alvo identificado (ex: **FTP** na porta 21), o ataque foi executado utilizando o Medusa:

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp
```

**Evidência da credencial encontrada:**
![Resultado Medusa](images/medusa.png)

---

## 🔒 Medidas de Mitigação e Defesa
Para proteger sistemas reais contra este tipo de ataque, recomenda-se:
1. **Políticas de Senhas Fortes:** Exigir complexidade mínima e rotação periódica.
2. **Bloqueio de Tentativas (Rate Limiting):** Utilizar ferramentas como o **Fail2Ban** para bloquear IPs após múltiplas falhas de login.
3. **Autenticação Multifator (MFA) e Chaves:** Substituir logins baseados apenas em senha por chaves criptográficas (como pares de chaves SSH).
