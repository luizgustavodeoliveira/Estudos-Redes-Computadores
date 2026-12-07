# 2 Redes Conectadas por Roteador com IPs Estáticos
Foram criadas duas redes com 2 computadores um switch e um roteador para cada uma. As configurações de interfaces dos roteadores e dos IPs dos computadores (bem como as máscaras e os gateways) foram feitas manualmente. Os roteadores foram conectados entre si e tiveram as rotas de IP configuradas para enxergarem a rede vizinha.

## Tabela dos computadores

| Nome | Rede | IP | Máscara | Gateway | 
|------|------|----|---------|---------|
| PC 0 | 192.168.1.0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC 1 | 192.168.1.0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 | 
| PC 2 | 192.168.2.0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | 
| PC 3 | 192.168.2.0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

## Tabela dos roteadores
| Roteador | Porta | IP | Máscara |
|----------|-------|----|---------|
| Router 0 | g0/0  |192.168.1.1|255.255.255.0|
| Router 0 | g0/1  |10.0.0.1|255.255.255.252|
| Router 1 | g0/0  |192.168.2.1|255.255.255.0|
| Router 1 | g0/1  |10.0.0.2|255.255.255.252|

## Código de configuração usado no roteador

**Verificar se os IPs de interface foram configurados normalmente:**
```show ip interface brief```


**Configuração de g0/0 e g0/1 do Roteador 0:**
```
enable
configure terminal
no ip domain-lookup
hostname R1
interface gigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
end
write memory
```


**Configuração de g0/0 e g0/1 do Roteador 1:**
```
enable
configure terminal
no ip domain-lookup
hostname R1
interface gigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
end
write memory
```

**Configuração de ip route:**\
ip route <rede de destino> <máscara> <próximo salto>

**Configuração de rota do Roteador 0 para a rede 192.168.2.0:**
```
configure terminal
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
write memory
```

**Configuração de rota do Roteador 1 para a rede 192.168.1.0:**
```
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
write memory
```