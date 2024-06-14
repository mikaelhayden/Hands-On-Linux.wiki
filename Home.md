# Bem vindo ao Wiki do Hands-on de IOT !


### [1 - Montar o prototipo ESP32 e firmware a partir das especificações](https://github.com/mikaelhayden/Hands-On-Linux/wiki/1-%E2%80%90-Montar-o-prototipo-ESP32-e-firmware-a-partir-das-especifica%C3%A7%C3%B5es)

![Screenshot_20240610_200241](https://github.com/mikaelhayden/Hands-On-Linux/assets/46450292/2b1b4ef7-2090-4f42-ab04-0a2096d0caff)
## Autores

- [@LucasBatiista](https://github.com/LucasBatiista)

### [2 - Compilar e rodar o driver mínimo no notebook](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2-%E2%80%90-Compilar-e-rodar-o-driver-m%C3%ADnimo-no-notebook)

### [2.1.1 - Alterar Firmware para leitura da serial](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.1.1-Alterar-Firmware-para-leitura-da-serial)

### [2.1.2 - Alterar função usb_read_serial](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.1.2-Alterar-fun%C3%A7%C3%A3o-usb_read_serial)

### [2.2 - Escrever na Serial](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.2-Escrever-na-serial)

### [2.3 ‐ Sysfs no driver](https://github.com/mikaelhayden/Hands-On-Linux/wiki/2.3%E2%80%90-Sysfs-no-driver)

### [3.1.1 - Integração ‐ Criar função usb_send_cmd](https://github.com/mikaelhayden/Hands-On-Linux/wiki/3.1.1-Integra%C3%A7%C3%A3o-%E2%80%90-Criar-fun%C3%A7%C3%A3o-usb_send_cmd)

### [3.1.2 - Integração ‐ Sysfs](https://github.com/mikaelhayden/Hands-On-Linux/wiki/3.1.2-Integra%C3%A7%C3%A3o-%E2%80%90-Sysfs)

### [4.1 Adicionar DHT no protótipo e firmware](https://github.com/mikaelhayden/Hands-On-Linux/wiki/4.1-Adicionar-DHT-no-prot%C3%B3tipo-e-firmware)

### [4.2 Adicionar os comandos DHT no driver](https://github.com/mikaelhayden/Hands-On-Linux/wiki/4.2-Adicionar-os-comandos-DHT-no-driver)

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

- [@joaodanil0](https://github.com/joaodanil0) e [@mikaelhayden](https://github.com/mikaelhayden)