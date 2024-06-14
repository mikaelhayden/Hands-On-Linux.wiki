# Bem vindo ao Wiki do Hands-on de IOT !


# [1 - Montar o prototipo ESP32 e firmware a partir das especificações](https://github.com/mikaelhayden/Hands-On-Linux/wiki/1-%E2%80%90-Montar-o-prototipo-ESP32-e-firmware-a-partir-das-especifica%C3%A7%C3%B5es)

![Screenshot_20240610_200241](https://github.com/mikaelhayden/Hands-On-Linux/assets/46450292/2b1b4ef7-2090-4f42-ab04-0a2096d0caff)
## Autores

- [@LucasBatiista](https://github.com/LucasBatiista)

## [2 - Compilar e rodar o driver mínimo no notebook](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2-%E2%80%90-Compilar-e-rodar-o-driver-m%C3%ADnimo-no-notebook)

## [2.1.1 - Alterar Firmware para leitura da serial](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.1.1-Alterar-Firmware-para-leitura-da-serial)

## [2.1.2 - Alterar função usb_read_serial](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.1.2-Alterar-fun%C3%A7%C3%A3o-usb_read_serial)
# Fazer o driver ler uma mensagem pela porta serial

Atualizar a variável `LDR_value` de forma correspondente com o valor atual do LDR no smartlamp. Printe a variável usando `printk`.

## Habilitar Modo Kernel do Linux

Para desativar a validação de assinatura de módulos do kernel Secure Boot, execute o seguinte comando:

```bash 
    sudo mokutil --disable-validation
```

Será necessário inserir uma senha. Após a inserção da senha, reinicie o computador. Desativar a validação de assinatura de módulos do kernel pode aumentar o risco de execução de código malicioso, já que qualquer módulo poderá ser carregado sem verificação de integridade. Portanto, esta ação deve ser feita com cautela e apenas se necessário.

## Gerenciamento de Módulos Kernel

Se você precisa impedir que certos módulos do kernel sejam carregados, você pode listá-los no arquivo `blacklist.conf`. Isso pode ser necessário para evitar conflitos de hardware, melhorar a segurança ou desativar funcionalidades não desejadas. Para isso, edite o `blacklist.conf`, executando o seguinte comando:

```bash 
    sudo -E -s nano /etc/modprobe.d/blacklist.conf
```

Em seguida, insira no arquivo:

```bash 
    blacklist cp210x
```

Salve o arquivo e feche.

## Leitura e Escrita do Firmware pela IDE do Arduino com o Driver Padrão da ESP32

Se você estiver utilizando o driver modificado, será necessário removê-lo e adicionar o driver padrão para que a IDE do Arduino reconheça a placa. Para isso, remova o driver modificado executando o comando:

```bash 
    sudo rmmod <nome_driver_modificado>
```

Em seguida, adicione o driver padrão `cp210x`:

```bash
    sudo modprobe cp210x
```

## Fazer o Driver Ler uma Mensagem pela Porta Serial

Para testar o driver modificado, será necessário remover o driver padrão `cp210x`. Para isso, execute o seguinte comando:

```bash
    sudo rmmod cp210x
```

Feito isso, será necessário fazer o kernel reconhecer novamente o driver modificado. Para isso, execute os comandos abaixo:

```bash
    sudo insmod <driver_modificado>.ko
```

Pronto, agora seu driver modificado está pronto para uso novamente.

Monitorar mensagens do kernel em tempo real pode ser crucial para a manutenção do sistema e a resolução de problemas. Isso permite que você reaja rapidamente a eventos críticos e obtenha insights detalhados sobre o comportamento do sistema. Para monitorar em tempo real os eventos do seu driver, execute o comando abaixo:

```bash
    sudo dmesg -w
```

Este guia cobre os passos necessários para configurar, testar e monitorar um driver modificado no Linux. Certifique-se de seguir cada passo com atenção para garantir a correta funcionalidade do seu sistema e dos seus dispositivos.
## Saída Esperada no Terminal

```javascript
[ 9033.722156] SmartLamp: Dispositivo conectado ...
[ 9038.479772] SmartLamp: Dados recebidos: R
[ 9038.480520] SmartLamp: Dados recebidos: E
[ 9038.481537] SmartLamp: Dados recebidos: S
[ 9038.482589] SmartLamp: Dados recebidos:  
[ 9038.483636] SmartLamp: Dados recebidos: G
[ 9038.484666] SmartLamp: Dados recebidos: E
[ 9038.485708] SmartLamp: Dados recebidos: T
[ 9038.486889] SmartLamp: Dados recebidos: _
[ 9038.487950] SmartLamp: Dados recebidos: L
[ 9038.488930] SmartLamp: Dados recebidos: D
[ 9038.489933] SmartLamp: Dados recebidos: R
[ 9038.490951] SmartLamp: Dados recebidos:  
[ 9038.491925] SmartLamp: Dados recebidos: 1
[ 9038.492952] SmartLamp: Dados recebidos: 

```
Após 5 segundos, o dispositivo começa a enviar dados pela porta USB. O primeiro caractere recebido é "R", o segundo é "E" e assim por diante. Esses logs indicam que o dispositivo está enviando dados pela porta USB. 

## Autores

- [@byl21](https://github.com/byl21)

# [2.2 - Escrever na Serial](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.2-Escrever-na-serial)

***

Durante a implementação da função **usb_write_serial()**, uma das principais dificuldades que encontrei foi o gerenciamento de memória no kernel. Trabalhar com alocação e desalocação de buffers usando kmalloc e kfree exige muita atenção para evitar vazamentos de memória e falhas que poderiam comprometer a estabilidade do sistema. Além disso, garantir que o tamanho do buffer _(usb_max_size)_ fosse adequado para armazenar os comandos formatados foi um desafio adicional. Erros nesse aspecto poderiam resultar em estouro de buffer, causando comportamentos inesperados ou falhas na comunicação com o dispositivo.

Outro desafio significativo foi lidar com a formatação de strings e a comunicação USB propriamente dita. Utilizar snprintf para formatar corretamente os comandos e armazená-los em usb_out_buffer foi complicado, especialmente para garantir que a string fosse formatada corretamente sem ultrapassar os limites do buffer. Além disso, configurar e usar a função usb_bulk_msg para enviar os comandos pela porta serial foi complexo, exigindo uma compreensão detalhada dos parâmetros e do fluxo de comunicação. Tratar os códigos de erro retornados por usb_bulk_msg de forma adequada foi essencial para a depuração e para garantir a robustez do driver, permitindo que o sistema reagisse corretamente a qualquer problema na transmissão dos comandos.

A função pode ser visualizada aqui:

` 
    static int usb_write_serial(const char *cmd, int param) {
    int ret, actual_size;    
    char resp_expected[MAX_RECV_LINE]; // Resposta esperada do comando  
    
    // Formata o comando na usb_out_buffer
    snprintf(usb_out_buffer, usb_max_size, "%s %d", cmd, param);

    // Grave o valor de usb_out_buffer com printk para debug
    printk(KERN_INFO "SmartLamp: Enviando comando: %s\n", usb_out_buffer);

    // Envie o comando pela porta Serial
    ret = usb_bulk_msg(smartlamp_device, usb_sndbulkpipe(smartlamp_device, usb_out), usb_out_buffer, strlen(usb_out_buffer), &actual_size, 1000*HZ);
    if (ret) {
        printk(KERN_ERR "SmartLamp: Erro de codigo %d ao enviar comando!\n", ret);
        return -1;
    }

    // Use essa variavel para fazer a integração com a função usb_read_serial
    // resp_expected deve conter a resposta esperada do comando enviado e deve ser comparada com a resposta recebida
    snprintf(resp_expected, MAX_RECV_LINE, "RES %s", cmd);

    return 0; 
}
`

## Autores

- [@mikaelhayden](https://github.com/mikaelhayden) e [@DevAlissu](https://github.com/devalissu)

# [2.3 ‐ Sysfs no driver](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.3%E2%80%90-Sysfs-no-driver)

# [3.1.1 - Integração ‐ Criar função usb_send_cmd](https://github.com/mikaelhayden/Hands-On-Linux/wiki/3.1.1-Integra%C3%A7%C3%A3o-%E2%80%90-Criar-fun%C3%A7%C3%A3o-usb_send_cmd)

# [3.1.2 - Integração ‐ Sysfs](https://github.com/mikaelhayden/Hands-On-Linux/wiki/3.1.2-Integra%C3%A7%C3%A3o-%E2%80%90-Sysfs)

# [4.1 Adicionar DHT no protótipo e firmware](https://github.com/mikaelhayden/Hands-On-Linux/wiki/4.1-Adicionar-DHT-no-prot%C3%B3tipo-e-firmware)

# [4.2 Adicionar os comandos DHT no driver](https://github.com/mikaelhayden/Hands-On-Linux/wiki/4.2-Adicionar-os-comandos-DHT-no-driver)

# [6.1 ‐ Encontrar o codigo fonte que implementa o led do caps lock](https://github.com/mikaelhayden/Hands-On-Linux/wiki/6.1-%E2%80%90-Encontrar-o-codigo-fonte-que-implementa-o-led-do-caps-lock)


## Introdução

Normalmente as configurações de relacionadas a LEDs ficam nos _Device Tree Source_ (DTS) dos dispositivos. Por exemplo, dentro da pasta do código fonte do kernel em `arch/arm64/boot/dts/amlogic/meson-khadas-vim3.dtsi`:

```C 
leds {
  compatible = "gpio-leds";

  led-white {
    color = <LED_COLOR_ID_WHITE>;
    function = LED_FUNCTION_STATUS;
    gpios = <&gpio_ao GPIOAO_4 GPIO_ACTIVE_HIGH>;
    linux,default-trigger = "heartbeat";
};
```

Esse código informa que o LED que está na porta _gpio_ao GPIOAO_4_ vai ter seu estado inicial como alto (GPIO_ACTIVE_HIGH). O seu comportamente é um blink (_heartbeat_).

> Esse exemplo pode ser utilizado quando estamos fazendo o uso do LED em uma GPIO específica, no caso deste projeto o GPIO está sendo gerenciado pelo ESP32 via porta serial.

## Buscando sobre o capslock

O interessante sobre essa abordagem é que controlar o LED via serial é exatamente o que um teclado faz. Com isso, foram feitas buscas relacionadas a capslock (que seria a relação entre controlar LEDs em um teclado). Buscando dentro da pasta `arch/arm64/boot/dts/` por `capslock`, foi retornado as seguintes linhas:

```sh
╰─❯ grep -irn "capslock"
allwinner/sun50i-a64-teres-i.dts:57:			label = "teres-i:green:capslock";
qcom/msm8998-fxtec-pro1.dts:155:			function = LED_FUNCTION_CAPSLOCK;
qcom/msm8998-fxtec-pro1.dts:157:			label = "yellow:capslock";
qcom/msm8998-fxtec-pro1.dts:158:			linux,default-trigger = "kbd-capslock";
```
O resultado mais interessante foi o `qcom/msm8998-fxtec-pro1.dts:158`:

```C
led-1 {
  color = <LED_COLOR_ID_YELLOW>;
  default-state = "off";
  function = LED_FUNCTION_CAPSLOCK;
  gpios = <&tlmm 26 GPIO_ACTIVE_HIGH>;
  label = "yellow:capslock";
  linux,default-trigger = "kbd-capslock";
};
```

Esse trecho de código é semelhante ao que foi mostrado anteriormente, mas agora existe a linha `linux,default-trigger = "kbd-capslock";` que associa o LED com o kbd-(KeyBoarD)-capslock.

Os DTSes por padrão são apenas parâmetros que são passados para os _device drivers_. Dessa forma, o parâmetro `kbd-capslock` está em algum arquivo dentro da pasta `/drivers` (dentro do código fonte do kernel Linux).

Fazendo a busca, foi retornado as seguintes linhas:

```sh
╰─❯ grep -irn "kbd-capslock"
input/input-leds.c:26:	[LED_CAPSL]	= { "capslock", VT_TRIGGER("kbd-capslock") },
tty/vt/keyboard.c:1058:	KBD_LED_TRIGGER(VC_CAPSLOCK,  "kbd-capslock"),
```
O arquivo com melhores informações é o `input/input-leds.c:26`:

```C
static const struct {
	const char *name;
	const char *trigger;
} input_led_info[LED_CNT] = {
	[LED_NUML]	= { "numlock", VT_TRIGGER("kbd-numlock") },
	[LED_CAPSL]	= { "capslock", VT_TRIGGER("kbd-capslock") },
	[LED_SCROLLL]	= { "scrolllock", VT_TRIGGER("kbd-scrolllock") },
	[LED_COMPOSE]	= { "compose" },
	[LED_KANA]	= { "kana", VT_TRIGGER("kbd-kanalock") },
	[LED_SLEEP]	= { "sleep" } ,
	[LED_SUSPEND]	= { "suspend" },
	[LED_MUTE]	= { "mute" },
	[LED_MISC]	= { "misc" },
	[LED_MAIL]	= { "mail" },
	[LED_CHARGING]	= { "charging" },
};
```

Esse estrutura mapeia todas as teclas "especiais" dos teclados e associa um LED a elas. Então, de alguma forma, dentro desse arquivo está sendo controlado o LED do capslock do teclado. Só restou analisar mais afundo o que estava sendo implementado dentro do arquivo.

## Encotrando um device driver para base

Após analisar o arquivo `drivers/input/input-leds.c`, a função que registra o led dentro do `/sys/class/leds/` é a `led_classdev_register`. Com isso, foi buscado por essa função dentro dos arquivos da pasta `drivers/`, retornando muitos resultados:

```sh
╰─❯ grep -irn "led_classdev_register"               
mmc/host/sdhci.c:462:	return led_classdev_register(mmc_dev(mmc), &host->led);
mmc/host/rtsx_usb_sdmmc.c:1362:	err = led_classdev_register(mmc_dev(mmc), &host->led);
mmc/host/au1xmmc.c:1058:		ret = led_classdev_register(mmc_dev(mmc), led);
net/wireless/mediatek/mt76/mac80211.c:222:	return led_classdev_register(dev->dev, &dev->led_cdev);
net/wireless/intersil/p54/led.c:99:	err = led_classdev_register(wiphy_dev(priv->hw->wiphy), &led->led_dev);
net/wireless/realtek/rtl818x/rtl8187/leds.c:152:	err = led_classdev_register(&priv->udev->dev, &led->led_dev);
net/wireless/ath/ath5k/led.c:140:	err = led_classdev_register(ah->dev, &led->led_dev);
net/wireless/ath/carl9170/led.c:138:	err = led_classdev_register(wiphy_dev(ar->hw->wiphy),
...
```

Dentre as várias opções a mais promissora foi a `leds/leds-acer-a500.c:103:	err = devm_led_classdev_register(&pdev->dev, &white_led->cdev);`.

Dentro do arquivo havia apenas uma função que era chamada pelo kernel: 

```C
static struct platform_driver a500_ec_leds_driver = {
  .driver = {
    .name = "acer-a500-iconia-leds",
  },
  .probe = a500_ec_leds_probe,
};
```

A função de probe, e ela foi usada como base para implementação do código do smartlamp.




## Autores

- [@joaodanil0](https://github.com/joaodanil0) e [@mikaelhayden](https://github.com/mikaelhayden)



# [6.2 ‐ Implementar o configfs para o led do smartlamp](https://github.com/mikaelhayden/Hands-On-Linux/wiki/6.2-%E2%80%90-Implementar-o-configfs-para-o-led-do-smartlamp)


## Introdução

Após analisar o arquivo `drivers/leds/leds-acer-a500.c/`, algumas informações mínimas devem ser utilizadas.

1. A bibliteca:  `#include <linux/leds.h>`
2. A `struct led_classdev` responsável pelo LED.
3. Uma função que possui os parâmetros `(struct led_classdev *led_cdev, enum led_brightness value)` para tratar as informações vindas do usuário.

## Implementação

Os seguintes atributos da estrutura `led_classdev` foram configurados:

- name
- brightness_set_blocking
- flags
- max_brightness

A configuração ocorreu dentro da função probe do USB, a função `devm_led_classdev_register` foi utilizada para registrar o led dentro do `/sys/class/leds` com o nome `smartlamp:led`.

Por fim, a função callback do atributo `brightness_set_blocking`, processa o valor passado pelo userspace:

```C
if(value == LED_OFF){
  ret = usb_send_cmd("SET_LED", 0);
}
else if(value == LED_ON){
  ret = usb_send_cmd("SET_LED", 100);
}
else if(value == LED_HALF){
  ret = usb_send_cmd("SET_LED", 50);
}
else if(value == LED_FULL){
  ret = usb_send_cmd("SET_LED", 100);
}
```

> PS: Para que o _brigthness_ trabalhe com valores maiores que 1, é necessário configurar o atríbuto `max_brightness`, nesse caso foi colocado o valor 255.

Todas as modificações podem ser vista [aqui](https://github.com/mikaelhayden/Hands-On-Linux/commit/1d5ea361dc6f805fdf0cb65642091e9826dc4495)

## Autores


<img src="https://github.com/mateusPreste/Hands-On-Linux/assets/77999197/f49e107b-dce0-4774-858c-5953453f124b" width="120">

[@joaodanil0](https://github.com/joaodanil0) 

<img src="https://github.com/mateusPreste/Hands-On-Linux/assets/77999197/ad883132-2f85-41ee-a016-e65eb7aeb57f" width="120">

[@mikaelhayden](https://github.com/mikaelhayden)