### :heavy_check_mark: Instalando

1. Garanta que sua BIOS esteja ativado a virtualização 
2. Instale o [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
3. Instale o [Vagrant](https://www.vagrantup.com/)


### :heavy_check_mark: Importando uma BOX HTTP
- https://vagrantcloud.com
- https://atlas.hashicorp.com/puppetlabs
- http://www.vagrantbox.es/

### :heavy_check_mark: Importando uma BOX via FILE
```BASH
# adicionar uma box
vagrant box add centos6x64pl /tmp/centos-65-x64-virtualbox-puppet.box 

# listar boxes
vagrant box list
```

### :heavy_check_mark: Iniciando a BOX
```BASH
# criar uma maquina, entre na pasta que deseja criar
$ vagrant init
```

*Configurando a BOX*, após a execução do `$ vagrant init` é criado no diretorio um arquivo chamado *Vangrantfile* e é este arquivo que vamos configurar.

```
VAGRANTFILE_API_VERSION = "2"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|

      config.vm.network "forwarded_port", guest: 80, host: 8080

      # daqui para baixo é opcional
      config.vm.hostname = "apache.hacklab"
      config.vm.box = "centos6x64"
      config.vm.network "private_network", ip: "192.168.200.20"
      config.vm.synced_folder "/Users/gutocarvalho/vagrant/projects/meuprojeto", "/srv/sites"

      config.vm.provider "virtualbox" do |virtualbox|
          virtualbox.customize [ "modifyvm", :id, "--cpus", "1" ]
          virtualbox.customize [ "modifyvm", :id, "--memory", "600" ]
      end
end
```



```BASH
# levanta a maquina virtual
$ vagrant up

# acessando via ssh
$ vagrant ssh

# encerrar a maquina
$ vagrant halt
```


### :heavy_check_mark: Exportando a BOX
```BASH
$ vagrant package
```


### :heavy_check_mark: Corrigindo erro ao acessar ssh

Para resolver este erro:
```
perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
    LANGUAGE = (unset),
    LC_ALL = (unset),
    LANG = "en_US.UTF-8"
    are supported and installed on your system.
perl: warning: Falling back to the standard locale ("C").
locale: Cannot set LC_CTYPE to default locale: No such file or directory
locale: Cannot set LC_MESSAGES to default locale: No such file or directory
locale: Cannot set LC_ALL to default locale: No such file or directory
```

**realizar os procedimentos abaixo:**
```BASH
export LANGUAGE=pt_BR.UTF-8
export LC_ALL=en_US.UTF-8
export LANG=pt_BR.UTF-8
export LC_TYPE=pt_BR.UTF-8

sudo locale-gen
sudo dpkg-reconfigure locales

# versão 1 linha
export LANGUAGE=pt_BR.UTF-8 && export LC_ALL=en_US.UTF-8 && export LANG=pt_BR.UTF-8 && export LC_TYPE=pt_BR.UTF-8 && sudo locale-gen && sudo dpkg-reconfigure locales
```

**Atualize o sistema:**

`$ apt-­get dist-­upgrade`

**Configure o fuso horário**

`$ dpkg-reconfigure tzdata`

OBS.: Selecione America e São Paulo.
