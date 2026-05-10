# 🔐 Laboratório de Brute Force com Linux Server, Medusa e Hydra

## 📌 Visão Geral

Este projeto simula um ambiente de testes de segurança ofensiva com foco em ataques de força bruta e enumeração de serviços.

O laboratório foi construído para demonstrar vulnerabilidades comuns em autenticação de sistemas e aplicações, utilizando ferramentas de auditoria em ambiente controlado.

---

## 🎯 Objetivo

Compreender e simular ataques de força bruta em serviços de rede e aplicações web, explorando:

- FTP
- SMB
- Autenticação em aplicações web (DVWA)

Além disso, documentar técnicas de ataque, interpretação de resultados e boas práticas de mitigação.

---

## 🧰 Tecnologias Utilizadas

- :contentReference[oaicite:0]{index=0} *(ambiente principal do laboratório)*
- :contentReference[oaicite:1]{index=1} *(substituto do Medusa quando necessário)*
- :contentReference[oaicite:2]{index=2} *(uso conceitual/documentado)*
- :contentReference[oaicite:3]{index=3} *(alvo do laboratório)*
- :contentReference[oaicite:4]{index=4} *(teste de aplicação web)*
- :contentReference[oaicite:5]{index=5} *(descoberta de serviços)*
- :contentReference[oaicite:6]{index=6} *(virtualização do ambiente)*

---

## 🌐 Ambiente do Laboratório

O ambiente foi planejado com:

| Máquina | Função |
|--------|--------|
| Linux Server | Execução de comandos e testes |
| Metasploitable 2 | Sistema vulnerável (alvo) |

### Configuração de rede:
- Host-Only Adapter
- Comunicação direta entre máquinas

### IPs simulados:
- Linux Server: 192.168.56.10  
- Alvo (Metasploitable 2): 192.168.56.20  

---

## 🔎 1. Descoberta de serviços

```bash
nmap -sV 192.168.56.20