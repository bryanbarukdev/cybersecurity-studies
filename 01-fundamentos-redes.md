# Fundamentos de Redes - TryHackMe (What is Networking?)

**Data:** 25/05/2026  
**Sala:** [What is Networking?](https://tryhackme.com/r/room/whatisnetworking)  
**Status:** ✅ Concluído

---

## Conceitos-chave

- **Rede:** Conjunto de dispositivos conectados para trocar dados.
- **Internet:** Rede global que conecta milhões de redes menores.
- **WWW:** Serviço que roda sobre a internet (não são a mesma coisa).
- **IP Address:** Identificador lógico e mutável (ex: 192.168.1.77).
- **MAC Address:** Identificador físico e fixo (ex: a4:c3:f0:85:ac:2d).
- **IP Público:** Único na internet, dado pelo ISP.
- **IP Privado:** Usado dentro de redes locais (192.168.x.x, 10.x.x.x).
- **IPv4:** 32 bits, 4.3 bi endereços (esgotou).
- **IPv6:** 128 bits, 340 undecilhões de endereços.
- **Ping (ICMP):** Ferramenta para testar conectividade e latência.

## Comandos que aprendi

```bash
# Ver MAC e IPs locais
ifconfig                    # Linux/Mac
ip link show                # Linux moderno
ip addr show                # Mostra IPs

# Ver IP público
curl ifconfig.me
curl ipinfo.io/ip

# Testar conectividade
ping -c 4 8.8.8.8
ping google.com
