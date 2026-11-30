# Лабораторна робота №6. Модель OSI. Інкапсуляція. Сеанс HTTP

**Виконав:** Пруднік Дмитро, група ІК-34

## Тестове оточення (один комп'ютер)

PC2 — мережний простір імен Linux `pc2`, з'єднаний з PC1 парою veth. PC1 — DHCP-сервер, NAT, FTP-сервер.

| Вузол | Інтерфейс | IP | MAC |
|---|---|---|---|
| PC1 | veth-pc1 | 10.0.0.1/24 | 96:f5:ae:f0:07:c8 |
| PC1 | eno1 | 192.168.1.144/24 | 74:27:ea:b6:49:4b |
| PC2 | veth-pc2 | 10.0.0.10/24 (DHCP) | a2:00:36:d1:22:f8 |
| Роутер | — | 192.168.1.254 | bc:62:ce:24:de:ce |

## 1. DHCP, NAT

![dhcp](lab6_01_dhcp_status.png)
![nat](lab6_02_nat_rule.png)

## 2. DHCP і ARP

![discover](lab6_03_dhcp_discover.png)
![offer](lab6_04_dhcp_offer.png)
![route ip ping](lab6_05_route_ip_ping.png)

## 3. Сеанс HTTP

```bash
sudo ip netns exec pc2 curl -v http://192.168.1.254 -o /dev/null
sudo ip netns exec pc2 curl -v http://example.com -o /dev/null
```

![curl router](lab6_06_curl_router.png)
![curl example](lab6_07_curl_example.png)

### Інкапсуляція кадру 10 (GET, 142 байти)

| Рівень OSI | Протокол | Розмір | Поля |
|---|---|---|---|
| 7 Прикладний | HTTP | 76 байт | GET / HTTP/1.1, Host: 192.168.1.254, User-Agent: curl/8.5.0 |
| 6 Представлення | у складі HTTP | — | ASCII, \r\n |
| 5 Сеансовий | у складі TCP/HTTP | — | з'єднання 46962 ↔ 80 |
| 4 Транспортний | TCP | 32 байти | 46962 → 80, Seq=1, Ack=1, PSH+ACK |
| 3 Мережний | IPv4 | 20 байт | 10.0.0.10 → 192.168.1.254, TTL 64 |
| 2 Канальний | Ethernet II | 14 байт | a2:00:36:d1:22:f8 → 96:f5:ae:f0:07:c8 |
| 1 Фізичний | veth | 1136 біт | 142 bytes on wire |

![eth ip](lab6_08_http_eth_ip.png)
![http](lab6_09_http_layer.png)
![hierarchy](lab6_10_protocol_hierarchy.png)

## 4. Сеанс на вибір: FTP

```bash
sudo python3 -m pyftpdlib -i 10.0.0.1 -p 21 -d /home/user/lab6ftp
sudo ip netns exec pc2 curl -v ftp://10.0.0.1/hello.txt
```

220 → USER/331 → PASS/230 → PWD/257 → EPSV/229 (порт 37577) → TYPE I/200 → SIZE/213 → RETR/125 → FTP-DATA 43 байти → 226 → QUIT/221.

![ftp wireshark](lab6_11_ftp_wireshark.png)
![ftp client](lab6_12_ftp_client.png)
