### Implementação da função `usb_read_serial()`  

- **O código implementado dentro da função foi:**  
```
static int usb_read_serial() {
    int ret, actual_size;
    int retries = 10;                       // Tenta algumas vezes receber uma resposta da USB. Depois desiste.
    char resp_expected[MAX_RECV_LINE+1];      // Resposta esperada do comando
    char *resp_pos;                         // Posição na linha lida que contém o número retornado pelo dispositivo
    char *res;                // Resposta recebida do dispositivo
    int res_num;
    int aux = 0;
    // Espera pela resposta correta do dispositivo (desiste depois de várias tentativas)
    while (retries > 0) {
        // Lê os dados da porta serial e armazena em usb_in_buffer
        // usb_in_buffer - contem a resposta em string do dispositivo
        // actual_size - contem o tamanho da resposta em bytes
        ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in), usb_in_buffer, min(usb_max_size, MAX_RECV_LINE), &actual_size, 1000);
        
        if (ret) {
            printk(KERN_ERR "SmartLamp: Erro ao ler dados da USB (tentativa %d). Codigo: %d\n", retries--, ret);
            continue;
        }
        printk(KERN_INFO "SmartLamp: Recebido %s\n", usb_in_buffer);
        for (int i = 0; i < actual_size; i++) {
            resp_expected[aux + i] = usb_in_buffer[i];
            if (usb_in_buffer[i] == '\n') {
                resp_expected[aux] = '\0';  

                res = strstr(resp_expected, "GET");
                if (res != NULL) {
                    resp_pos = strstr(res, " ");
                    if (resp_pos != NULL) {
                        if (kstrtoint(resp_pos + 1, 10, &res_num) == 0) {
                            return res_num;
                        }
                    }
                }
                break;
            }
        }
        aux += actual_size;
    }  
    return -1; 
}

```
- **Descrição:**
1. Usar a função `usb_bulk_msg` para receber a informação bytes a bytes da porta seral da placa, e salvar na variável `usb_in_buffer`.
2. Fazer uma iteração `for` na variável `usb_in_buffer` de acordo com o tamanho `actual_size`, e salvar casa bytes em um buffer `resp_expected`.
3. Quando chega no final da mensagem, ou seja `\n`, foi usado a função `strstr` para retornar a substring `res` que começa com `GET`.
4. Se existir essa substring `res`, usamos outra vez a função `strstr` para retornar a substring `resp_pos` que começa com  " ",  ou seja, a substring logo após espaço, que é o valor desejado.
5. Depois que temos o valor foi usado a função `kstrtoint` para converter esse valor para int, e por fim retornamos esse valor.

- **Dificuldades:**
1. Achar a função certa para trabalhar com string em c.
2. Compreender como acontecia a lógica da busca das informações seriais pela função `usb_bulk_msg`.

**Aluno Responsável:** Thiago Wesley




