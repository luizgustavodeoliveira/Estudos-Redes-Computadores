# 2 Redes Conectadas por Roteador com IPs Estáticos
Foram criadas duas redes com 2 computadores e um switch em cada uma, as quais foram conectadas a um roteador. As configurações de interface do roteador e do protocolo DHCP foram feitas manualmente. Os IPs, as máscaras, o gateway e o DNS dos dispositivos foram atribuídos dinamicamente.

## Tabela dos computadores

| Nome | Rede | IP | Máscara | Gateway | DNS | 
|------|------|----|---------|---------|-----|
| PC 0 | 192.168.1.0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| PC 1 | 192.168.1.0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| PC 2 | 192.168.2.0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | 8.8.8.8 |
| PC 3 | 192.168.2.0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 | 8.8.8.8 |

## Código de configuração usado no roteador

**Verificar se os IPs de interface foram configurados normalmente:**
```show ip interface brief```


**Configuração básica de interface:**
```
enable 
configure terminal
hostname R1
interface gigabitEthernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
end
write memory
```


**Configuração do DHCP:**
```
enable
configure terminal
ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp excluded-address 192.168.2.1 192.168.2.9
ip dhcp pool REDE1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
exit
ip dhcp pool REDE2
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
end
write memory
```

**Verificar os IPs emprestados e os MACs:**
```show ip dhcp bindings```
