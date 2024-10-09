# Passo-a-passo para realizar a atividade 2:

## 1. Descobrir o vendor ID e o product ID do ESP32:
Rodar o comando `$ lsusb` e conferir as portas. Buscar a porta correspondente ao ESP32:

Saída esperada: `Bus 001 Device 005: ID 10c4:ea60 Silicon Labs CP210x UART Bridge`

Sendo que os IDs sáo apresentados neste formato: `ID <Vendor ID>:<Product ID>`

Portanto, `Vendor ID = 10c4` e `Product ID = ea60`

Porém, na hora de implementar os IDs no probe.c, eles precisam ser convertidos para números inteiros.

Finalmente, `Vendor ID = 4292` e `Product ID = 60000`

## 2. Colocar os IDs no arquivo probe.c no local indicado:

`#define VENDOR_ID   4292 /* Encontre o VendorID  do smartlamp - OK */`

`#define PRODUCT_ID  60000 /* Encontre o ProductID do smartlamp - OK */`

## 3. Adicionar o probe no arquivo Makefile:

`obj-m += probe.o`

## 4. Rodar `$ make` no diretório onde estão os arquivos do probe.c e Makefile:

Depois de rodar esse comando, alguns novos arquivos serão gerados.

## 5. Rodar `$ sudo insmod probe.ko`:

A partir desse comando, as mensagens do smartlamp já devem surgir no dmesg.

## 6. Rodar `$ sudo dmesg`:

As mensagens apareceram conforme o esperado:
![HandsOn1_Ativ2](https://github.com/user-attachments/assets/5c610f00-65d1-407f-9955-29695bfb3745)

## Aluna responsável: Maria Fernanda Cabral
