# 2 Redes Conectadas por Roteador com IPs Estáticos
Foram criadas duas redes com 2 computadores e um switch em cada uma, as quais foram conectadas a um roteador. As configurações de interface do roteador, bem como as de IP, máscara e gateway dos dispositivos foram feitas manualmente.

## Tabela dos computadores

| Nome | Rede | IP | Máscara | Gateway |
|------|------|----|---------|---------|
| PC 1 | 192.168.1.0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1
| PC 2 | 192.168.1.0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1
| PC 3 | 192.168.2.0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1
| PC 4 | 192.168.2.0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1

## Código de configuração usado no roteador

**Verificar se os IPs de interface foram configurados normalmente:**
```show ip interface brief```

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