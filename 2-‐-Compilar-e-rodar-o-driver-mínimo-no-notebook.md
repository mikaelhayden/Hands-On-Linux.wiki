## Descrição dos comandos de terminal para descarregar o driver padrão do esp32:

#### O comando:
```C
sudo rmmod cp210x
```
#### serve para remover ou descarregar o modulo do kernel "cp210x"

## Descrição brevemente de quais comandos de terminal foram necessários para encontrar os ids do smartlamp

#### O comando:
```C
usb-devices
```
#### é utilizado para a exibicao de informações detalhadas sobre todos os dispositivos USB conectados ao sistema. Ele lista informações como o ID do dispositivo, o fabricante, a velocidade da conexão USB, entre outros detalhes relevantes.

#### O comando:
```C
$lsusb
```
#### tem basicamente o mesmo proposito do usb-devices, tambem pode ser utilizado para uma visão rápida e simplificada dos dispositivos USB conectados, sendo adequado para verificar IDs básicos e nomes de fabricantes ideal para os arquivos serial.c e o probe.c


# Autores 


<img src="https://github.com/mateusPreste/Hands-On-Linux/assets/77999197/70f5fa57-9fcd-4daf-8df2-fc78d21123b1" width="120" >

[@DevAlissu](https://github.com/DevAlissu)


<img src="https://github.com/mateusPreste/Hands-On-Linux/assets/77999197/2fc0abd5-7b83-4b14-b61b-9dd244597cdc" width="120">

[@LucasBatiista](https://github.com/LucasBatiista) 


<img src="https://github.com/mateusPreste/Hands-On-Linux/assets/77999197/a71fd744-e6d7-4917-a262-503625a80517" width="120" >

[@byl21](https://github.com/byl21)
