## Modificação da função `static ssize_t attr_show(struct kobject *sys_obj, struct kobj_attribute *attr, char *buff)` pare leitura do Led:

- O código implementado dentro da função foi:

```
static ssize_t attr_show(struct kobject *sys_obj, struct kobj_attribute *attr, char *buff) {
    int value = -1;
    const char *attr_name = attr->attr.name;

    printk(KERN_INFO "SmartLamp: Lendo %s ...\n", attr_name);

    value = usb_read_serial();
        

    sprintf(buff, "%d\n", value);                   // Cria a mensagem com o valor do led, ldr
    return strlen(buff);
}
```
## Sysfys

O Sysfs é um sistema de arquivos virtual fornecido pelo kernel do Linux. Ele serve como uma interface para que os usuários possam acessar e, em alguns casos, modificar informações sobre diversos subsistemas do kernel, dispositivos de hardware e seus respectivos drivers.

## Atributos struct kobj_attribute

1. attr: Contém informações básicas sobre o atributo, como o nome e as permissões. É uma estrutura genérica usada para descrever atributos no sysfs.

2. show: Ponteiro para a função que é chamada quando o atributo é lido. Esta função deve preencher o buffer buf com a representação em string do valor do atributo e retornar o número de bytes escritos no buffer.

3. store: Ponteiro para a função que é chamada quando o atributo é escrito. Esta função deve processar os dados fornecidos no buffer buf e atualizar o valor do atributo conforme necessário. Ela deve retornar o número de bytes processados.

**Aluno Responsável:** Thiago Wesley
