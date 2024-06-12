# Fazer o driver ler uma mensagem pela porta serial

Atualizar a variável `LDR_value` de forma correspondente com o valor atual do LDR no smartlamp. Printe a variável usando `printk`.## Habilitar Modo Kernel do Linux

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