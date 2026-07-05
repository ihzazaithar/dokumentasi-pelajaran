# VLAN

## Classic VLAN Configuration

**Lingkungan LAB**
![VLAN](../img/classic-vlan.PNG)

**Konfigurasi**

Membuat VLAN
```
Switch(config)#vlan 10
Switch(config-vlan)#name ADMIN
Switch(config-vlan)#vlan 20
Switch(config-vlan)#name Cls1
Switch(config-vlan)#vlan 30
Switch(config-vlan)#name Cls2
Switch(config-vlan)#vlan 40
Switch(config-vlan)#name LAB
```
Konfigurasi VLAN 10 - ADMIN
```
Switch(config)#int range fa0/1, fa0/24
Switch(config-if-range)#switchport mode ac
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 10
```
Konfigurasi VLAN 20 - Classroom 1
```
Switch(config)#int range fa0/2, fa0/23
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 20
```
Konfigurasi VLAN 30 - Classroom 2
```
Switch(config)#int range fa0/3, fa0/22
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 30
```
Konfigurasi VLAN 40 - LAB
```
Switch(config)#int range fa0/4-5, fa0/21
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 40
```
```
Switch#show vlan br
```
![Status](../img/classic-vlan-1.PNG)
```
Router(config)#int g0/2
Router(config-if)#ip address 192.168.0.158 255.255.255.224
Router(config-if)#no sh

Router(config)#int g0/1
Router(config-if)#ip add 192.168.0.94 255.255.255.224
Router(config-if)#no sh

Router(config)#int g0/0
Router(config-if)#ip address 192.168.0.30 255.255.255.224
Router(config-if)#no sh
```

Sudah selesai, masukan IP ke PC dengan masing-masing subnetnya dan Ping untuk uji koneksi.

Catatan: Dalam Lab Environment terdapat 4 VLAN, tetapi pada Router hanya ada 3 VLAN yang terkonfigurasi. Hal ini yang membuat metode ini lemah, karena Router hanya memiliki sedikit port, maka jika ada banyak VLAN maka butuh lebih banyak Router.

## VLAN with RoaS

## VLAN L3 Switch